Vandaag ben ik aan de slag gegaan met React Router. Deze extensie laat je een navigatie bouwen waarbij je geen request hoeft te maken met een server. React blokkeert namelijk dit request en handelt dit af aan de client-side.

```jsx
import { BrowserRouter } from "react-router-dom";

ReactDOM.render(
  <React.StrictMode>
    <BrowserRouter basename="...">
      <App />
    </BrowserRouter>
  </React.StrictMode>,
  document.getElementById("root")
);
```

```jsx
import { Routes, Route, Link } from "react-router-dom";

const App = () => {
  return (
    <Routes>
      <Route path="/" element={<Welcome />} />
      <Route path="/cocktails" element={<Svg />} />
    </Routes>
    <Link to="/">
      Welkom
    </Link>
    <Link to="/cocktails">
      Cocktails
    </Link>
  );
};
```

## Check-out
* **Vandaag** heb ik de router verwerkt in mijn project
* **Morgen** ga ik de laatste puntjes op de i zetten.