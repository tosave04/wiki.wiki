# Manipulation du DOM (Document Object Model)

## Les éléments
```js
var newTitre2 = document.createElement('h2') // On crée un élément <h2> (ou balise au choix)
newTitre2.innerHTML = 'Titre H2' // On y insère / modifie du HTML
var newDiv = document.getElementById('idDiv') // On récupère l'élément d'id 'idDiv'
newDiv.appendChild(newTitre2) // On ajoute newTitre2 dans newDiv

document.getElementById('title').innerHTML = 'Welcome' // On modifie le HTML de l'élément d'id 'title'
```