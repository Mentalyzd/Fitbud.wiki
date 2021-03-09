## Wat is Closure?
Closure is een Javascript feature waarbij variabele van geneste functies beschikbaar is van elkaar. Hieronder is een simpele **closure** te zien. 

```
function Buiten() {

   var b = 10;
   function binnen() {
        
         var a = 20; 
         console.log(a+b);
    }
   return binnen;
}
```

### Globale context
``this`` kan je vergelijk met het echte leven. Zonder context van een zin, refereert het woord "dit" naar niks. In Javascript is dat hetzelfde. Javascript weet zonder context niet waar ``this`` naar verwijst. Hierdoor verwijst buiten alle functie om ``this`` automatisch naar het ``window`` object.

```js
var leeftijd = 23;

console.log(this.leeftijd); //output: 23

console.log(window.leeftijd); //output: 23
```

## Bronnen
Prashant Ram. (2018, 16 jan). A simple guide to help you understand closures in JavaScript. Medium.
https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4