[Accueil](home) > Prérequis JavaScript ES6

# Prérequis JavaScript ES6

## Export
```jsx
export function somme(a, b) {...}
export let PI = 3.14
export default function multiplication(a, b) {...} // Export par défaut
```

## Import
```jsx
// Récupère l'export par défaut du module 'module-name' dans math
import math from 'helper/module-name'
// Parfois : const math = require('helper/module-name')

import {auteur, PI, somme} from 'helper/module-name' // Multi-import

```



