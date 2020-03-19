# Prototypes in JavaScript
"Alle objecten in JavaScript zijn afstammelingen van het Object; alle objecten erven methode's en eigenschappen van Object.prototype, ze kunnen trouwens overschreden worden bijvoorbeeld, een andere constructors' prototypes overschrijden de constructor eigenschap en voorzien hun eigen  toString() methode's.

Veranderingen in het Object prototype object zijn zichtbaar voor alle objecten door prototype chaining, tenzij de eigenschappen en methode's onderworpen door deze veranderingen worden overschreden verderop de prototype chain. Dit voorziet een vrij krachtig althans potentieel gevaarlijk mechanisme om het gedrag van een object te overschrijden of aan te vullen."
Bron: https://developer.mozilla.org/nl/docs/Web/JavaScript/Reference/Global_Objects/Object/prototype

# Hoisting
"Functies en variabelen zijn hoisted (letterlijk: "getakeld" of "omhoog gehesen") in JavaScript. Hoisting is het gedrag in JavaScript waarbij declaraties naar het begin van een scope verplaatst worden (globale scope of de scope van de huidige functie). Dit betekent dat men een functie of een variabele kan gebruiken vooraleer ze gedeclareerd is. Met andere woorden: een functie of een variabele kan geclareerd worden nadat ze al is gebruikt." 
Bron: https://developer.mozilla.org/nl/docs/Glossary/Hoisting

# Closures
"Een closure is de combinatie van een functie gebundeld (ingesloten) met verwijzingen naar de omringende omgeving(de lexicale omgeving). Met andere woorden, een closure geeft je vanuit een innerlijke functie toegang tot het bereik van een buitenste functie. In JavaScript worden closures gemaakt telkens wanneer een functie wordt gemaakt, op het exacte moment dat de functie wordt gemaakt."
Bron: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures