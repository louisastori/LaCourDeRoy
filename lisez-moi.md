# Le site de La Cour du Roy

Double-clique sur [index.html](./index.html) pour ouvrir le site dans ton navigateur. Aucune installation ni connexion Internet n'est nécessaire pour afficher la page.

## Les fichiers

- [index.html](./index.html) contient les titres, paragraphes, liens et sections.
- [apparence.css](./apparence.css) contient les couleurs, les espacements et la mise en page sur ordinateur et téléphone.
- [images/logo-club.png](./images/logo-club.png) est le logo du club (optimisé en PNG 8 bits).
- [sitemap.xml](./sitemap.xml) et [robots.txt](./robots.txt) aident les moteurs de recherche (Google Search Console) à indexer le site.
- Le dossier [maquette](./maquette/) contient les références extraites de l'archive originale (ignoré dans [.gitignore](./.gitignore) pour ne pas être publié sur GitHub Pages).

## Comment modifier le site

1. Ouvre le fichier HTML dans ton éditeur et change le texte entre les balises, par exemple `<h1>Mon titre</h1>`.
2. Pour changer une couleur ou une taille, ouvre le fichier CSS. Les commentaires expliquent chaque groupe de règles.
3. Enregistre puis actualise le navigateur avec F5.

Une classe relie le HTML au CSS : `class="carte"` utilise les règles `.carte`. Un lien `href="#contact"` mène à la section portant `id="contact"`. Les règles `@media` adaptent la page aux petits écrans. Les questions se déplient avec les balises HTML `details` et `summary`, sans JavaScript.

## Limites à connaître

Le site utilise uniquement HTML et CSS, sans bibliothèque, sans JavaScript et sans serveur. Il n'y a volontairement aucun formulaire : le bloc de contact affiche le numéro de téléphone et l'adresse e-mail du club. Le téléphone et l'e-mail permettent de contacter le club, et le lien Google Maps ouvre l'itinéraire.

Les textes, dates d'actualités, horaires et coordonnées proviennent de la maquette : les faire confirmer par le club avant publication. Le site est enregistré localement, il n'est pas publié sur Internet. Les polices Georgia et Arial sont installées sur la plupart des ordinateurs pour éviter des téléchargements externes.
