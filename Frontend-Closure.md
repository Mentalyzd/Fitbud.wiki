## Wat is Closure?
Context is het principe waar ``this`` in Javascript naar verwijst.

### Globale context
``this`` kan je vergelijk met het echte leven. Zonder context van een zin, refereert het woord "dit" naar niks. In Javascript is dat hetzelfde. Javascript weet zonder context niet waar ``this`` naar verwijst. Hierdoor verwijst buiten alle functie om ``this`` automatisch naar het ``window`` object.

```js
var leeftijd = 23;

console.log(this.leeftijd); //output: 23

console.log(window.leeftijd); //output: 23
```

## Bronnen
Michał Witkowski. (2017, 6 okt). The many faces of `this` in javascript. Pragmatists.
https://blog.pragmatists.com/the-many-faces-of-this-in-javascript-5f8be40df52e