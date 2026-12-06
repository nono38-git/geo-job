# GéO jOb

Appli de veille emploi géomètre-topographe à moins de 100 km de Grenoble.

Appli en ligne : https://claude.ai/artifact/1FaEKain38SkzavfQJntkE

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `index.html` | l'appli complète (HTML, CSS et JavaScript dans un seul fichier) |
| `data/offres.json` | les 82 offres d'emploi au 6 décembre 2026 |
| `data/entreprises.json` | les 220 entreprises au 6 décembre 2026 |
| `icone/` | l'icône en SVG et PNG |

L'appli lit ses données dans la base partagée de l'artefact Claude (`window.claude`). Ouverte en dehors de claude.ai, la page s'affiche mais reste vide : les fichiers de `data/` sont une copie de sauvegarde. Le suivi personnel (favoris, postulé, écarté) n'est pas copié ici.

## Règles de tri

- offres de moins de 6 mois, à moins de 100 km de Grenoble à vol d'oiseau ;
- « Nouvelle » = publiée il y a moins de 14 jours ;
- seulement les postes et entreprises liés au métier de géomètre-topographe ou accessibles avec un BTS Métiers du géomètre-topographe et de la modélisation numérique ;
- aucune adresse, aucun e-mail ni aucun salaire inventé : seulement ce qu'une page publique affiche.

## Icône

Cible radar, dans le style du radar de l'appli : anneaux de distance en pointillés, croix, station (Grenoble) en triangle au centre, offres en points de couleur.

| Fichier | Usage |
|---|---|
| `icone/geo-job-icone.svg` | source vectorielle, favicon |
| `icone/geo-job-512.png` | grande taille, manifeste |
| `icone/geo-job-192.png` | écran d'accueil Android |
| `icone/geo-job-180.png` | écran d'accueil iPhone (apple-touch-icon) |
| `icone/geo-job-32.png` | favicon PNG |

![Icône GéO jOb](icone/geo-job-512.png)
