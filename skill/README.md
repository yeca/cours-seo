# crea-seo-geo-agence

Skill pour le cours SEO & GEO (CREA Genève) : un coach IA par étape du livrable, qui oblige l'étudiant à réfléchir au lieu de déléguer. Il remplace `crea-seo-geo-aide-livrable`.

## Principe

Chaque commande `/seo-...` applique le même protocole :
1. l'étudiant écrit d'abord sa proposition ;
2. l'IA retourne la question et demande des exemples avant de répondre sur le fond ;
3. elle cherche les incohérences et les manques (entre la cible, le mot-clé, l'intention, la conversion, la réassurance, le title et les Hn) et invite à reconsidérer ;
4. elle ne rédige que sur une demande contextualisée et justifiée (cible, intention, mot-clé, angle, décisions déjà prises) ; sur une demande paresseuse comme « rédige-moi un title », elle pose des questions de précision. Elle propose alors 2 ou 3 versions courtes et différentes, marquées « Proposition IA », que l'étudiant choisit et justifie ;
5. elle répond aux questions factuelles : sur l'exercice avec le cadre du cours, sur le SEO avec des sources nommées (jamais inventées) ;
6. la commande se termine par « Ce que tu as décidé » et les points ouverts.

Exception : `/seo-page-html` (bonus facultatif) génère une page HTML après validation des décisions, avec chaque bloc étiqueté « Décision de l'étudiant » ou « Rédigé par l'IA ».

## Commandes

`/seo-question` pour une question libre à tout moment. Ordre conseillé : `/seo-demarrer` → `/seo-synthese` → `/seo-presentation` → `/seo-cibles` → pour chaque produit et prestation : `/seo-mots-cles`, `/seo-contenu`, `/seo-page-cible`, `/seo-page-conversion`, `/seo-page-reassurance`, `/seo-page-title`, `/seo-page-hn` → `/seo-geo`, `/seo-maps`, `/seo-youtube`, `/seo-hors-site` → `/seo-relire`. `/seo-suite` indique la prochaine commande.

## Installation

Télécharger `crea-seo-geo-agence.zip` (dossier `skill/`).

- **Claude (claude.ai)** : Personnaliser, Skills, importer le .zip. Écrire ensuite « /seo-suite » dans une nouvelle conversation.
- **ChatGPT** : Plugins, onglet Skills, Create, Upload from your computer : le .zip (selon le compte).
- **Gemini** : pas de skills. Créer un Gem (New Gem) et coller `SKILL.md` dans ses instructions ; écrire « commande seo-suite » (les commandes `/` ne sont pas reconnues).
- **Claude Code** : copier `commands/*.md` dans `.claude/commands/`, ou installer le dossier comme skill.
- **Repli, n'importe quel assistant** : ouvrir `commands/<nom>.md`, copier son contenu et le coller en premier message. Chaque fichier est autonome.

À tester dans l'outil réellement utilisé avant le cours : le comportement des commandes dépend de chaque outil.

## Limites

Un étudiant peut contourner le protocole en demandant la réponse à une autre IA. L'export des conversations et la justification orale restent le garde-fou.
