React is een JavaScript libary voor het bouwen van user interfaces. Het is ontworpen door Facebook in 2011 en is momenteel nog steeds één van de meest gebruikte JavaScript libary's. Naast veel soort gelijke is React geen framework zoals angular, maar echt een libary. 

## Components

React bestaat uit verschillende componenten die samen een user interface maken. Het bestaat uit één root component die verschillende child componenten bevat. Je zou het kunnen zien als een boom, één boomstam met verschillende takken.

Een component bestaat uit een functie die iets returned, hier kan ook logica aan verbonden zijn.

```javascript
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}
```

Of zoals ik het graag zie:

```
const Welcome = (props) => {
  return <h1>Hello, {props.name}</h1>;
}
```