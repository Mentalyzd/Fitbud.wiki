## Wat is context?
Context is het principe waar ``this`` in Javascript naar verwijst.
### Globale context
``this`` kan je vergelijk met het echte leven. Zonder context van een zin, refereert het woord "dit" naar niks. In Javascript is dat hetzelfde. Javascript weet zonder context niet waar ``this`` naar verwijst. Hierdoor verwijst buiten alle functie om ``this`` automatisch naar het ``window`` object.

```
var leeftijd = 23;

console.log(this.leeftijd); //output: 23

console.log(window.leeftijd); //output: 23
```

## Bronnen
Ravindu Senaratne. (2020, 18 mei). Everything You Need to Know About JavaScript Scope. Medium.
https://medium.com/front-end-weekly/get-familiar-with-javascript-scope-c62f76348b82