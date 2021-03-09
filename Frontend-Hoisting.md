## Wat is Hoisting?
Hoisting is een feature in Javascript waarbij tijdens het compilen ruimte word vrijgemaakt in het geheugen van je computer voor alle variabele en functie. Hierdoor kan je variabele van te voren een waarde meegeven zonder dat het in de code gedeclareerd is. Hieronder is te zien hoe dat ongeveer gaat.
```js
// Code vóór de compiler

a = 25;

var a;

console.log(a); // Output: 25

```
Tijdens het compilen worden alle variabelen en functies geladen in het ram geheugen.

```js

// Code tijdens de compiler

// Stap 1
// Compiler laad de variabele in

var a;




// Stap 2
// Run normale code zoals het geschreven is

a = 25

//var a; oude plek

console.log(a); //Output: 25
```
Als je ``var a`` zou console loggen voor dat je een waarde er aan toewijst gebeurd er het volgende:

```js

// Code tijdens de compiler

// Stap 1
// Compiler laad de variabele in

var a;




// Stap 2
// Run normale code zoals het geschreven is

console.log(a); //Output: Undifined

a = 25

```

Zoals je ziet geeft Javascript de waarde ``Undifined`` terug, dit betekent dat de variabele wel bestaat maar niks is toegewezen. Als je dit met ``const`` of ``let`` zou doen werkt dit niet, deze ondersteunen geen **hoisting** en geven een error terug.

### Hoe werkt hoisting bij functies?
Hoisting bij functies werkt hetzelfde al variabelen. Je kan een functie aanroepen voor dat de functie aangemaakt is. In het voorbeeld hieronder is dat te zien:
```js
// Code vóór de compiler

zegHallo();

function zegHallo() {
   console.log('Hallo!!!'); // Output: Hallo!!!
}

```



```js

// Code tijdens de compiler

// Stap 1
// Compiler slaat de complete functie op in geheugen

function zegHallo() {
   console.log('Hallo!!!'); // Output: Hallo!!!
}




// Stap 2
// Run normale code zoals het geschreven is

zegHallo();

// Oude "locatie" van de functie
// function zegHallo() {
   // console.log('Hallo!!!'); // Output: Hallo!!!
// } 

``` 

### Dit zou toch ook moeten werken?
```js

zegHallo();

var zegHallo = function() {
   console.log('Hallo!!!'); // Output: Hallo!!!
}
```

## Bronnen
**5-Minute Web Dev.** Hoisting in JavaScript Explained in (About) 5 Minutes. (2018, 29 jan). [Video]. YouTube.
https://www.youtube.com/watch?v=AplVrrwY1TI&ab_channel=5-MinuteWebDev
<br>
**Colt Steele.** WTF Is JavaScript Variable Hoisting. (2018, 6 dec). [Video]. YouTube.
https://www.youtube.com/watch?v=j-9_15QBW2s&ab_channel=ColtSteele