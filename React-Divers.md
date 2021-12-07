[Accueil](home) > Divers utilisation de React

# Divers utilisation de React

## Appels HTTP (fetch)

```jsx
React.useEffect(() => { // En fin de chargement de HTML et DOM

  fetch(`https://hn.algolia.com/api/v1/search?query=${query}`) // Appel API qui retourne une promise

    .then(response => response.json()) // On décode avec json() qui retourne une promise

    .then(json => setData(json.hits)) // On traite la promise json

    .catch(err => setError(err)) // On traite les erreurs

}, [query]) // Uniquement si query est modifié dans le composant
```

## ErrorBoundary

Après un `catch` qui stock les `error` on test s'il y a une erreur `if(error)` et on lève une exception qu'on défini à l'aide de `throw`

```jsx
if(error) {
  throw error
}
```

Ensuite on utilise `ErrorBoundary` pour entourer `wrapper` le composant pour lequel on veut traiter les erreurs

[Documentation ErrorBoundary](https://fr.reactjs.org/docs/error-boundaries.html)

Il existe une dépendance à installer avec `npm install --save react-error-boundary`

[Github react-error-boundary](https://www.npmjs.com/package/react-error-boundary)

```jsx
import {ErrorBoundary} from 'react-error-boundary'

// Il faut donner une key unique pour que ErrorBoundary n'affiche pas une erreur de façon persistante
// FallbackComponent est le composant qui va être affiché en cas d'erreur
// Sinon c'est le composant enfant MonComposant qui sera afficher normalement

<ErrorBoundary key={keyUnique} FallbackComponent={ErrorDisplay}>
  <MonComposant />
</ErrorBoundary>
```



