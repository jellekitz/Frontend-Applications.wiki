Vandaag heb ik mijn D3 visualisatie volledig werkend gekregen. Door middel van het voorbeeld van Angelo heb ik mijn D3 visualisatie weten om te bouwen met de custom hook die Angelo vorige week had laten zien.

In de variabele ref stop ik de useD3 functie die in deze hook staat beschreven.

```jsx
const ref = useD3((container) => {
    const update = (newData) => {
      ... code
    };

    const remove = (newData) => {
      ... code
    };

    d3.selectAll(".filter__ingredient-input").on("change", function () {
      const checked = d3.select(this).property("checked");
      const name = d3.select(this).property("name");
      const filteredData = data.filter((d) => d?.type === name);

      if (checked === true) {
        update(filteredData);
      } else {
        remove(filteredData);
      }
    });
  });
```

## Check-out
* **Vandaag** heb ik de visualisatie werkend gekregen.
* **Morgen** wil ik nog even een kijkje nemen naar de router optie