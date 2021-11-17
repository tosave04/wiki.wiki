[Accueil](home) > Manipulation du DOM

# Manipulation du DOM (Document Object Model)

## Éléments
```jsx
var newTitre2 = document.createElement('h2') // On crée un élément <h2> (ou balise au choix)
newTitre2.innerHTML = 'Titre H2' // On y insère / modifie du HTML

var newDiv = document.getElementById('idDiv') // On récupère l'élément d'id 'idDiv'
newDiv.appendChild(newTitre2) // On ajoute newTitre2 dans newDiv

document.getElementById('title').innerHTML = 'Welcome' // On modifie le HTML de l'élément d'id 'title'

.textContent = '...' // Ajoute du contenu à un élément
```

## Attributs
```jsx
var styleRed = document.createAttribute('style', 'color:red;') // .createAttribute('type', 'valeur')
newTitre2.setAttributeNode(styleRed) // On applique l'attribut 'styleRed' à l'élément 'newTitre2'

.className = '...' // Ajoute une class à un élément
```

## Évènements
```jsx
<div onclick="handleClick()">Click Me</div> // Quand on clic on appel la fonction handleClick()
onmouseover // Quand la souris entre
onmouseleave // Quand la souris sort

// Écouteur d'évènements .addEventListener('type', fonction)
document.addEventListener('keydown', handlePress) // Évènement 'keydown' pour déclencher handlePress()
function handlePress(event) { // Fonction handlePress avec Callback event
  var name = event.key // On récupère le nom de la touche
  var code = event.code // On récupère le code de la touche
}

document.removeEventListener('keydown', handlePress) // On retire l'écouteur d'évènement
```

[Listing des évènements](https://developer.mozilla.org/fr/docs/Web/Events#listing_des_%C3%A9v%C3%A9nements)


## Des fonctions
### Date Time
```jsx
new Date().toLocalDateString() // Récupère la date jj/mm/aaaa
new Date().toLocalTimeString() // Récupère l'heure hh:mm:ss
```
