# Pokemon shop – Boutique Pokémon en JavaScript

Mini site e-commerce fictif qui vend des Pokémon. Les données (noms, images, statistiques) viennent de l'API publique [PokéAPI](https://pokeapi.co/).

## Fonctionnement

- **`index.html`** – page d'accueil « Pokemon shop ». `script.js` récupère les 100 premiers Pokémon sur PokéAPI, puis crée pour chacun une carte avec son nom, son image, un prix aléatoire et un bouton **Buy**.
- **`produit.html`** – fiche d'un Pokémon. On y arrive en cliquant sur le nom d'un Pokémon (`produit.html?name=<nom>`). La page appelle PokéAPI et affiche l'image et les statistiques de base (PV, attaque, défense…).
- **`panier.html`** – page « Mon panier ». Le panier est enregistré dans le `localStorage` du navigateur.

> Le panier est encore en cours de développement : une partie du code de `script.js` (gestion des quantités, affichage du panier) n'est pas terminée.

## Technologies

- HTML5
- SCSS compilé en CSS (`style.scss` → `style.css`)
- JavaScript natif (`fetch`, manipulation du DOM, `localStorage`)
- [PokéAPI](https://pokeapi.co/)

## Structure

```
Javascript_pokemon/
├── index.html     # liste des Pokémon à vendre
├── produit.html   # fiche détaillée d'un Pokémon
├── panier.html    # panier
├── script.js      # appels à PokéAPI et logique de la boutique
├── style.scss     # styles source
├── style.css      # styles compilés
└── img/           # logo et icône du panier
```

## Lancer le projet

Une connexion internet est nécessaire pour joindre PokéAPI.

```bash
git clone https://github.com/herm09/Javascript_pokemon.git
cd Javascript_pokemon
```

Ouvrir `index.html` dans un navigateur, ou mieux, lancer un petit serveur local (par exemple l'extension *Live Server* de VS Code, ou `npx serve .`).

### Modifier les styles

Les styles sont écrits en SCSS. Pour recompiler `style.css` après une modification :

```bash
npx sass --watch style.scss style.css
```
