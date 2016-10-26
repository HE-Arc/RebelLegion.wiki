# Installation

## CSS

1)
> npm install --global foundation-cli

2)
Modifier le fichier app.scss dans resources\assets\sass
> // Foundation
> @import "node_modules/foundation-sites/scss/foundation";
> @include foundation-everything;

3)
lancer gulp pour produire app.css (qui est inclus le header du site).
> gulp

## Javascript

ajouter les lignes suivantes à la fin des pages du site (footer) :
> <script src="js/foundation.js"></script>
> <script>
>   $(document).foundation();
> </script>