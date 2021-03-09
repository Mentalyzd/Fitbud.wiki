## Wat is context?
Context is het principe waar ``this`` in Javascript naar verwijst.

### Globale context
``this`` kan je vergelijk met het echte leven. Zonder context van een zin, refereert het woord "dit" naar niks. In Javascript is dat hetzelfde. Javascript weet zonder context niet waar ``this`` naar verwijst. Hierdoor verwijst buiten alle functie om ``this`` automatisch naar het ``window`` object.

```js
var leeftijd = 23;

console.log(this.leeftijd); //output: 23

console.log(window.leeftijd); //output: 23
```
### Function context
Een ander voorbeeld van het woord "dit" in het echte leven is, "Er komt een orkaan aan, dit is erg zorgelijk". In dit geval weet je wel waar de context over gaat, namelijk over een orkaan. Opnieuw is het in Javascript vergelijkbaar. In het voorbeeld hieronder verwijst ``this`` naar het object ``jantje``. De context is dus duidelijk voor Javascript en het weet waar het naar moet verwijzen.

```js
var jantje = {

  leeftijd: 37,

  checkLeeftijd: function() {

    return this.leeftijd;

  }

};

console.log(jantje.checkLeeftijd()); //Output: 37
```

## Bronnen
**Michał Witkowski.** (2017, 6 okt). The many faces of `this` in javascript. Pragmatists.
https://blog.pragmatists.com/the-many-faces-of-this-in-javascript-5f8be40df52e