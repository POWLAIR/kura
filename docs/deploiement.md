# Déploiement

Mise en ligne de Kura sur Supabase, en région UE, puis branchement de Claude sur le serveur MCP (issue #9). Les étapes sont à lancer à la main, dans l'ordre. Elles touchent la base de production ; Claude Code n'a pas le droit de lancer `supabase db push`.

## 1. Projet Supabase

1. Sur [supabase.com/dashboard](https://supabase.com/dashboard), crée un projet avec ces réglages :
   - nom : `kura` ;
   - région : via le lien « Need a specific region? », **West EU (Paris)** ou à défaut Central EU (Frankfurt). Le choix générique « Europe » laisse Supabase décider et peut tomber hors UE (Londres, Zurich) ; la région ne se change plus ensuite ;
   - GitHub : **ne pas connecter le dépôt**. L'intégration déploierait les migrations à chaque push, alors que `db push` se lance à la main ;
   - sécurité : laisser cochées *Enable Data API* (l'app Expo en aura besoin), *Automatically expose new tables* et *Enable automatic RLS*. Nos migrations ne contiennent aucun `grant` sur les tables : `authenticated` tient ses droits des droits par défaut, et chaque migration retire ceux d'`anon`. Décocher *Automatically expose new tables* couperait tout accès ;
   - mot de passe de base : un mot de passe généré, gardé dans ton gestionnaire (`supabase link` et `db push` le demandent).
2. Dans **Authentication → Sign In / Providers**, désactive **Allow new users to sign up**. En usage solo, seul ton compte existe.
3. Dans **Authentication → Users → Add user**, crée ton compte (email, mot de passe, *Auto Confirm User*).
4. Note la **référence du projet** (`Project Settings → General`, une vingtaine de lettres). Note aussi la **clé secrète** (`Project Settings → API Keys`, `sb_secret_…`).

## 2. Schéma et fonction

```bash
pnpm exec supabase login
pnpm exec supabase link --project-ref <ref>
pnpm exec supabase db push --remote # applique supabase/migrations (vérifie la liste avant de valider)
pnpm functions:deploy               # déploie les fonctions de supabase/functions : mcp, api, off-product, delete-account et notion-export (bundling côté Supabase)
```

- **Secrets** : aucun n'est à configurer pour `mcp`, qui n'utilise que `SUPABASE_DB_URL`, fournie d'office aux Edge Functions. `api` lit en plus `SUPABASE_URL` et `SUPABASE_ANON_KEY`, fournies elles aussi ; son seul secret, `KURA_APP_ORIGINS`, ne sert qu'à l'app web (voir `docs/api.md`). `off-product` fonctionne sans secret ; `KURA_OFF_USER_AGENT` permet d'indiquer un contact à Open Food Facts (voir `docs/open-food-facts.md`). `delete-account` utilise `SUPABASE_SERVICE_ROLE_KEY`, fournie d'office elle aussi : c'est la seule fonction à s'en servir. `verify_jwt` est repris de `supabase/config.toml` : `false` pour `mcp`, `true` pour les autres.
- **`packages/core`** : les fonctions l'importent hors de `supabase/functions` (import map `@kura/core`). `--use-api` l'embarque bien ; c'est vérifié au premier déploiement.
- **CLI Supabase v3** : sans option, `db push`, `migration list` et `gen types` visent la base locale ; `--remote` vise le projet lié. `link --project-ref` ne change pas. Tout ce qui modifie le projet en ligne (`db push`, `functions deploy`, `functions delete`, `secrets set`/`unset`) demande une confirmation, et Entrée vaut « non » : taper `y`. Hors d'un terminal, et donc depuis Claude Code, ces commandes échouent sans `--yes` ; elles se lancent à la main.
- **Mot de passe de la base** : `db push --remote` et `migration list --remote` passent par le rôle de connexion temporaire de la CLI. Une fois `supabase login` fait, ils n'ont pas besoin du mot de passe.

Vérification : sans clé, la fonction doit répondre `401`.

```bash
curl -s -o /dev/null -w "%{http_code}\n" -X POST https://<ref>.supabase.co/functions/v1/mcp
```

## 3. Données : Ciqual, inventaire, clé API

Les scripts locaux lisent `.env` par défaut. Pour viser la base déployée, crée `.env.production` à la racine. Il n'est jamais commité, et Claude Code ne le lit pas.

La CLI masque la clé `sb_secret_…`. Pour la clé, copie-la depuis le dashboard, ou prends la clé `service_role` (ancienne génération) que donne `supabase projects api-keys`.

```bash
SUPABASE_URL=https://<ref>.supabase.co
SUPABASE_SERVICE_ROLE_KEY=sb_secret_…
NOTION_TOKEN=…
```

Puis lance chaque commande avec `KURA_ENV_FILE=.env.production`. Les scripts affichent la base visée (`Supabase : <ref>.supabase.co`) avant d'écrire.

```bash
# Référentiel Ciqual (voir docs/ciqual.md)
KURA_ENV_FILE=.env.production pnpm import:ciqual <dossier des XML Ciqual>

# Inventaire Notion : vérifier le dry-run, puis importer (voir docs/notion.md).
# Si la page a changé, le dry-run refuse un choix qui vise un article disparu : mettre à jour notion-choices.json.
KURA_ENV_FILE=.env.production pnpm import:notion "https://app.notion.com/p/3f8a7a154ac181b3ab48c1689d0ea415" --dry-run --choices scripts/notion-choices.json
KURA_ENV_FILE=.env.production pnpm import:notion "https://app.notion.com/p/3f8a7a154ac181b3ab48c1689d0ea415" --user <email> --choices scripts/notion-choices.json

# Clé API du connecteur, affichée une seule fois : la copier dans ton gestionnaire
KURA_ENV_FILE=.env.production pnpm mcp:key --user <email> --label "Claude"
```

## 4. Connecteur Claude

Dans claude.ai, va dans **Paramètres → Connecteurs → Ajouter un connecteur personnalisé** et renseigne :

- nom : `Kura` ;
- URL : `https://<ref>.supabase.co/functions/v1/mcp` ;
- en-tête de requête : le formulaire n'offre pas `Authorization`, mais une liste d'en-têtes `X-…`. Choisis-en un, de préférence `X-API-Key` : le serveur lit la clé quel que soit le nom de l'en-tête. La valeur est **la clé seule**, `kura_…`, sans `Bearer`, sans espace ni retour à la ligne.

Un connecteur ajouté sur le web est aussi disponible dans les apps Claude iOS et Android. Active-le dans une conversation avec le menu des outils.

Ne mets jamais la clé dans l'URL : elle finirait dans les logs.

**Sans clé, par OAuth** (recommandé pour claude.ai, voir `docs/mcp.md`). Une fois dans le dashboard Supabase :

1. **Authentication → JWT Keys** : passer à une clé de signature asymétrique (ES256) si ce n'est pas déjà fait. Les sessions en cours restent valides.
2. **Authentication → OAuth Server** : activer le serveur, l'enregistrement dynamique des clients, et le chemin d'autorisation `/oauth/consent`.
3. **Authentication → URL Configuration** : `Site URL` = `https://powlair.github.io/kura`, l'app web qui porte l'écran de consentement. Vérifier ensuite que la redirection d'autorisation aboutit bien à `https://powlair.github.io/kura/oauth/consent?authorization_id=…` (sous-chemin de GitHub Pages compris).
4. Déployer l'app web (workflow `pages.yml`) et la fonction `mcp`.

Dans claude.ai, le connecteur se crée alors avec la seule URL `https://<ref>.supabase.co/functions/v1/mcp`, **sans en-tête** : Claude ouvre l'écran de consentement de Kura, on se connecte, on autorise, et c'est tout. Pour vérifier la découverte : `curl https://<ref>.supabase.co/functions/v1/mcp/oauth-protected-resource` doit donner `authorization_servers: ["https://<ref>.supabase.co/auth/v1"]`, égal à l'`issuer` de `https://<ref>.supabase.co/.well-known/oauth-authorization-server/auth/v1`. L'accès se retire dans les réglages de l'app, « Applications connectées ». Si la connexion OAuth échoue côté claude.ai, le connecteur par clé ci-dessus reste disponible ; le repli prévu par la conception est Cloudflare Workers.

**Claude Code**, avec une clé à part, révocable séparément :

```bash
claude mcp add --transport http --scope user kura https://<ref>.supabase.co/functions/v1/mcp --header "Authorization: Bearer kura_…"
```

## 5. Test de bout en bout

Depuis l'app Claude mobile, avec le connecteur Kura activé :

1. « J'ai acheté 1 kg de riz » : Claude appelle `add_items`. Si le riz est ambigu, il propose les candidats Ciqual ou l'article « Riz long » déjà en stock.
2. « Ce midi riz et deux œufs » : Claude appelle `log_meal`. Les œufs sont comptés en pièces : la première fois, Claude demande le poids d'un œuf, puis appelle `set_food_conversion`, qui recalcule le repas.
3. « Résumé de ma journée » : Claude appelle `get_summary`.

Côté Supabase, **Edge Functions → mcp → Logs** ne doit montrer que des événements et des codes (`auth_refused`, `mcp_error`), jamais de contenu. En cas de refus, `auth_refused` indique les en-têtes d'authentification reçus (nom, longueur, préfixe `kura_`) : c'est le premier endroit à regarder si le connecteur ne se connecte pas.

## 6. Export vers Notion (facultatif)

La migration `notion_export` active `pg_cron` et `pg_net` et planifie la tâche `kura-notion-export` (toutes les minutes). Tant que les secrets ci-dessous manquent, elle ne fait rien.

```bash
# Secret partagé entre la tâche planifiée et la fonction : une valeur aléatoire
openssl rand -hex 32
pnpm exec supabase secrets set NOTION_TOKEN=<jeton de l'intégration> KURA_CRON_SECRET=<la valeur>
```

Puis, dans **SQL Editor** du dashboard, range l'adresse des fonctions et le même secret dans le coffre de la base :

```sql
select vault.create_secret('https://<ref>.supabase.co', 'kura_functions_url');
select vault.create_secret('<la valeur>', 'kura_cron_secret');
```

Enfin, relie l'inventaire à une base Notion (voir `docs/notion.md`) :

```bash
KURA_ENV_FILE=.env.production pnpm notion:setup --user <email> --page <lien de la page>
```

Vérification : `select changes, synced_changes, synced_at, last_error from notion_export;` après une minute. `last_error` donne le code d'un refus de Notion.

## Exploitation

- **Fonction retirée du dépôt** : `pnpm functions:deploy` ne supprime rien en ligne. `pnpm exec supabase functions delete <nom>`, puis retirer ses secrets (`supabase secrets unset`). Fait pour `recipes` et `ANTHROPIC_API_KEY` après l'issue #79.

- **Nouvelle migration** : `pnpm exec supabase db push --remote`, après merge sur `main`.
- **Nouvelle version de la fonction** : `pnpm functions:deploy`.
- **Clé compromise ou perdue** : `KURA_ENV_FILE=.env.production pnpm mcp:key --revoke <12 premiers caractères>`, puis crée une nouvelle clé et mets-la à jour dans le connecteur.
- **Dernière utilisation d'une clé** : `api_key.last_used_at`, dans le Table Editor.
