[Accueil](home) > Les bases du JavaScript

# Les bases du JavaScript

## Variables
```jsx
var variable = 123 + 10 // Opérateur sur des nombres (sans '')
var variable = 'chaine1' + "chaine2".concat('chaine3') // Concaténation de 2 chaînes
var variable = `Texte ${variable1} ${a + b}` // Littéraux de gabarits avec `` et ${expression}

var variable = 'Variable à portée globale'
let variable = 'variable à portée limitée au bloc' // ex: bloc de fonction, if ...
const constante = 'Je ne bouge pas' // On déclare une donnée constante

var variable = ['chaine', 123, ['A', "B"]] // Array [0,1,2[0,1]] <- index
variable[0] + variable[2][1] // Donne 'chaineB'

var variable = {A: 123, B: 'chaine'} // Objet {'index': variable}
variable.C = [1, 2, 'Z'] // On ajoute ou modifie une propriété
variable['A'] + variable.B + variable.C[2] // Donne '123chaineZ', accès 

function uneFonction(param) {...}
variable.fonction = uneFonction // On peut ajouter une fonction à un objet
variable.fonction(param) // On utilise la fonction qui est dans variable

typeof variable // Le type d'une variable
```

On utilise au maximum `const` et `let`, on évite `var` sauf si besoin d'une variable à portée globale

Section sur les [Template Litérals](JavaScript-ES6#template-litérals)

## Opérations
```jsx
var resultat = 1 + 1 - 1 * 1 / 1 // Opérateurs basiques
resultat ++; resultat -- // Increment Decrement
var resultat = 10 ** 2 // Exponentiation 10^2
var resultat = 10 % 4 // Modulo (reste d'une division)
```

## Console
```jsx
console.log(variable1, variable2, [...]) // Log basique en console
console.warm(variable) // Log un avertissement en console
console.error(variable) // Log une erreur en console
```

## Fonctions
```jsx
function sayHello(nom, prenom = 'Noname') { // Avec valeur par défaut 'Noname' si non renseignée
  var hi = `Hello ${prenom} ${nom}` // Exemple avec gabarit
  return hi
}
var resultat = sayHello('Savournin', 'Thomas')
```

## Boucles
### For
```jsx
for (var i = 0; i < 10; i++) { // Boucle basique de 0 à 9
  console.log('action n°', i)
}

for (var key in personne) { // Boucle un objet
  console.log(personne[key])
}
```

## Conditions
### If Else
```jsx
// Opérateurs == === != > < >= <= && || !
if(isTrue) {
  return true // Actions si vrai
} else {
  return false // Actions si faux
}

const isOK = variable1 == variable2 ? true : false // Condition ? Vrai : Faux
```

`Condition ? Vrai : Faux` est un raccourci très utilisé pour `if` `else`

## Des fonctions
### Array
```jsx
variableArray.push(variable) // Ajoute une variable à l'array
var quantite = variableArray.length // Compte les éléments d'un array
variableArray.includes('A') // Retourne true si 'A' est inclus dans variableArray
```
