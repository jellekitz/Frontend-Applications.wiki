Vandaag ben ik bezig geweest met het aanmaken van alle benodigde componenten voor mijn eindopdracht van dit vak. Ook heb ik wat build tools geïnstalleerd zoals SASS. Dit zodat ik wat gemakkelijker en sneller styling kan toevoegen. Ik merkte namelijk in de vorige vakken dat ik dmv normale CSS minder zin had om te gaan stylen omdat het heel omslachtig voelt. Nu ik met SASS aan de gang kan word het dus misschien weer wat leuker. Over een uitgebreide uitleg omtrent [SASS](https://github.com/jellekitz/Frontend-Applications/wiki/SASS) verwijs ik je naar de volgende [pagina](https://github.com/jellekitz/Frontend-Applications/wiki/SASS).

## Provider

Na de les van Angelo ben ik me gaan verdiepen in het onderdeel provider/context. Ik kan dit het beste omschrijven als een indirecte container waarbij je binnen deze container je data kunt beïnvloeden en aanroepen. Dit heb ik zo globaal mogelijk gedaan, dus in mijn App.js. Dit zodat ik niet per component de data hoef aan te roepen, maar één keer in de App.js.

```javascript
import { createContext, useState, useEffect } from "react";
import * as d3 from "d3";
```

Eerst importeer ik de "createContext", "useState" & "useEffect" van React.

```javascript
export const CocktailProvider = ({ children }) => {
  const [data, setData] = useState(null);
  useEffect(() => {
    d3.json(
      "https://www.thecocktaildb.com/api/json/v1/1/search.php?s=pornstar"
    ).then((data) => {
      setData(data.drinks[0]);
    });
  }, []);

  return (
    <CocktailContext.Provider value={data}>{children}</CocktailContext.Provider>
  );
};
```

## Check-out
* **Vandaag** heb ik mijn React app zo goed als opgezet. Later zullen er vast nog wel wat dingen bij komen maar voor nu staat de basis. Ook heb ik context toegevoegd aan mijn project. Data uit de API is ingeladen.
* **Morgen** wil ik proberen het filter van mijn vorig project over te zetten.