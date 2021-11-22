Vandaag zijn we begonnen met een presentatie over React. Hierin werd verteld wat React is, inhoud en wat je er mee kan. Voor een uitgebreide uitleg over wat React nou precies is en wat het kan, verwijs ik je naar de volgende [pagina](https://github.com/jellekitz/Frontend-Applications/wiki/React).

**De opdracht van vandaag is simpel, "installeer React en maak een component aan, speel hier een beetje mee".**

Om React te kunnen installeren heb je Node nodig, gelukkig heb ik dit in blok tech al geïnstalleerd. Daarna kan je het volgende commando uitvoeren op je commandline:

```
$ npx create-react-app my-app
```

Als je daarna naar je project mapje navigeert en het volgende commando intypt dan run je de live server en kan je aan de slag!

```
$ npm start
```

<img src="https://user-images.githubusercontent.com/15923433/142902766-be8e7b21-efbd-4a5b-87df-a2ce9897602f.png" />

## Opzetten van een component

Nadat ik react aan de praat had gekregen ben ik begonnen met het oefenen met componenten. Voor het gemak ben ik begonnen met het aanmaken van een titel. Title.js was dus geen gekke benaming ;) Deze heb ik in een mapje componenten gezet zodat er een logische structuur ontstaat.

```javascript
const Title = () => {
  return (
    <div>
      <h1>Het werkt</h1>
    </div>
  );
};

export default Title;
```

In App.js defineer ik de title als tag:

```
import logo from "./images/logo.svg";
import "./App.css";
import Title from "./components/Title.js";

const App = () => {
  return (
    <div className="App">
      <header className="App-header">
        <Title />
        <img src={logo} className="App-logo" alt="logo" />
        <p>
          Edit <code>src/App.js</code> and save to reload.
        </p>
        <a
          className="App-link"
          href="https://reactjs.org"
          target="_blank"
          rel="noopener noreferrer"
        >
          Learn React
        </a>
      </header>
    </div>
  );
};

export default App;

```