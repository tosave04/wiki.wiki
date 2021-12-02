[Accueil](home) > Divers utilisation de React

# Divers utilisation de React

## Appels HTTP Simple

```jsx
React.useEffect(() => { // En fin de chargement de HTML et DOM

  fetch(`https://hn.algolia.com/api/v1/search?query=${query}`) // On appel une API

    .then(response => response.json()) // On décode la réponse de fetch response en Json

    .then(json => json.books) // On traite json

}, [query]) // Uniquement si query est modifié
```

