
# Jobstory
Wanneer ik een profiel heb aangemaakt met mijn hobby's en interesses wil ik mensen met dezelfde interesses kunnen opzoeken, vinden en matchen zodat ik iemand kan ontmoeten met overeenkomende interesses en we beter bij elkaar passen.

# HTML CSS JavaScript Breakdown
Ik heb profielen nodig op de site met informatie er in over de desbetreffende persoon.
Het algorithme doet een voorstel en op basis van de foto en de interesses en die kun je als gebruiker bevestigen of afwijzen.

# HTML
```html
<section class ="profiel container">
   <figure>
      <img url ="profile.png>
      <figcaption>Jan van dijk</figcaption>
   </figure>
   <p>
      <ul>
         <li>interesse 1</li>
         <li>interesse 2</li>
         <li>interesse 3</li>
         <li>interesse 4</li>
         <li>interesse 5</li>
      </ul>
   </p> //informatie dat in de database wordt opgeslagen
</section>
```
# Javascript
Profiel informatie word in een object of array opgeslagen die vervolgens in de database komt. Die array's worden gefilterd met een js functie die de matches ophaalt en toont aan de gebruiker die vervolgens kan goedkeuren. 

# Stappen
1. Dating site/profielen maken in html
1. Dating site/profielen maken in css
1. Knoppen in js klikbaar maken
1. Informatie in array's stoppen
1. Array's in de database opslaan
1. On click een request die de interesses opvraagt van de andere profielen sturen naar de database sturen
1. Het request vergelijken met jou profiel interesses
1. De overeenkomende profielen laten zien aan jou

# Wordload

* HTML en indeling (8h)
* CSS responsive & styling (10h)
* Client side JS (20h)
* Server/ Node JS (20h)
* Database opzetten (10h)

# Wireframe & Wireflow

<img src="https://i.imgur.com/wFqitY6.jpg" width="300"/>
<img src="https://i.imgur.com/q5NxSOh.jpg" width="300"/>
<br>
Dit zijn mijn eerste ideeën van hoe mijn interface en app er uit moet komen te zien. Ik heb de mobile navigatie en de desktop navigatie geschetst met daar onder hoe ik het zoek formulier zou willen maken. Dan als laatste nog een schetsje van hoe ik de profielen "tiles" wil maken.

* Een pagina waarin je progressive disclosure binnen je feature uitlegt
* Een pagina waarin je progressive enhancement binnen je feature uitlegt

# Progressive disclosure 
Het voorkomen van een overvloed aan content en opties aan gebruikers. Het wordt vooral gebruikt bij formulieren op een website. Wanneer een gebruiker een tekst veld invult of een checkbox aanklikt bijvoorbeeld kan het zijn dat er dan meer opties te voorschijn komen (nog meer checkboxes of tekst velden). Door dat te doen heeft de gebruiker niet het idee dat hij overspoeld wordt met opties en snapt hij ook waar het over gaat. Want als een gebruiker zo maar een hele waslijst aan opties voorgeschoteld krijgt ziet hij door de bomen het bos niet meer en zit er geen logica achter. Door middel van progressive disclosure wordt de gebruiker in kleine stapjes door een proces geleid door steeds kleine beetjes content/informatie voor geschoteld te blijven. Hier onder een paar voorbeelden.
<img src="https://i.imgur.com/h9noEOp.png" width="700"/>
<img src="https://i.imgur.com/9sCQg9V.png" width="700"/>

# Progressive enhancement 
Het bevorderen van de gebruikservaring met behulp van css en js. De app moet namelijk ook nog kunnen werken op een kindle e-reader bij wijze van spreken waar geen opties voor css en js zijn. Alle functies moeten toegankelijk zijn met alleen HTML.

# Toepassing
Ik gebruik progressive disclosure in mijn zoek functie en in mijn filter functie op de resultaten pagina.
Ik gebruik progressive enchancement op punten waar transities of partial states nodig zijn.

# Code principes
## HTML
1. **Goede indentatie**
1. **Juist geneste tags**
1. **Zinnige namen voor classes/id's met camelCase** nummerTwee of verzendKnop.

<br> van smashingmagazine.com
## CSS
1. **Gebruik shorthand** bijvoorbeeld `margin: 1rem 2rem;` i.p.v. `margin-right: 0.5rem;` `margin-bottom: 1rem;`
1. **DRY** dont repeat yourself
1. **Niet te veel "Overriding chains" gebruiken** dus niet opnieuw properties toekennen hoe gedetaileerder je styling wordt.

<br> van smashingmagazine.com & dev.to
## JS
1. **Zinnige namen gebruiken voor variabelen en functies**
1. **Laat functies één ding doen** zodat je ze kan hergebruiken
1. **Gebruik const voor variabelen die niet veranderen** es6 notatie

#Filter 
#Map 
#Reduce

# Scope
Scope betekend de toegang die een functie tot bepaalde delen van de code. Er zijn twee soorten scope, Global Scope en Function scope. Dit wil zeggen dat een function of variabele bij Global scope toegang heeft tot alle andere functions of variabelen die niet tussen 'curly brackets' staan. Function scope wil zeggen dat de variabelen of functions binnen een funtion (dus binnen de 'curly brackets') alleen toegang hebben tot wat er in de overkoepelende function staat. 

# Prototypes
Een prototype in JavaScript is een manier om dingen te veranderen of te gebruiken voor meerdere objecten te gelijk. Normaal wanneer je een constructor object gebruikt en meerdere objecten declareerd zullen er altijd functies en waardes uit de functie dubbel gebruikt worden. Dat kan wel maar kan veel korter en efficiënter wanneer je een prototype gebruikt. Door een prototype te maken kun je daar in een functie of variabelen aanmaken die gebruikt kan worden door alle objecten met de zelfde constructor. Zo hoeft Javascript niet steeds de overeenkomende functies of variabelen dubbel te creëren maar kunnen ze worden gehaald uit het prototype.

Voorbeeld van mdn
```js
var Person = function() {
  this.canTalk = true;
};

Person.prototype.greet = function() {
  if (this.canTalk) {
    console.log('Hi, I am ' + this.name);
  }
};

var Employee = function(name, title) {
  Person.call(this);
  this.name = name;
  this.title = title;
};

Employee.prototype = Object.create(Person.prototype);
Employee.prototype.constructor = Employee;

Employee.prototype.greet = function() {
  if (this.canTalk) {
    console.log('Hi, I am ' + this.name + ', the ' + this.title);
  }
};
```
<br>
Bron: https://developer.mozilla.org/nl/docs/Web/JavaScript/Reference/Global_Objects/Object/prototype
<br>
Bron: https://www.youtube.com/watch?v=hS_WqkyUah8&t=618s

# Hoisting
Functies en variabelen kunnen gehoist (omhoog gehezen) worden door de manier waarop Javascript code interpreteert. Als hoisting plaatst vind word een declaratie naar het begin van de scope verplaatst. Dit gebeurt meestal als een variabelen of een functie eerder wordt aangeroepen voordat de declaratie plaats heeft gevonden. Of anders geformuleerd, een functie of variabelen kan gedeclareerd worden nadat deze al is gebruikt/aangeroepen.
```js
function groet() {
console.log('Hallo ' + mijnNaam);
};
var mijnNaam;
groet();
mijnNaam = 'Piet';
```
In het bovenstaande voorbeeld wordt `mijnNaam` gehoist naar de functie `groet` en vervolgens in de `console.log` terwijl hij pas een waarde krijgt nadat de function `groet();` is aangeroepen.
<br>
Bron: https://medium.com/javascript-in-plain-english/https-medium-com-javascript-in-plain-english-what-is-hoisting-in-javascript-a63c1b2267a1
<br>
Bron: https://developer.mozilla.org/nl/docs/Glossary/Hoisting

# Closures
Een closure is een function binnen een grotere function die gebruik maakt van variabelen/objecten/functions  die grotere function. De binneste function heeft dus toegang tot te function scope van de buitenste funtion. 
```js
function buiten() {
   const b = 10;
   function binnen() {
         const a = 20; 
         console.log(a+b);
    }
   return binnen;
}
```
In het bovenstaande voorbeeld kun je zien dat de funtion `binnen()` de `const b` gebruikt uit de function `buiten()` om `const a` mee op te tellen. 
<br>
Bron: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures
<br>
Bron: https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4

### Verbeter punten voor Herkansing
* Documenteer alles in een wiki page van front end
* Beschrijf alles concepten
* Hoisting duidelijkere taal en duidelijker met het voorbeeld
* Scope uitleg mist
* APA STIJL VOOR DE BRONNEN!
* Voorbeeld van progessivee enhancement
* Spellingsfouten eruit halen
<br>
Herkansing einde blok vier
