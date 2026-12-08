# crea-seo-geo-agence

Skill pour le cours SEO & GEO (CREA Genève) : un coach IA par étape du livrable, qui oblige l'étudiant à réfléchir au lieu de déléguer. Il remplace `crea-seo-geo-aide-livrable`.

## Principe

Chaque commande `/seo-...` applique le même protocole :
1. l'étudiant écrit d'abord sa proposition ;
2. l'IA challenge, pose des questions, donne des indices, sans rédiger ;
3. elle refuse de faire à sa place ;
4. l'étudiant justifie (quoi, pourquoi, pour qui, comment) ;
5. la commande se termine par « Ce que tu as décidé » et les points ouverts.

Exception : `/seo-page-html` (bonus facultatif) génère une page HTML après validation des décisions, avec chaque bloc étiqueté « Décision de l'étudiant » ou « Rédigé par l'IA ».

## Commandes

Ordre conseillé : `/seo-demarrer` → `/seo-synthese` → `/seo-presentation` → `/seo-cibles` → pour chaque produit et prestation : `/seo-mots-cles`, `/seo-contenu`, `/seo-page-cible`, `/seo-page-conversion`, `/seo-page-reassurance`, `/seo-page-title`, `/seo-page-hn` → `/seo-geo`, `/seo-maps`, `/seo-youtube`, `/seo-hors-site` → `/seo-relire`. `/seo-suite` indique la prochaine commande.

## Installation

- **Claude (claude.ai)** : importer le dossier comme skill, puis écrire par exemple « /seo-cibles » dans la conversation.
- **Claude Code** : copier `commands/*.md` dans `.claude/commands/` (une commande `/seo-...` par fichier), ou installer le dossier comme skill.
- **ChatGPT, Gemini, Mistral, autres** : pas de commandes `/`. Ouvrir `commands/<nom>.md`, copier son contenu et le coller en premier message. Chaque fichier est autonome.

À tester dans l'outil réellement utilisé avant le cours : le comportement des commandes dépend de chaque outil.

## Limites

Un étudiant peut contourner le protocole en demandant la réponse à une autre IA. L'export des conversations et la justification orale restent le garde-fou.
