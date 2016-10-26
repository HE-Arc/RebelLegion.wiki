# Installation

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