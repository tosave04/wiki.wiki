[Accueil](home) > Prérequis JavaScript ES6

# Prérequis JavaScript ES6

## ESModule
### Export
```jsx
export function somme(a, b) {...}
export let PI = 3.14
export default function multiplication(a, b) {...} // Export par défaut
```

[Doc sur les Import / Export](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/export)

### Import
```jsx
// Récupère l'export par défaut du module 'module-name' dans math
import math from './helper/module-name'
// Parfois : const math = require('./helper/module-name')

import {auteur, PI, somme as sommeRename} from './helper/module-name' // Multi-import

```

## Template litérals
On utilise les backquotes ` `` ` (`AltGr + 7`) pour déclarer un template litéral
```jsx
let lib = `Ceci est un template
avec un saut de ligne et la variable ${uneVariable}
ou le résultat de ${10 + 5}`

// Ceci est un template
// avec un saut de ligne et la variable Lambda
// ou le résultat de 15
```

[Documentation sur le Template Litéral](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Template_literals)

## Destructuring / Shorthand property names
```jsx
const personne = {nom: 'Doe', prenom: 'John', age: 25}
const {nom, prenom, age} = personne
```

Est équivalent à : 
```jsx
const personne = {nom: 'Doe', prenom: 'John', age: 25}
const nom = personne.nom
const prenom = personne.prenom
const age = personne.age
```

Shorthand property names ("l'inverse") : 
```jsx
const monsieur = {nom, prenom, age} // Crée une classe si on a déjà les constantes
```

Avec un `Array` : 
```jsx
const valeurs = [1, 2, 3]
const [un, deux, trois] = valeurs
```

## Fonctions fléchées
```jsx
// Toutes ces fonctions retournent un résultat
const uneFonction = () => 'Hello'
const sayHelloName = name => 'Hello ' + name
const somme = (a, b = 5) => a + b // Avec b valant 5 par défaut (si non renseigné)

const fonctionComplexe = (a, b, c) => {
  let res = a + b + c
  return res
}
```

## Gestion des null et undefined
Pour éviter les erreurs de variables `null` ou `undefined`, à utiliser en force !

### Nullish coalishing
```jsx
// retourne 'Anonyme' si name est null ou undefined
const nameSafe = name ?? 'Anonyme'
```

### Optionnel chaining
```jsx
// Équivalent à tester avec if (personne && personne.adresse && personne.adresse.ville)
const codePostal = personne?.adresse?.ville?.cp
```

## Opérateur ternaire
```jsx
function welcome(isAdmin) {
  // Équivalent à if else
  // test ? expression si vrai : expression si faux
  return isAdmin ? 'Hello Admin' : 'Hello Member'
}
```

## Rest / Spread
Rest parameters `...args` permet de recopier des `array` ou `objet` sans tout spéficier

```jsx
const arr = [5, 6, 8, 4, 9]
Math.min(...arr) // Rest parameters, retourne 4
Math.min(arr[0], arr[1], arr[2], arr[3], arr[4]) // Équivalent

const personne = {nom: 'mike', prenom: 'codeur', adresse: 'bali'}
const personne2 = {...personne, rue: 17} // Avec un objet
```

## Promise async await
[Documentation sur Promise](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/Promise)
```jsx
// On retourne si une condition est résolue ou pas
function simulation(test) {
  return new Promise((resolve, reject) => {
    setTimeout(() => test > 100 ? resolve('OK') : reject('KO Erreur'), 300)
  })
}

// On exécute la fonction et on réagit en fonction du résultat
simulation(120).then(
  e => console.log(e), // e : si c'est resolve
  err => console.error(err) // err : si c'est reject
)
```

[Programmation asynchrone avec async et await](https://developer.mozilla.org/fr/docs/Learn/JavaScript/Asynchronous/Async_await)
```jsx
async function simulationAwait(test) { // On défini la fonction comme Async
  try {
    let resultat = await simulation(test) // On attend la résolution avant de continuer
    return `OK ${resultat}`
  } catch (error) {
    return `KO ${error}`
  }
}
simulationAwait(120).then(e => console.log(e))

// On peut rendre une fonction classique Async
const hello = async () => {return "Bonjour"} // Retourne une Promise
hello().then(console.log);

// Fin du code s'affiche en premier
simulation(120).then(console.log)
console.log('Fin du code')

// await stop le code en attente de la promesse, Fin du code s'affiche après
console.log(await simulation(120))
console.log('Fin du code')
```

## Des fonctions
### Math
```jsx
const valeurMax = Math.max(2, 5, 9) // Valeur max = 9
const puissance = Math.pow(10, 3) // 10 puissance 3 = 1000
const arrondi = Math.round(9.999) // arrondi = 10
```

### Array
[Toutes les méthodes à appliquer sur un Array](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/Array)

```jsx
const unArray = [5, 12, 8, 130, 44];

unArray.find(element => element > 10) // 12, Cherche le premier élément qui correspond
unArray.filter(x => x < 40) // [5, 12, 8], Cherche les éléments

unArray.some(x => x == 44) // true, Au moins un élément doit correspondre
unArray.every(x => x < 40) // false, Tous les éléments doivent correspondre

unArray.map(x => x * 2) // [10, 24, 16, 260, 88], Applique la fonction sur chaque élément
unArray.map((objet, index) => `Id ${index} contient ${objet}`)

const somme = (previous, current) => previous + current
unArray.reduce(somme) // 199, Traite chaque valeur de la liste
unArray.reduce(somme, 50) // 249, Avec 2ème argument comme valeur de départ
```

### Divers
```jsx
setTimeout(function(){alert('Hello')}, 3000) // Exécute la fonction après 3000 ms
```