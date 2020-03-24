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
Bron: https://developer.mozilla.org/nl/docs/Web/JavaScript/Reference/Global_Objects/Object/prototype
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
In het bovenstaande voorbeeld word `mijnNaam` gehoist naar de functie `groet` en vervolgens in de `console.log` terwijl hij pas in de laatste regel een waarde krijgt toegekent.
<br>
Bron: https://medium.com/javascript-in-plain-english/https-medium-com-javascript-in-plain-english-what-is-hoisting-in-javascript-a63c1b2267a1
Bron: https://developer.mozilla.org/nl/docs/Glossary/Hoisting

# Closures
"Een closure is de combinatie van een functie gebundeld (ingesloten) met verwijzingen naar de omringende omgeving(de lexicale omgeving). Met andere woorden, een closure geeft je vanuit een innerlijke functie toegang tot het bereik van een buitenste functie. In JavaScript worden closures gemaakt telkens wanneer een functie wordt gemaakt, op het exacte moment dat de functie wordt gemaakt."
Bron: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures