# Javascript - Bases

## Variables
```js
var variable = 123 + 10 // Opérateur sur des nombres (sans '')
var variable = 'chaine1' + "chaine2".concat('chaine3') // Concaténation de 2 chaînes
var variable = `Texte ${variable1} ${a + b}` // Littéraux de gabarits avec `` et ${expression}
var variable = ['chaine', 123, ['A', "B"]] // Array
var variable = {'A': 123, 'B': 'chaine'} // Objet
typeof variable // Le type d'une variable
```

## Opérations
```js
var resultat = 1 + 1 - 1 * 1 / 1 // Opérateurs basiques
resultat ++; resultat -- // Increment Decrement
var resultat = 10 ** 2 // Exponentiation 10^2
var resultat = 10 % 4 // Modulo (reste d'une division)
```

## Console
```js
console.log(variable1, variable2, [...]) // Log basique en console
console.warm(variable) // Log un avertissement en console
console.error(variable) // Log une erreur en console
```

## Fonctions
```js
function sayHello(nom, prenom) {
  var hi = `Hello ${prenom} ${nom}` // Exemple avec gabarit
  return hi
}
var resultat = sayHello('Savournin', 'Thomas')
```


