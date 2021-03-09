## Wat is Closure?
Closure is een Javascript feature waarbij geneste functies de variabele van de parent functie onthoud. Wanneer er vanuit de geneste functie een parent variabele word opgevraagd, heeft hij hier toegang tot ook al bestaat de variabele niet meer in de parent functie. De geneste functie slaat dus de variabele van de parent op ookal is de functie niet meer actief. Hieronder is een simpele **closure** te zien. 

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
**WebDevSimplified.** Learn Closures In 7 Minutes. (2019, 3 dec). [Video]. YouTube.
https://www.youtube.com/watch?v=3a0I8ICR1Vg&ab_channel=WebDevSimplified
<br>
**Prashant Ram.** (2018, 16 jan). A simple guide to help you understand closures in JavaScript. Medium.
https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4