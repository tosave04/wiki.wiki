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
