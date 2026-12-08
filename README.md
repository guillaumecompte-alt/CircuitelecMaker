# CircuitelecMaker

Éditeur de schémas électriques pour le collège, sur une feuille à grands carreaux (Seyès).

En ligne : https://circuits.outilotheque.fr

## Fonctions

- Symboles : générateur, pile, lampe, moteur, interrupteur ouvert, interrupteur fermé, diode, résistance.
- Pose sur le quadrillage, rotation par quart de tour : 4 orientations par symbole (un demi-tour inverse + et − du générateur et de la pile ; les lettres et les signes restent droits).
- Fils tracés de nœud en nœud, en angles droits ; points de dérivation automatiques.
- Étiquettes (L1, K, G…), annuler / rétablir, sauvegarde automatique dans le navigateur.
- Export PNG recadré, avec ou sans quadrillage, à 300 ppp : un carreau = 8 mm une fois collé dans Word.

Raccourcis : `F` fil · `V` sélection · `R` pivoter · `Suppr` effacer · `Échap` terminer un fil · `Ctrl+Z` annuler.

## Ajouter un symbole

Dans `index.html`, l'objet `SYMBOLS` décrit chaque symbole en carreaux, sur un axe horizontal de x = −2 à x = +2
(les bornes sont aux extrémités) :

- `['l', x1, y1, x2, y2]` segment
- `['c', x, y, r]` cercle
- `['d', x, y]` point (borne)
- `['r', x, y, largeur, hauteur]` rectangle vide · `['f', x, y, largeur, hauteur]` rectangle plein
- `['p', [[x, y], …]]` polygone vide (ex. triangle de la diode)
- `glyphs` : `['+', x, y]`, `['-', x, y]` ou une lettre `['G', x, y]`, `['M', x, y]` — toujours dessinés droits

Trait : gris `#4a4a4a`, épaisseur 0,115 carreau.

## Structure

- `index.html` — l'application complète (HTML, CSS et JavaScript, sans dépendance).
- `worker.js` — Worker Cloudflare qui sert la page.
- `wrangler.toml` — configuration de déploiement (`npx wrangler deploy`).
