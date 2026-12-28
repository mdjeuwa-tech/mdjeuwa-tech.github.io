# Règlement de discipline générale : recherche

Application de consultation des textes militaires : le règlement de discipline générale des Forces de Défense (décret n° 2007/199, 151 articles et 309 fautes avec les sanctions maximales par grade) et le Code de justice militaire (loi n° 2017/012, 71 articles).

Le texte officiel fait foi.

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `index.html` | L'application complète. Les données sont intégrées à la page. |
| `sw.js` | Service de cache : permet l'usage hors connexion après un premier chargement. |
| `manifest.webmanifest` | Installation sur l'écran d'accueil (Android, iPhone). |
| `icon-192.png`, `icon-512.png` | Icônes de l'application. |
| `data/rdg_index.json` | Articles du règlement (référence). |
| `data/rdg_fautes.json` | Fautes de l'annexe IV et sanctions (référence). |
| `data/code_justice_militaire.json` | Code de justice militaire, loi n° 2017/012 (référence, 71 articles). |
| `.gitlab-ci.yml` | Publication sur GitLab Pages. |
| `.nojekyll` | Désactive le traitement Jekyll sur GitHub Pages. |

## Publier

**GitHub Pages**
1. Créer un dépôt, puis y envoyer tous ces fichiers.
2. Settings > Pages > Source : branche `main`, dossier `/ (root)`.
3. L'adresse est `https://<utilisateur>.github.io/<dépôt>/`.

**GitLab Pages**
1. Créer un projet et y envoyer tous ces fichiers.
2. Le fichier `.gitlab-ci.yml` publie le site à chaque mise à jour de la branche principale.
3. L'adresse est affichée dans Deploy > Pages.

## Mettre à jour

- Modifier le contenu : il faut régénérer `index.html` à partir des données.
- Après toute mise à jour du site, changer la version du cache dans `sw.js` (`const CACHE = "rdg-v2"`, puis `rdg-v3`…). Sans ce changement, les téléphones gardent l'ancienne version.

## Points à connaître

- L'écran de matricule (format lettre, année, barre, numéro) est un contrôle d'affichage. Il ne protège pas le texte : une page publique est lisible par qui a l'adresse.
- Un dépôt public rend le code et le texte visibles de tous. Pour une restriction réelle, il faut un contrôle côté serveur.
- Les points à faire valider avant diffusion sont listés dans les fichiers de données (champs `note`).
