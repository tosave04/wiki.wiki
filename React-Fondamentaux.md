[Accueil](home) > Les Fondamentaux de React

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

## Bases du JSX
[Documentation JSX](https://fr.reactjs.org/docs/introducing-jsx.html)

```jsx
// Sont des éléments équivalents : 

const titreEl = React.createElement('h1', {id: 'titre1', class: 'style1'}, 'Titre principal')

const titreEl = <h1 id="titre1" class="style1">Titre principal</h1>

const attrId = 'titre1'
const attrClass = 'style1'
const children = 'Titre principal'
const titreEl = <h1 id={attrId} class={attrClass}>{children}</h1>

const props = {attrId, attrClass}
const titreEl = <h1 {...props}>{children}</h1>

const props = {attrId, attrClass, children}
const titreEl = <h1 {...props}></h1>
```

## Fragment
❌ Ne fonctionne pas : `const children = <h1>bienvenue</h1><h2>bienvenue</h2>`

En JSX les nœuds doivent être encapsulés, solution `React.Fragment`
([documentation](https://fr.reactjs.org/docs/fragments.html)) : 

```jsx
const children = <div><h1>bienvenue</h1><h2>bienvenue</h2></div> // ajout d'une div <- A NE PAS FAIRE !

const h1Element = <h1>bienvenue</h1>
const h2Element = <h2>bienvenue</h2>
const children = (<React.Fragment>{h1Element}{h2Element}</React.Fragment>)

const children = (<>{h1Element}{h2Element}</>)
```

## Composants et Props
### Création d'un composant
Déclaration d'un composant ❌ `function welcome(props){}` Il faut une majuscule !

✔️ `function Welcome({class, children}){}` On peut décomposer les `props`

Les `props` sont en lecture seule, elles ne sont pas modifiées dans le composant

Ne pas oublier `Babel` dans la balise `<script type="text/babel">`

```jsx
function Welcome({color, children}) {
  return <p style="color:{color};">Bonjour {children}</p>
}

const resultat = Welcome({color: 'red', children: 'Thomas'})

const resultat = <Welcome color="red">Thomas</Welcome>

const children = 'Thomas'
const color = 'red'
const props = {children, color}
const resultat = <Welcome {...props} />
```

Si un composant `return null` il n'affichera rien

### Validation PropType
On fait des tests de valisation sur les Props |
[Documentation PropTypes](https://fr.reactjs.org/docs/typechecking-with-proptypes.html)

❌ Obsolète avec l'utilisation de TypeScript

```jsx
<script src="https://unpkg.com/prop-types@15.7.2/prop-types.js"></script>

function Welcome({color, children}) {...}

Welcome.propTypes = {
  color: PropTypes.string, // Doit être une chaîne de caractères
  children: PropTypes.string..isRequired // Est également requis
}
```

## Style CSS en React
On peut importer du CSS avec `import 'chemin/relatif/style.css'`

```html
// En CSS classique
<div class="warning" style="background-color: red; margin-top: 10px;"></div>
```

`class` devient `className`,
[Différences éléments DOM](https://fr.reactjs.org/docs/dom-elements.html) et on doit utiliser du
[camelCase](https://textedit.tools/camelcase)

```jsx
<div className="warning" style="{{backgroundColor: red, marginTop: 10px}}"></div> // en React
```

On se souvient des Spreads
```jsx
const style = {font-size: '2em', backgroudColor: 'black'} // Des props
const color = 'white' // Une prop

<div style={{color, border: '1px solid', ...style}}> // On regroupe en un objet
```
⚠️ L'ordre est important, les derniers styles seront en surcharge

## Rendu de tableaux

⚠️ En React les props `key` sont obligatoires sur des éléments de même types quand ils sont dans un même noeud

```jsx
<ul>
  <li key="1"><li key="1"><li key="1">
</ul>
```

🔗 [Manipulation des tableaux (Array)](https://github.com/tosave04/wiki/wiki/JavaScript-ES6#array)

## useRef et useState

Avec `useRef` on fait un composant non contrôlé (équivalent à `createRef`)
```jsx
const persoRef = React.useRef()
persoRef.current.value = 'nouvelle valeur'

return (
<input type="text" name="perso" ref={persoRef} />
)
```

On préfère useState pour contrôler les évènements (composant contrôlé)
```jsx
const [perso, setPerso] = React.useState('valeur par défaut')
const handleChange = event => setPerso('nouvelle valeur, on peut utiliser une fonction')

return (
<input type="text" name="perso" onChange={handleChange} />
<div>{perso}</div> // On affiche la valeur en temps réel
)
```