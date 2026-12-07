# ABD 360, application utilisateur

Application web installable (PWA) du cabinet ABD 360. Publiée sur https://abd360.fr/ par GitHub Pages.

## Contenu du dépôt

| Fichier | Rôle |
| --- | --- |
| `index.html` | Toute l'application : pages, styles et code (un seul fichier). |
| `manifest.json` | Déclaration PWA : nom, couleurs, icônes, portée. |
| `sw.js` | Service worker minimal, nécessaire à l'installation. |
| `icon-*.png` | Icônes de l'application (180, 192, 512 et version "maskable"). |
| `ambiance.mp3` | Ambiance sonore facultative, boucle de 60 secondes. |
| `CNAME` | Domaine personnalisé `abd360.fr`. |

L'administration est dans un dépôt séparé (`abd360-admin`), avec sa propre adresse.

## Principes

- Aucune musique ni aucun son au démarrage. L'ouverture est silencieuse.
- L'ambiance se lance uniquement avec le bouton ♪ (lecture, pause, volume). Elle est déclarée au système (Media Session) : sur Android et sur ordinateur, les commandes de lecture du système fonctionnent. Sur iPhone, la lecture continue en arrière-plan tant que Safari ou l'application installée reste ouverte, mais elle peut s'arrêter écran verrouillé.
- Les données des comptes sont dans Supabase (authentification et base). L'application n'embarque aucun secret : seule la clé publique du projet est dans le code ; l'accès aux données est limité par les règles de sécurité de la base.
- La "vidéo du jour" est saisie dans l'administration (lien YouTube, Vimeo ou Dailymotion) et affichée dans les comptes entreprise connectés.

## Modifier le site

1. Modifier `index.html` (repérer les fonctions par leur nom : `marketing`, `showModule`, `vidCard`, `toggleMusic`, `signin`).
2. Contrôler la syntaxe du script, puis tester en local (`python3 -m http.server`).
3. Déposer le fichier dans le dépôt. GitHub Pages publie en une à deux minutes.
4. Vérifier le site en ligne, sur téléphone aussi.

## Règles de contenu

- Tout ce qui est affirmé sur le site doit être vérifié et formulé de façon formelle.
- Le cabinet ABD 360 et la société ISP sont distincts : ni SIRET ni adresse de messagerie d'ISP sur le site. "ISP — Intégral Sécurité Protection" n'apparaît que comme nom de la formule à 79 €.
- Pas de tiret long dans les textes visibles.
