[Accueil](home) > Les bases du JavaScript

# Les Fondamentaux de React

## React et ReactDOM
### Insérer les bibliothèques
Bibliothèques à utiliser dans le `head` (ici source serveur unkg)
```jsx
<script src="https://unpkg.com/react@17.0.2/umd/react.development.js"></script> // React
<script src="https://unpkg.com/react-dom@17.0.2/umd/react-dom.development.js"></script> // ReactDOM
<script src="https://unpkg.com/@babel/standalone@7.15.1/babel.js"></script> // Babel JSX
```

### Manipulations basiques
Documentations
[React.createElement](https://fr.reactjs.org/docs/react-api.html#createelement) |
[ReactDOM.render](https://fr.reactjs.org/docs/react-dom.html#render)

```jsx
<div id="root"></div> // Point d'accès par défaut de l'app

const rootElement = document.getElementById('root') // Récupère l'élément root
const nomElement = React.createElement('type', {props}, children)
// type : Le type de l'élément ex: 'div'
// {props} : Les attributs sous forme d'objet ex: {id: 'contenu', class: 'colorRed'}
// children : Contenu de l'élément, une chaîne pour du texte ou un tableau d'autres éléments

// children peut aussi être passé dans les props, équivalent :
const titreEl = React.createElement('h1', null, 'Titre principal')
const titreEl = React.createElement('h1', {children: 'Titre principal'})

ReactDOM.render(divEl, rootEl) // Intègre divEl dans rootEl
```


## JSX

## Composants et Props

