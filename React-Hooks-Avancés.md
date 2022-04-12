[Accueil](home) > Utilisation des Hooks Avancés

# React Hooks Avancés

## useReducer

`useReducer` prend comme arguments : 
* `reducer` qui est la logique de fonctionnement avec les signatures
  * `state` états actuels de `useReducer` (1 état ou un objet d'états)
  * `action` c'est le retour du `dispatch` (définie les changements ou les actions à effectuer)
* `initialState` la ou les valeurs initiales des states
* `init` (option) Créer l’état local initial paresseusement

Les retours sont : 
* `state` l'ensemble des états associés au `useReducer`
* `dispatch` qui permet de définir l'action à effectuer ou les états à modifier

`payload` 'charge utile" souvent utilisé pour envoyer une valeur par `dispatch`

```jsx
const reducer = (state, action) => {
  if (action.type = 'INCREMENT') {
    return {...state, compteur: state.compteur + action.payload, random: Math.random()}
  }
  else throw new Error("Action non supportée")
}

const [state, dispatch] = React.useReducer(reducer, {compteur: 0, random: 0})

const increment = (quantite = 1) => disptach({type: 'INCREMENT', payload: quantite})

<p>Le compteur affiche {state.compteur} et la valeur aléatoire est {state.random}</p>
<input type="button" onClick={() => increment(10)} value="+10" />
```

Avec `useState` on a un `state` qu'on peut modifier nous même avec `setState()`

Avec `useReduce` on prend le `state` initial et on lui applique une logique dans le `reducer` et on applique des changements par `dispatch()`

`useReduce` prend souvent un objet de `state`, ce qui permet de gérer plusieurs états

## Optimisation par mémoïsation

### useCallBack

`useCallBack` optimise les fonctions gourmandes

Mémoïse une fonction (met en mémoire la structure) puis la renvoie
```jsx
const memoizedCallback = useCallback(
  () => { // La fonction à mémoïser
    doSomething(a, b);
  },
  [a, b], // Le tableau de dépendances qui déclenchent la re-mémoïsation de la fonction
)
```

Exemple d'application : [useFetchData.js](https://github.com/tosave04/wiki/blob/main/useFetchData.js) `useReducer` `useCallback` `Hook personnalisé`

### useMemo

`useMemo` mémoïse et retourne le résultat au lieu de la fonction
```jsx
const memoizedValue = useMemo(() => computeExpensiveValue(a, b), [a, b])
// useMemo(() => La fonction, [Tableau de dépendance])
```

## useLayoutEffect

Signature identique à celle de `useEffect`

`useLayoutEffect` s’exécute de manière synchrone après que toutes les mutations du DOM ont eu lieu

**Avant** que le navigateur ait pu procéder à l’affichage

à n'utiliser que dans des cas très spécifiques ou `useEffect` peut poser problème

## forwardRef

`forwardRef` crée un composant React qui transfère la valeur de l’attribut `ref` qu’il reçoit à un autre composant plus bas dans l’arbre.

Pour attribuer l'utilisation de ref sur un composant on l'encapsule

```jsx
const Composant = forwardRef(({...props}, ref) => Le composant encapsulé avec ref en plus des props)
```

## useImperativeHandle

Personnalise l’instance de `ref` et permet l'utilisation de fonctions impératives personnalisées par le `parent`

useImperativeHandle s'utilise avec une encapsulation du composant concerné par `forwardRef`

```jsx
function FancyInput(props, ref) {
  const inputRef = useRef() // On défini la ref interne de input
  useImperativeHandle(ref, () => ({ // Objet de fonctions impératives utilisables
    focus: () => {
      inputRef.current.focus()
    }
  }))
  return <input ref={inputRef} ... />
}
FancyInput = forwardRef(FancyInput) // Encapsulation par forwardRef

// Exemple dans un parent qui a besoin d'appeler focus()
const composantRef = React.useRef() // On défini la ref de FancyInput
const handleCheck = () => composantRef.current.focus() // On utilise la fonction impérative
return <FancyInput ref={composantRef} onChange={handleCheck} />
```

## useContext

### Context

Permet de s'affranchir du `Props Drilling` en passant des `props` vers les composants enfants

```jsx
const MonContext = React.createContext(1) // On crée le contexte avec une valeur initiale

function App() {
  [...]
  <MonContext.Provider value={1}> {/* On peut modifier la valeur de MonContext */}
    <Enfants />
  </MonContext.Provider>
  // value peut contenir ce qu'on veut, y compris des state, setState
}

function Enfants() {
  const value = React.useContext(MonContext) // On récupère la valeur de MonContext.Provider
  return `La valeur de MonContext est ${value}`
}
```

### Provider

Exemple de `Provider` plus poussé et détaillé
```jsx
// (1) On déclare un Context
const MonContext = React.createContext()

// (2) On crée le Provider qui va gérer les données du Context
function MonProvider(props) {
  const [exemple, setExemple] = React.useState(initialValue)
  const value = [theme, setTheme]
  // value peut contenir ce qu'on veut, objet, reducer, fonction ...
  // props contient notamment children, càd les composants wrappés
  return <ThemeContext.Provider value={value} {...props} />
}

// (3) On wrap les composants concernés
function App() <ThemeProvider><Enfants /></ThemeProvider>

// On utilise les données stockées dans le Context
function Enfants() {
  const [theme, setTheme] = React.useContext(MonContext) // On peut maintenant utiliser setTheme
  return `La valeur de MonContext est ${value}`
}
```

### Consumer

On crée un `consumer` pour nous simplifier l'utilisation de `useContext` tout en gérant les erreurs
```jsx
function useTheme() {
  const context = React.useContext(ThemeContext)
  if (!context) {
    throw new Error('useTheme doit etre dans ThemeProvider')
  }
  // On peut adapté le code et le retour comme tout state manager
  // Ici on admet que le context ne gère que les Theme
  return context
}
```

## useDebugValue
