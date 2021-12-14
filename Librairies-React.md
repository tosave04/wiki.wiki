[Accueil](home) > Librairies React intéressantes

# Librairies React intéressantes
## API REST
### Axios
Gestion de requêtes `POST` `GET` `PUT` `DELETE` vers des API `REST`, `GraphQL` etc...

[Tutorial](https://www.digitalocean.com/community/tutorials/react-axios-react-fr)
```jsx
$ npm install axios
import axios from 'axios'

React.useEffect(() => {
  const apiUrl = `URL_REQUETE_API`
  axios.get(apiUrl).then((resp) => setResultat(resp.data))
}, [setResultat])

```

## Graphiques
### React-highcharts
Todo : Librairie à étudier -
[Créer un Chart avec React](https://medium.com/how-to-react/create-a-stock-chart-in-react-js-677be5f2f356)
```jsx
$ npm i react-highcharts moment --save
import ReactHighcharts from 'react-highcharts/ReactHighstock.src'
```

## Date & Heure
### Moment
Manipulation des dates -
[Documentation](https://momentjs.com/docs/)
```jsx
$ npm install moment
import moment from 'moment'

var day = moment(1318781876406) // Timestamp (ms)
var day = moment.unix(1318781876) // Timestamp (s)
day.format("YYYY-MM-DD"); // 2012-03-02
```