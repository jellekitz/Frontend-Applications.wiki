# SASS / SCSS

SASS / SCSS oftewel syntactically awesome style sheets. Dit is een snellere manier van CSS'en omdat je gebruik kunt maken van onder andere nesten, variables, Mixins etc. 

Sass bestaat uit twee syntaxis. De oorspronkelijke syntaxis, "de ingesprongen syntaxis" genoemd. Het gebruikt inspringing om codeblokken te scheiden en tekens voor nieuwe regels om regels te scheiden. De nieuwere syntaxis, "SCSS" (Sassy CSS), gebruikt blokopmaak zoals die van CSS. Het gebruikt accolades om codeblokken aan te duiden en puntkomma's om regels binnen een blok te scheiden. De ingesprongen syntaxis en SCSS-bestanden krijgen traditioneel respectievelijk de extensies .sass en .scss. Ik maak gebruik van de nieuwere syntaxis .scss

## Variables

Hieronder zie je een voorbeeld van hoe je variabelen kunt gebruiken in SCSS. Omdat je variabele kunt opslaan kan je ze overal hergebruiken in de rest van je style. Mocht je met meerdere .scss bestanden werken dan moet je het bestand waar je de variabele definieert wel importeren. 

```scss
$primary-color: #3bbfce;
$margin: 16px;

.content-navigation {
  border-color: $primary-color;
  color: darken($primary-color, 10%);
}

.border {
  padding: $margin / 2;
  margin: $margin / 2;
  border-color: $primary-color;
}
```

## Nesting

Hieronder zie je een voorbeeld hoe je kunt nesten in SCSS. Nesten is naar mijn mening super overzichtelijk omdat je met het juiste gebruik alles dicht bij elkaar houd.

```scss
table.hl {
  margin: 2em 0;

  td.ln {
    text-align: right;
  }
}

ul {
  list-style: none;

  li {
    weight: bold;
    size: 1.3em;
  }
```

## Mixins

Hieronder zie je een voorbeeld hoe je gebruik kunt maken van Mixins

```scss
@mixin table-base {
  th {
    text-align: center;
    font-weight: bold;
  }
  td, th {
    padding: 2px;
  }
}

#data {
  @include table-base;
}
```
}

Om SCSS te kunnen gebruiken moet je het ook weer kunnen compilen naar reguliere CSS. Dit doet een extensie van React automatisch voor je wanneer je node-sass gebruikt.

Om node-sass te installeren voer je het volgende commando uit op je terminal:
```
$ npm install node-sass
```  

## Bronnen

* [Sass: Syntactically Awesome Style Sheets. (z.d.). Sass-Lang.Com. Geraadpleegd op 2 december 2021](https://sass-lang.com/)