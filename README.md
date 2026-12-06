# AppleTree Web

Interface de conversation IA par Asteria. Site statique (HTML, CSS, JavaScript), sans build ni serveur : on dépose les fichiers sur un hébergement et c'est en ligne.

Les clés API et les conversations sont enregistrées uniquement dans le navigateur du visiteur (`localStorage`).

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | Structure de la page (écrans clés, catalogue, chat). |
| `style.css` | Apparence. |
| `app.js` | Logique : clés, catalogue, conversations, appels aux API, prompt AppleTree. |
| `apple.js` | **Configuration des modèles AppleTree** (nom, logo, modèle de base, prompt). |
| `models.js` | Logos et familles des autres IA (OpenAI, Mistral, Qwen, etc.). |
| `*.png`, `*.jpg`, `*.webp` | Logos référencés dans `apple.js` et `models.js`. |

L'ordre des scripts dans `index.html` compte : `apple.js`, puis `models.js`, puis `app.js`.

## Installation

> **Attention aux majuscules** : GitHub Pages distingue `Appletree.png` de `appletree.png`. Le nom écrit dans `apple.js` / `models.js` doit être identique, lettre pour lettre, à celui du fichier.

1. Mettre tous les fichiers dans le même dossier de l'hébergement (Cloudflare Pages, GitHub Pages, etc.).
2. Vérifier que les logos cités dans `apple.js` et `models.js` sont dans ce dossier (par exemple `Appletree.png`, `mammouth.png`, `gemini.webp`). Un logo manquant est remplacé par des initiales.
3. Les fichiers CSS/JS de la page portent une version dans leur URL (`?v=...`) afin que le navigateur récupère la nouvelle ressource après une mise à jour. Les métadonnées HTML demandent aussi une revalidation du document. Un cache/CDN d'hébergement peut néanmoins nécessiter une purge si ses propres règles sont plus fortes.

## Cache et mises à jour

Les modèles temporairement signalés comme indisponibles sont mémorisés pendant 10 minutes, puis réessayés automatiquement. À l'initialisation, une ancienne liste au format historique est effacée. La version de cache `APP_CACHE_VERSION` se trouve en haut de `app.js` ; pour invalider ce cache lors d'une évolution, incrémenter cette constante **et** les paramètres `?v=...` de `style.css`, `apple.js`, `models.js` et `app.js` dans `index.html` (garder la même valeur). Seul le cache des modèles indisponibles est réinitialisé : clés API, conversations et réglages ne sont pas supprimés. Aucun service worker n'est utilisé par cette version.

## Fournisseurs et clés API

Le site propose deux fournisseurs. Chaque visiteur colle sa propre clé :

- **Mammouth AI** : accès aux modèles du compte Mammouth.
- **Google Gemini** : clé Google AI Studio.

Un modèle ne peut être utilisé qu'avec la clé de son fournisseur. Les modèles AppleTree utilisent la clé du fournisseur indiqué dans `apple.js` (`gemini` par défaut).

## Les modèles AppleTree

Ils sont déclarés dans `apple.js`. Ils apparaissent dans leur propre onglet « AppleTree » et ne sont jamais présentés comme appartenant à Mammouth ou à Gemini.

```js
window.APPLETREE = {
  name: 'AppleTree',
  logo: 'Appletree.png',
  models: [
    {
      id: 'appletree-sapphire',
      name: 'AppleTree Sapphire',
      base: 'gemini-2.5-flash'
      // pas de "prompt" : utilise le prompt AppleTree par défaut
    },
    {
      id: 'appletree-finance',
      name: 'AppleTree Finance',
      provider: 'mammouth',
      base: ['claude-4-5-sonnet', 'gpt-4o'],   // principal, puis secours
      prompt: `Prompt propre à ce modèle…`
    }
  ]
};
```

### Les champs

| Champ | Obligatoire | Description |
|---|---|---|
| `id` | oui | Identifiant interne, unique, qui commence par `appletree`. |
| `name` | oui | Nom affiché sur le site. |
| `base` | oui | Modèle utilisé en coulisses : un texte, ou une liste `[principal, secours]`. |
| `provider` | non | `'gemini'` (par défaut) ou `'mammouth'` : détermine la clé utilisée. |
| `prompt` | non | Prompt propre au modèle. Sans ce champ, le prompt AppleTree par défaut (dans `app.js`) est utilisé. |
| `description` | non | Réservé, pas affiché pour l'instant. |

### Ajouter un modèle AppleTree

Copier un bloc dans `models`, changer l'`id` et le `name`, choisir le `provider` et la `base`, et écrire un `prompt` si besoin. Rien d'autre à modifier.

### Modèle principal et secours

Si `base` est une liste, le premier modèle est essayé d'abord. S'il échoue, le suivant est essayé. Aucun secours n'est tenté si la clé est refusée.

Les noms n'ont pas besoin d'être exacts : `claude-3-5-sonnet` est associé au modèle réellement proposé par le fournisseur (par exemple `claude-3-5-sonnet-20241022`). Si aucun modèle ne correspond, le nom est envoyé tel quel et l'API renverra sans doute une erreur. Vérifiez dans l'onglet du fournisseur que les modèles voulus existent.

### Quel prompt pour quel modèle

- Un modèle AppleTree **avec** `prompt` : il utilise son prompt.
- Un modèle AppleTree **sans** `prompt` : il utilise le prompt AppleTree par défaut (`SYSTEM_PROMPT` dans `app.js`).
- Tous les **autres modèles** (ChatGPT, Mistral, Gemini classique, etc.) : aucun prompt n'est ajouté.

### Masquage du modèle de base

Dans les réponses des modèles AppleTree, les noms du modèle de base et des fournisseurs (Gemini, Claude, Anthropic, GPT-4o, OpenAI, ChatGPT) sont remplacés par « AppleTree ».

## Logos et familles des autres modèles (`models.js`)

Chaque entrée associe des mots-clés à un nom et à un logo :

```js
mistral: { name: "Mistral", logo: "mistral.png", match: ["mistral", "codestral"] }
```

Un modèle dont l'identifiant contient un des mots-clés `match` reçoit ce logo. Les modèles non reconnus s'affichent avec un « ? » et la mention « Autre modèle » : il suffit d'ajouter un mot-clé dans la bonne famille, ou une nouvelle famille.

Les modèles qui ne font pas de chat (embeddings, whisper, tts, moderation, dall-e, image) sont masqués de la liste Mammouth.

## Limites à connaître

Le site tourne entièrement dans le navigateur, donc **tout ce qui est dans les fichiers est lisible** par un visiteur :

- le prompt par défaut (dans `app.js`) et les prompts de `apple.js` ;
- le modèle de base de chaque modèle AppleTree (champ `base` et requêtes réseau).

Pour garder le prompt et le modèle réellement secrets, ou pour que les visiteurs n'aient pas besoin de clé, il faut un serveur intermédiaire (par exemple un Cloudflare Worker) qui garde les clés et les prompts côté serveur.

## Dépannage

| Symptôme | Cause probable |
|---|---|
| L'onglet AppleTree n'apparaît pas | `apple.js` absent de l'hébergement, erreur de syntaxe dedans, ou ancien fichier en cache. Ouvrir `votre-site/apple.js` et la console (F12). |
| Clic sur un modèle AppleTree : retour à l'écran des clés | La clé du fournisseur du modèle n'est pas enregistrée. Ajouter la clé demandée, puis Vérifier et Continuer. |
| Erreur « Ce modèle n'est plus disponible » | Le modèle est masqué pendant 10 minutes puis réessayé automatiquement. S'il reste indisponible, vérifier la `base` dans `apple.js`. |
| Modèles avec un « ? » | Famille inconnue : ajouter un mot-clé dans `models.js`. |
| Les changements ne s'affichent pas | Vérifier que la version `?v=...` des ressources a été incrémentée et, si nécessaire, purger le cache Cloudflare puis recharger avec Ctrl+Maj+R. |

## Réinitialiser

Le bouton « Effacer les clés » supprime les clés enregistrées sur l'appareil. Les conversations sont stockées dans le navigateur sous les clés `appletree_*` du `localStorage`.
