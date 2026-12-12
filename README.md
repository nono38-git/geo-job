<p align="center"><img src="logo/geo-job-logo-carre.png" alt="Logo GéO jOb" width="260"></p>

# GéO jOb

Appli de veille emploi géomètre-topographe à moins de 100 km de Grenoble.

- Version Claude (données en direct, suivi partagé) : https://claude.ai/artifact/1FaEKain38SkzavfQJntkE
- Version GitHub Pages : `https://nono38-git.github.io/geo-job/` (une fois Pages activé)

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `index.html` | l'appli complète (HTML, CSS et JavaScript dans un seul fichier) |
| `data/offres.json` | les offres d'emploi (88 au 11 décembre 2026) |
| `data/entreprises.json` | les entreprises (220 au 11 décembre 2026) |
| `data/meta.json` | date de la dernière mise à jour et bilan de la synchro |
| `manifest.webmanifest` | pour ajouter l'appli à l'écran d'accueil du téléphone |
| `icone/` | l'icône radar en SVG et PNG |
| `logo/` | le logo carré en SVG et PNG |

## Comment ça marche

- Dans claude.ai, la page lit la base de l'artefact Claude (`window.claude`).
- Sur GitHub Pages, la même page lit les fichiers de `data/`. Ils sont mis à jour par la synchro automatique du vendredi à 1h (heure de Paris).
- Sur GitHub Pages, les favoris et les statuts (Postulé, Contactée, Écarter) restent dans le navigateur utilisé : ils ne se partagent pas avec la version Claude ni entre deux appareils.

## Règles de tri

- offres de moins de 6 mois, à moins de 100 km de Grenoble à vol d'oiseau ;
- « Nouvelle » = publiée il y a moins de 14 jours ;
- seulement les postes et entreprises liés au métier de géomètre-topographe ou accessibles avec un BTS Métiers du géomètre-topographe et de la modélisation numérique ;
- aucune adresse, aucun e-mail ni aucun salaire inventé : seulement ce qu'une page publique affiche.
