[Accueil](home) > Divers utilisation de React

# Divers utilisation de React

## Appels HTTP Simple (fetch)

```jsx
React.useEffect(() => { // En fin de chargement de HTML et DOM

  fetch(`https://hn.algolia.com/api/v1/search?query=${query}`) // Appel API qui retourne une promise

    .then(response => response.json()) // On décode avec json() qui retourne une promise

    .then(json => setData(json.hits)) // On traite la promise json

    .catch(err => setError(err)) // On traite les erreurs

}, [query]) // Uniquement si query est modifié dans le composant
```

## Appels HTTP Avancés

