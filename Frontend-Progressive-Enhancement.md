## Wat is Progresive Enhancement?
Progresive Enhancement betekent niet dat een website zonder Javascript moet kunnen werken. Het is veel meer een ontwikkel benadering dan een technische keuze. je bepaalt zelf hoe jou applicatie werkt en functioneert onder andere omstandigheden.

<img src="https://cdn.shopify.com/s/files/1/0533/2089/files/partners_blog_progressive_enhancement_html.png?format=webp&v=1487158547" width=400><br>
### Hmtl is de basis
Bij progressive enhancement word Html gezien als de fundering waar alles op rust. Zonder een goede fundering van een huis stort je huis in (of een taart). Met een applicatie is dat hetzelfde. Probeer zoveel mogelijk functionaliteiten met alleen html of vanaf de server-side af te handelen. Als dit werkt weet je zeker dat je applicatie overal hetzelfde is, aangezien Html op elk apparaat kan runnen. Dit komt doordat de app dan niet afhankelijk is van de client. Hierdoor verminder je de kans op fouten vanaf de client-side.

<img src="https://cdn.shopify.com/s/files/1/0533/2089/files/partners_blog_progressive_enhancement_css.png?format=webp&v=1487158596" width=400><br>
### Css zijn de slingers
Css word gezien als toevoeging, als het lekker laagje glazuur op een taart. Css is van zichzelf progressively enhanced. Wanneer een browser een regel Css niet herkent, word deze automatisch overgeslagen. Hierdoor werkt de rest van de Css nog wel en kan de applicatie getoond worden zoals die bedoelt was minus dat ene regeltje. Css is erg belangrijk in het verbeteren van een gebruikerservaring voor de browser die het ondersteunen zonder dat de echte functionaliteiten verloren gaan.

<img src="https://cdn.shopify.com/s/files/1/0533/2089/files/partners_blog_progressive_enhancement_javascript.png?format=webp&v=1487158840" width=400><br>
### Javascript is je laatste redmiddel 
Javascript is de topping op je taart. Javascript word gebruikt om de functionaliteit van een applicatie te verbreedden. Het is ook het meeste ingewikkeld in het oogpunt van progressive enhancement. Sommige functie verschillen van browser tot browser. Wanneer een browser geen support biedt, wil je wel dat het nog steeds werkt. Als je echt geen andere manier hebt om een functionaliteit af te handelen dan zal je wel met Javascript moeten werken. Het is dan handig om wel te ontwerpen voor wat er gebeurd als Javascript niet aanwezig is. Hierdoor zet je een minimale baseline voor wat er met je applicatie gedaan kan worden.

### Technieken voor het toepassen van Progressive Enhancement
1. Vermijd het gebruik van inline-styling.
2. Zorg dat al je Javascript code op een plek zit, gebruik daarom geen inline-javasript als
```html
<input type="text" name="date" onchange="validateDate()" />
```
3. Gebruik zo min mogelijk web fonts, de laadtijden van apps kan hier drastisch op achteruit gaan.
4. Zorg dat je applicatie responsive is, gebruik bijvoorbeeld de mobile-first benadering.
5. Lazy loading is een techniek waarbij je alleen foto's laad wanneer ze in beeld zijn, dit verbeterd laadtijden.
6. Gebruik feature detection. Hier ga je opzoek naar of een browser een feature ondersteund, is dit niet het geval dan is het niet nodig om een script te laden.

## Bronnen
**Tiffany Tse.** What is Progressive Enhancement and Why Should You Care?. (2017, 15 feb). Shopify.
https://www.shopify.com/partners/blog/what-is-progressive-enhancement-and-why-should-you-care
<br>
**Adewale Abati.** A quick introduction to progressive enhancement. (2019, 11 oct). LogRocket.
https://blog.logrocket.com/a-quick-introduction-to-progressive-enhancement/
