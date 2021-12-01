[Accueil](home) > Les Designs Patterns de React

# Les Designs Patterns de React

## Proxy Components

Ce sont des Components réutilisables (ex: fragment)

```jsx
function Button(props) {
  return <div {...props}></div>
}

const affichage = <Button prop1={a} prop2={b}>La prop Children</Button>
```

## Props Functions

On peut passer des fonctions en Props dans des Components

```jsx
function Calcul({nb1, nb2, operation}) {
  const opName = operation.name // Permet de récupérer le nom de la fonction
  const resultat = operation(nb1, nb2)
  return <div>L'opération {opName} de {nb1} et {nb2} donne {resultat}</div>
}

const somme = (a, b) => a + b
const affichage = <Calcul nb1={5} nb2={10} operation={somme} />
```

⚠️ Lorsqu'on passe une fonction dans un évènement, `React` renvoi comme 1er paramètre un `event`

```jsx
const handleClick = (a = nb1, b = nb2) => {setTest(a + b)} // Retournera [object] car a est un event

<div onClick={handleClick}>{test}</div>

<div onClick={() => handleClick(50, 50)}>{test}</div> // Avec paramètres
```

⚠️ Si on utilise un `state` on peut passer par exemple une fonction `handleClick` en `onClick`, mais on ne peut pas définir des valeurs dans `handleClick` sinon ça boucle infini.

🆗 Pour que ça fonctionne on utilise une fonction fléchée

```jsx
const [test, setTest] = setState("Click sur moi")
const handleClick = (a, b) => {setTest(a + b)}

<div onClick={handleClick(50, 50)}>{test}</div> // Ne fonctionnera pas !
<div onClick={() => handleClick(50, 50)}>{test}</div> // OK
```

## HOC

un composant d’ordre supérieur `HOC` est une fonction qui accepte un composant et renvoie un nouveau composant après lui avoir appliqué des changements.

```jsx
// Notre HOC
// On y passe les props de base + de la nouvelle data
const withChangement = (WrappedComponent, selectData) => {
  return props => {
    // Nos calcules pour obtenir du data
    return <WrappedComponent data={data} {...props} />
  }
}

// On applique notre HOC sur le composant Toto
const TotoWithChangement = withChangement(
  Toto,
  DataSource
)

// On pense à injecter la data de withChangement
const Toto = ({data}) => {
  <div key="{data.id}">{data.texte}</div>
}

<TotoWithChangement />
```

## Props Drilling

On fait transiter des pops de composant à composant

```jsx
const Toto = ({data}) => return <p>Le contenu de la data est : {data}</p>

const Header = ({data}) => return <div><Toto data={data} /></div>

const App = () {
  const data = 'une donnée quelconque'
  return <Header data={data} />
}
```

⚠️ Attention ça peut devenir lourd s'il y a trop de sous-composants !

## State Hoisting

On peut remonter des states communs vers un composant parent

```jsx
const [data] = React.useState("Une donnée par défaut")

return (
  <>
    <Header data={data} /> // On passe en props comme d'hab
    <Affichage data={data} />
  </>
)
```

## Lifting State Up

Permet de partager des `states` avec des composants proches, remonter les `states` dynamiquement dans le composant parent

```jsx
const [data, setData] = React.useState("Une donnée par défaut")

return (
  <>
    <Header onDataChange={newData => setData(newData)} />
    <Affichage data={data} />
  </>
)
```
