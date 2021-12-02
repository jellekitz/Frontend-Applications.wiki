Vandaag ben ik wezen debuggen met Angelo, en uiteraard is het gelukt de error op te lossen. Mijn setData in mijn useState stond op de verkeerde plek... Ik defineerde hem zeg maar voor dat ik de data opschoonde en niet er na.

Fout:
```javascript
export const CocktailProvider = ({ children }) => {
  const [data, setData] = useState([]);

  useEffect(() => {
    d3.json("https://www.thecocktaildb.com/api/json/v1/1/search.php?s=pornstar")
      .then((data) => {

      setData(newData);
      
      // opschoon data

      ...

      })
      .catch((err) => console.log(err));
  }, []);

  return (
    <CocktailContext.Provider value={data}>{children}</CocktailContext.Provider>
  );
};
```

Goed:
```javascript
```javascript
export const CocktailProvider = ({ children }) => {
  const [data, setData] = useState([]);

  useEffect(() => {
    d3.json("https://www.thecocktaildb.com/api/json/v1/1/search.php?s=pornstar")
      .then((data) => {
      
      // opschoon data

      ...

      setData(newData);

      })
      .catch((err) => console.log(err));
  }, []);

  return (
    <CocktailContext.Provider value={data}>{children}</CocktailContext.Provider>
  );
};
```

Het is zo iets kleins maar na een tijdje zie je het gewoon niet meer. Daarom is het altijd handig om een extra paar ogen te hebben die even een blik op je code werpen. Verder had ik ook nog wel een paar andere dingen gedaan die niet klopte. Zo wilde ik de opschoon data naar een lege array pushen buiten de context... Dat werkt natuurlijk niet.

## Check-out
* **Vandaag** heb ik samen met Angelo lopen debuggen, we kwamen er al vrij snel uit wat het probleem was gelukkig.
* **Volgende week maandag** wil ik mijn filter functie overzetten en de datavisualisatie inladen.