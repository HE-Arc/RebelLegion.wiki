# Installation

## CSS

1. Install Zurb Foundation

        npm install --global foundation-cli

2. Modifier le fichier app.scss dans resources\assets\sass

        // Foundation
        @import "node_modules/foundation-sites/scss/foundation";
        @include foundation-everything;

3. Lancer gulp pour produire app.css (qui est inclus le header du site).

        gulp

## Javascript

ajouter les lignes suivantes à la fin des pages du site (footer) :

```html
<script src="js/foundation.js"></script>
<script>
   $(document).foundation();
</script>
```

et copier le fichier "node-modules/foundation-sites/dist/foundation.js" dans "public/js/"
