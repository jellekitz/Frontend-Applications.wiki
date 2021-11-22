React is een JavaScript libary voor het bouwen van user interfaces. Het is ontworpen door Facebook in 2011 en is momenteel nog steeds één van de meest gebruikte JavaScript libary's. Naast veel soort gelijke is React geen framework zoals angular, maar echt een libary. 

## Components

React bestaat uit verschillende componenten die samen een user interface maken. Het bestaat uit één root component die verschillende child componenten bevat. Je zou het kunnen zien als een boom, één boomstam met verschillende takken.

Een component bestaat uit een functie die iets returned, hier kan ook logica aan verbonden zijn.

```javascript
function Welcome() {
  return <h1>Hello!</h1>;
}
```

Of zoals ik het graag zie:

```javascript
const Welcome = () => {
  return <h1>Hello!</h1>;
}
```

Om bovenstaande code te renderen zou je in je App.js de functie of variabele als tag moeten defineren:

```html
<Welcome />
```

## Live reload

Als je React installeert (zie week 1, dag 1 voor installatie) dan word er een server voor je opgezet waarbij je live je changes kunt zien. React gebruikt naast de reguliere DOM ook een virtuele DOM. Als iets veranderd word, word het eerst veranderd op de virtuele DOM voordat het op de reguliere DOM word veranderd. 

## Props

Het is mogelijk om je code dynamisch te maken door middel van "props" oftewel properties. Er zijn verschillende mogelijkheden om properties te definiëren, hieronder zie je er één van:

```javascript
const Welcome = (props) => {
  return <h1>Hello, {props.name}</h1>;
}

const element = <Welcome name="Jelle" />;
ReactDOM.render(
  element,
  document.getElementById('root')
);
```