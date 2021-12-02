Vandaag ben ik verder gegaan aan het bouwen van het filter systeem. Aangezien ik nu geen error meer heb (thank god) kan ik verder met het bouwen en word het vak dan ook weer wat leuker!

Ik had natuurlijk al het aantal cl van de cocktail weten te fixen. Nu was het vooral de ingrediënten uit de opgeschoonde data te krijgen. Dit heb ik gedaan door een provider aan te maken voor mijn opgeschoonde data. Naast dat ik ook al een provider had voor de data rechtstreeks.

Nu maak ik dus gebruik van:
* ApiContext.proivider (API data)
* CocktailContext.provider (Opgeschoonde data)

```jsx
<CocktailProvider> // Provider voor de schoongemaakte data
  <div className="wrapper">
    <section className="cocktail">
      <Routes>
        <Route path="/" element={<Welcome />} />
        <Route path="/cocktails" element={<Svg />} />
      </Routes>
    </section>
    <section className="filter">
      <nav className="filter__nav">
        <Link className="filter__nav-a" to="/">
          Welkom
        </Link>
        <Link className="filter__nav-a" to="/cocktails">
          Cocktails
        </Link>
      </nav>
      <Routes>
        <Route
          path="/cocktails"
          element={
           <ApiProvider> // Provider voor API data
             <Filter />
           </ApiProvider>
           }
         />
      </Routes>
    </section>
  </div>
</CocktailProvider>
```

## Filter ingredients

Om alle ingrediënten te showen moet ik door de schoongemaakte data mappen om alle type ingrediënten te kunnen aanroepen. Ik heb allereerst de context gedefinieerd zodat ik deze kan aanroepen binnen mijn component. Daarna maak ik een functie aan voor het mappen van mijn lijst van ingrediënten.

### Unique key

React wil voor een lijst van elementen een unieke key mee krijgen, dit kan een ID zijn of een naam (liever niet want namen hoeven niet uniek te zijn).

### Opmaak

Voor elk list item maak ik een aparte opmaak. Het list item bestaat uit een "color", "type" & "checkbox".

Vervolgens return ik de ul met alle li's erin.

```jsx
const FilterIngredients = () => {
  const data = useContext(CocktailContext);

  const ListTag = () =>
    data.map((obj) => (
      <li key={obj.type} className="filter__ingredient">
        <span
          className="filter__ingredient-color"
          style={{ backgroundColor: obj.color }}
        ></span>
        <p className="filter__ingredient-title">{obj.type}</p>
        <input
          className="filter__ingredient-input"
          name={obj.type}
          type="checkbox"
        ></input>
      </li>
    ));

  return (
    <ul className="filter__ingredients">
      <ListTag />
    </ul>
  );
};
```

<img src="https://user-images.githubusercontent.com/15923433/144406180-11cf77d0-e204-4874-ad25-067542c9b190.png" width="300" />

## BEM

Zoals je misschien is opgevallen werk ik met een bepaalde manier van classnaming. Dit heet BEM, oftewel: Block Element Modifier.

De naam zegt het al een beetje, de opmaak ziet er namelijk als volgt uit:

```scss
Block__element--modifier

of

section__div--rood

of

filter__checkbox--active
```

## Check-out
* **Vandaag** heb ik het filter afgekregen.
* **Morgen** ga ik verder met het inladen van de visualisatie.