## Wat is Hoisting?
Hoisting is een feature in Javascript waarbij tijdens het compilen ruimte word vrijgemaakt in het geheugen van je computer voor alle variabele en functie. Hierdoor kan je variabele van te voren een waarde meegeven zonder dat het in de code gedeclareerd is. Hieronder is te zien hoe dat ongeveer gaat.

### Hoisting bij variabelen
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
   console.log('Hallo!!!');
}




// Stap 2
// Run normale code zoals het geschreven is

zegHallo(); // Output: Hallo!!!

// Oude "locatie" van de functie
// function zegHallo() {
   // console.log('Hallo!!!');
// } 

``` 

### Dit zou toch ook moeten werken?
Waarom werkt deze code niet? Dit komt omdat bij een variabele alleen de declaratie word **gehoist**. Bij toewijzingen gebeurt dat dus niet. De functie is dus een toewijzing van de variabele ``var zegHallo`` en word daarom niet opgeslagen in het geheugen van de computer.
```js

zegHallo(); // Output: Hallo!!!

var zegHallo = function() {
   console.log('Hallo!!!');
}
```

Hieronder zie je wat de compiler van de code maakt:
```js
//Stap 1 Maak ruimte vrij voor de variabele zegHallo
var zegHallo;

//Stap 2 Voer functie uit die niet bestaat.
zegHallo(); // Error: zegHallo is geen functie

//Stap 3 wijs de functie toe aan de variabele
zegHallo = function() {
   console.log('Hallo!!!');
}

```

## Bronnen
**5-Minute Web Dev.** Hoisting in JavaScript Explained in (About) 5 Minutes. (2018, 29 jan). [Video]. YouTube.
https://www.youtube.com/watch?v=AplVrrwY1TI&ab_channel=5-MinuteWebDev
<br>
**Colt Steele.** WTF Is JavaScript Variable Hoisting. (2018, 6 dec). [Video]. YouTube.
https://www.youtube.com/watch?v=j-9_15QBW2s&ab_channel=ColtSteele