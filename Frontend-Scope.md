## Wat is scope?
Scope is een term binnen programmeren waarbij de bereikbaarheid van variabelen, functies en objecten word aangeduid.

## Local Scope
Er zijn twee verschillende local scopes:
**Block Scope** & **Function Scope**

### Block Scope
Een block is het gebied in een if statements en loops en eigen overal waar je de ``{}`` hebt. Binnen een block kan je **const** & **let** aanmaken en ook aanroepen. Wanneer je buiten het block dezelfde **const** & **let** wilt aanroepen kan Javascript daar niet bij een geeft hij een error.
```js
if (false) {

   const bericht = 'Hallo Wereld';
   console.log(bericht); // geeft 'Hallo Wereld'

}

console.log(bericht); // Error: kan variabele niet vinden
```
``var`` is niet beperkt door een block. Deze kan je dan ook na een block aanroepen.

### Functie Scope
Een functie scope is vergelijkbaar met een block, alleen word bij deze scope de ``var`` wel beperkt tot de functie. Je kan dus stellen dat als je een ``var``, ``const`` & ``let`` in een functie maakt je deze nooit daar buiten kan aanroepen.

## Global Scope
De global scope is de godfather van de scopes. Wanneer je een variabele aanmaakt in deze scope, kan je deze aanroepen in elk andere lokale scope.
```js
var bericht = 'Hallo Wereld';

function leesBericht() {

   console.log(bericht);

}

leesBericht(); // 'Hallo Wereld'
```

Deze variabelen worden ook wel **Globale variabelen** genoemd

## Aparte Scope
### Lexical Scope
Wanneer er een functie in een andere functie zit, kan de binnenste functie de variabelen uit de buitenste functie bereiken. Dit noem je de Lexical Scope.
```js
function buitenFunc() {

   var bericht = 'Hallo Wereld';
   
   function binnenFunc() {
      console.log(bericht);
   }
   
   binnenFunc();
}

buitenFunc(); // 'Hallo Wereld'
```
<br>
<br>
## Bronnen
Ravindu Senaratne. (2020, 18 mei). Everything You Need to Know About JavaScript Scope. Medium.
https://medium.com/front-end-weekly/get-familiar-with-javascript-scope-c62f76348b82