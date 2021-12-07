[Accueil](home) > Utilisation des Hooks

# Cycle de vie (simplifié)

* **Mounting**
  * Création du composant
  * Initialisation des `states`, `props` ...
  * Render : Rendu initial (Génération du `DOM`, `HTML` ...)
  * Déclenchement des `effects`

* **Updating** - Lorsqu'il y a un changement (`states`, `props` ...)
  * Mise à jour du rendu
  * Nettoyage (cleanup) puis déclenchement des `effects`

* **Unmounting** - Lorsqu'on détruit le composant, quitte la page ...
  * Nettoyage des `effects`
  * Destruction du composant ...

# Utilisation des Hooks

⚠️ Appeler toujours les `Hooks` à la racine des composants (interdit dans les boucles, if ...)

⚠️ Uniquement dans des composants `React`

## React.useState

### Utilisation de useState

```jsx
const [data] = React.useState("Une donnée")

const [data, setData] = React.useState("Une donnée par défaut")
setData("La nouvelle donnée")
```

Voir
[State Hoisting](React-Designs-Patterns#state-hoisting) et
[Lifting State Up](React-Designs-Patterns#lifting-state-up) pour une utilisation plus poussée

### Utilisation des variables locales

```jsx
localStorage.setItem('email', event.target.value)
const localstorage = window.localStorage.getItem('email') // window. facultatif
```

⚠️ La clé et la valeur sont forcément des `string`, pour stocker des objets on peut utiliser `JSON`

```jsx
const monJson = JSON.stringify(valeur) // On encode en Json
const maValeur = JSON.parse(monJson) // On décode du Json
```

`localstorage` reste stocké VS `sessionStorage` qui s'efface à la fermeture de la page

### Lazy initialisation

Pour initialiser un `useState` avec une opération couteuse (ex: fonction longue ou `localStorage`)

Ce qui permet de ne pas faire d'appels en boucle

```jsx
const [data, setData] = React.useState(() => "fonction longue" || "Une donnée par défaut")
// Pour éviter la boucle on utilise une fonction () =>
// Si l'appel ne retourne rien on peut par exemple utiliser || (ou) pour définir une valeur
```

[Documentation useState](https://fr.reactjs.org/docs/hooks-state.html)

## React.useEffect

Les `useEffect` s'exécutent qu'après que `React` est modifié le `DOM`

Permet l'exécution d'effet de bord dans les fonctions composants

```jsx
useEffect(() => {
  // Action à effectuer ici ... ex: Changement de titre, abonnement et utilisation API
  document.title = `Vous avez cliqué ${count} fois`

  // Optionnel : On peut effectuer un nettoyage des effets en retournant une fonction
  return () => {"ex: Désabonnement d'une API"}

  // Optionnel : On peut passer une liste de variables en 2nd argument
  // L'effet ne sera pas exécuté tant que ces variables n'auront pas étés modifiées
  // Peut contenir des states ou des props
}, [count])
```

Autrement dit, seulement si `input` _(option)_ est modifié on exécute `effect` et on retourne la fonction de `cleanup` _(option)_

```jsx
useEffect(() => {
  effect
  return () => {cleanup}
}, [input])
```

S'il n'y a pas de `input`, on exécute `effect` à chaque update du composant

Il est possible d'utiliser plusieurs `useEffect` dans un même composant, ce qui simplifie l'organisation du code

[Documentation useEffect](https://fr.reactjs.org/docs/hooks-effect.html)

## React.useContext

## React.useRef

`useRef` Contient une valeur modifiable dans sa propriété `.current`

### Stocker des données

On peut y stocker des données utilisables pendant tous le cycle de vie du composant

⚠️ Le changement d'une valeur de `useRef` n'entraîne pas un rafraîchissement du composant !

```jsx
const refContainer = useRef(initialValue)
refContainer.current // Pour accéder au contenu
```

### Accéder à un enfant

```jsx
// 2) Permet de créer une référence vers un élément du DOM (comme document.getElementById)
const inputEl = useRef(null)

// 3) Usage ex : On donne le focus à l'élément input dont la `ref` est `inputEl`
const onButtonClick = () => {
  inputEl.current.focus()
}

// 1) On donne la ref à input pour ensuite y faire référence avec le useRef
return (
  <>
    <input ref={inputEl} type="text" />
    <button onClick={onButtonClick}>Donner le focus au champ</button>
  </>
)
```

[Documentation useRef](https://fr.reactjs.org/docs/hooks-reference.html#useref)

## React.useReducer
