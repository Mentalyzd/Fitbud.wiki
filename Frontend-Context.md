## Wat is context?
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

## Bronnen
Ravindu Senaratne. (2020, 18 mei). Everything You Need to Know About JavaScript Scope. Medium.
https://medium.com/front-end-weekly/get-familiar-with-javascript-scope-c62f76348b82