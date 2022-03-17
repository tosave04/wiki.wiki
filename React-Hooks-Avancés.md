[Accueil](home) > Utilisation des Hooks Avancés

# React Hooks Avancés

## useReducer

`useReducer` prend comme arguments : 
* `reducer` qui est la logique de fonctionnement avec les signatures
  * `state` un état ou un objet de plusieurs états
  * `action` la définition de l'action à effectuer
* `initialState` la ou les valeurs initiales des states
* `init` (option) Créer l’état local initial paresseusement

Les retours sont : 
* `state` l'ensemble des states
* `dispatch` qui permet de définir l'action à effectuer

`payload` 'charge utile" souvent utilisé pour envoyer une valeur (nom optionnel)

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

Avec `useReduce` on prend le `state` initial et on lui applique une action prédéfinie dans le `reducer` avec les réglages de `dispatch()`

`useReduce` prend souvent un objet de `state`, ce qui permet de gérer plusieurs valeurs
