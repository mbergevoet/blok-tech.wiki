# Welkom bij de blok-tech wiki van Merlijn!
# Week 1

## JS Bootcamp

### Dag 1 Js bootcamp

#### Var, Let, Const

Normale var's (in ES5) in JavaScript kunnen door de scope van een loop of functie heen lekken.
Bij let variabelen (vanaf ES6) kan dat niet gebeuren en houdt zich binnen de scope van een loop of functie.
const is het zelfde als let en kan niet lekken, maar kan ook na dat hij eenmaal is gedeclareerd niet worden veranderd, hij is dus constant.

#### ES releases

* ES10	ES2019	Summer 2019
* ES9	ES2018	June 2018
* ES8	ES2017	June 2017
* ES7	ES2016	June 2016
* ES6	ES2015	June 2015
* ES5.1	ES5.1	June 2011
* ES5	ES5	December 2009
* ES4	ES4	Abandoned
* ES3	ES3	December 1999
* ES2	ES2	June 1998
* ES1	ES1	June 1997

#### Enige JavaScript Synstax Guidelines

* Schrijf functies niet op één regel
* Gebruik spaties tussen tekens
* Gebruik comments in je code
* Voor variabelen en functies gebruik camelCase, beknopte, voor mensen te begrijpen en semantisch correcte namen
* Gebruik let tenzij de waarde constant moet blijven, gebruik dan const
* Zet operators op de zelfde regel
* Gebruik strikte gelijk aan teken ("===" & "!==" i.p.v "==" & "!=")
* Zet een spatie na een if niet er voor
* Gebruik string literals in plaats van "+" er tussen

### Dag 2 Js bootcamp

## Parameters en argurmenten
Je kunt stukken code hergebruiken als je het in een function zet en die meerder keren aanroept. 
Waarden in een function kunnen worden door gegeven buiten de functie door parameters.

function circle(x,y,diameter){
}

De waarden tussen de haakjes heten op zich zelf argumenten maar samen vormen ze de parameter.

### High order functions

Een high oder function is een function die meerdere niveau's heeft.
Bijvoorbeeld als je een andere function gebruikt als argument in de parameter van een bepaalde functie. Of als een function een andere function returned of initialiseerd.
Er bestaan ook al standaard high order function in de ES6 library van JavaScript voor Array's.

### Dag 3 Js bootcamp

#### Objects en Arrays

Een object is een verzameling van variabelen. Een array is ook een object maar werkt anders dan een standaard object. 
Met de "dot notation" kun je de variabelen binnen een object aanroepen (bijv. kast.lade). In een array kan dat ook maar dan gebruik je de index waarde (bijv. kast[0]).
Je kunt in een object ook objecten aanmaken en daar weer variabelen in stoppen of je kunt array's in een object stoppen. Zelf functions binnen een object zijn mogelijk, maar dan noem je ze methodes. 
Een array kan ook bestaan uit objecten of functies.

### Dag 4 Js bootcamp

#### Scope
Met scope wordt de toegankelijkheid en zichtbaarheid van variabelen bedoelt. 

Global scope, dit betekent dat variabele/function/object/array overal in de code kunnen worden opgeroepen.
Local/Function scope, dit bekent dat variabele/function/object/array alleen kunnen worden gebruikt binnen een function.
Block scope, dit gaat alleen over let en const, deze kunnen namelijk niet gebruikt worden buiten een block oftewel curley braces.

#### Hoisting
Wanneer een variabele/function/object/array wordt aangeroepen voordat hij gedefinieerd is zorg de JavaScript interpreter er voor dat de definitie naar boven wordt geplaatst (gehoist) zodat de code kan werken.

## Project Tech

### Brainstormen over dating app functies
* Mensen ontmoeten op basis van hobbies, sport, muziek, huisdieren etc.
* Baasjes van dieren elkaar laten ontmoeten
* "Dating" om nieuwe vrienden te maken, dus zonder liefde
* Vrienden koppelen via het game platform steam
* Op basis van een quiz mensen laten matchen
* Een dilemma voorleggen aan mensen en ze laten matchen als ze like-minded zijn of dus het zelfde antwoord op het dilemma hebben gegeven
* "Dating" voor sugar-daddy's/sugar-baby's
* "Dating" waarbij je matched en dan voor elkaar gaat koken op de eerste date
* "Married at first sight" date/ Blind date
* Matchen op basis van film smaak en dan naar een film van dat genre als eerste date

### Features
* Persoonlijke quiz en mensen matchen als ze de zelfde antwoorden hadden
* Mensen matchen op hobby's
* Huisdieren gebruiken om mensen te laten matchen

## Benchmark
### Kenmerken van bestaande dating apps
* E-matching: Alleen voor serieuze relaties. Je geeft zelf aan naar wat je opzoek bent en maakt zelf de matches. De organisatie van E-matching kan jou ook tips en adviezen geven of je kunt een "DatingPro" inschakelen.
* Tinder: Voor serieuze relaties maar vooral voor korte ontmoetingen. Je swiped door een kaarten stapel naar links of rechts om iemand te liken of af te wijzen. Je kunt de leeftijd en afstand kiezen waarop je mensen wilt zien in de kaarten stapel. Het swipen gaat vooral op uiterlijk maar je kunt ook tekst in de bio toevoegen.
* TheInnerCircle: Is een meer exclusievere dating app waar gebruikers die willen deelnemen worden gescreened om toe gelaten te worden. Je kunt kiezen om te swipen of kiezen voor een grid waar alle matches in staan. Je kunt advies krijgen op je profiel om meer matches te scoren en InnerCirle bied zelfs suggesties voor een date locatie zoals restaurants, bars en koffietentjes.
* Parship: Iets meer een standaard dating website voor serieuze relaties en alleen voor hogeropgeleiden. De leeftijd van de doelgroep ligt dan ook wat hoger dan bij Tinder bijvoorbeeld maar wel onder de 30. Je doet aan het begin een persoonlijkheidstest en op basis daarvan krijg je de best passende personen te zien om mee in contact te komen. Ook hier kun je advies krijgen van professionals op het gebied van daten. Het is wel een betaalde website.
* Happn: Hier kun je machten met mensen waarmee je het pad hebt gekruist. De app registreert als mensen bij elkaar in de buurt zijn geweest en geeft je dan een optie om die persoon te accepteren of af te wijzen. 
* Lexa: Is ook een dating website voor serieuze relaties. Je kunt hier onder andere ook swipen op matches maar ook een gedetailleerde zoekfunctie om passende profielen te vinden. Lexa bied ook singels avonden/borrels aan om je kans op succes te vergroten. Vervolgens kun je dan berichten naar elkaar sturen om elkaar zo beter te leren kennen.
* Our time: Is een dating site voor mensen van 50+. Het is onderdeel van Lexa. Het gaat bij deze "datingservice" vooral over mensen met dezelfde interesses vinden. Ourtime organiseerd net als bij Lexa activiteiten voor 50 plussers om andere leden persoonlijk te ontmoeten. 
* Pepper: Is geen conventionele dating website. Bij Pepper gaat het vooral om foto's van de mensen die er lid van zijn. Als profiel maak je een foto collage van dingen die je leuk vind en dat moet een goed beeld geven van jou als persoon. "Een afbeelding zegt meer dan 100 woorden". Ook schrijf je nog een kleine bio bij je profiel. Volgens pepper zijn andere dating services niet diepgaand genoeg en dat is juist wat ze hier wel willen creëren.
* Zoosk: Is een toegankelijke dating app/website. Je maakt een profiel en door het slimme algoritme dat er achter zit stelt de app automatisch mensen voor die goed bij je passen. Dit is het belangrijkste "verkooppunt" van Zoosk, je acties brengen meer te weeg dan woorden.  
* Victoria Milan: Is meer een koppen service voor affaires. Mensen die hier op zitten zijn direct en eerlijk en hebben geen zin in dating spelletjes. Je kunt zoeken naar mensen in je buurt net als Tinder. Anonimiteit staat hoog bij Victoria Milan en de afstand die je ziet staan bij het profiel van iemand wordt altijd hoger geschat zodat het nog anoniemer te maken. 

### Serieuze Dating apps

## Style guide

### Dating app naam: Amat'ch

### Kleuren
* #C9E5FF
* #FFE6ED
* #000000
* #FFFFFF

### Logo

![Logo AMATch](https://dewey.tailorbrands.com/production/brand_version_mockup_image/350/2647397350_67703c31-6ea7-4f60-bea4-ac63c0585b62.png?cb=1581506441 "Logo Dating App")

Logo website: https://studio.tailorbrands.com/business/42990040/wizard/edit/typeface/font?currentId=2647397350&logosStepId=262296821&origBrandVersionId=2647384789&originalIndex=0&type=text

### Font
Circular std


# Week 2

## Front-end

### Jobstory
Wanneer ik een profiel heb aangemaakt met mijn hobby's en interesses wil ik mensen met dezelfde interesses kunnen opzoeken, vinden en matchen zodat ik iemand kan ontmoeten met overeenkomende interesses en we beter bij elkaar passen.

### HTML CSS JavaScript Breakdown
Ik heb profielen nodig op de site met informatie er in over de desbetreffende persoon.
Het algorithme doet een voorstel en op basis van de foto en de interesses en die kun je als gebruiker bevestigen of afwijzen.

#### HTML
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
#### Javascript
Profiel informatie word in een object of array opgeslagen die vervolgens in de database komt. Die array's worden gefilterd met een js functie die de matches ophaalt en toont aan de gebruiker die vervolgens kan goedkeuren. 

### Workload

#### Stappen
1. Dating site/profielen maken in html
1. Dating site/profielen maken in css
1. Knoppen in js klikbaar maken
1. Informatie in array's stoppen
1. Array's in de database opslaan
1. On click een request die de interesses opvraagt van de andere profielen sturen naar de database sturen
1. Het request vergelijken met jou profiel interesses
1. De overeenkomende profielen laten zien aan jou

#### Uren

* HTML en indeling (8h)
* CSS responsive & styling (10h)
* Client side JS (20h)
* Server/ Node JS (20h)
* Database opzetten (10h)

## Back-end

### Node JS
Modules kun je gebruiken voor promises. Je deelt je code op in losse bestanden en die kun je hergebruiken met behulp van een promise.

## Project Tech
Statische prototype maken.

# Week 3

## Front-end
* Een pagina waarin je progressive disclosure binnen je feature uitlegt
* Een pagina waarin je progressive enhancement binnen je feature uitlegt

### Progressive disclosure 
Het voorkomen van een overvloed aan content en opties aan gebruikers. Het wordt vooral gebruikt bij formulieren op een website. Wanneer een gebruiker een tekst veld invult of een checkbox aanklikt bijvoorbeeld kan het zijn dat er dan meer opties te voorschijn komen (nog meer checkboxes of tekst velden). Door dat te doen heeft de gebruiker niet het idee dat hij overspoeld wordt met opties en snapt hij ook waar het over gaat. Want als een gebruiker zo maar een hele waslijst aan opties voorgeschoteld krijgt ziet hij door de bomen het bos niet meer en zit er geen logica achter. Door middel van progressive disclosure wordt de gebruiker in kleine stapjes door een proces geleid door steeds kleine beetjes content/informatie voor geschoteld te blijven.

### Progressive enhancement 
Het bevorderen van de gebruikservaring met behulp van css en js. De app moet namelijk ook nog kunnen werken op een kindle e-reader bij wijze van spreken waar geen opties voor css en js zijn. Alle functies moeten toegankelijk zijn met alleen HTML.

### Toepassing
Ik gebruik progressive disclosure in mijn zoek functie en in mijn filter functie op de resultaten pagina.
Ik gebruik progressive enchancement op punten waar transities of partial states nodig zijn.

### Code principes
#### HTML
1. Goede indentatie
1. Juist geneste tags
1. Zinnige namen voor classes/id's met camelCase
van smashingmagazine.com
#### CSS
1. Gebruik shorthand
1. DRY (dont repeat yourself)
1. Niet te veel "Overriding chains" gebruiken
van smashingmagazine.com & dev.to
### JS
1. Zinnige namen gebruiken voor variabelen en functies
1. Laat functies één ding doen
1. Gebruik const voor variabelen die niet veranderen


## Back-end

### Templating
EJS is een templating engine waarmee je je HTML kunt opdelen in delen en inladen. EJS is bijna het zelfde als HTML maar heeft meer functionaliteiten. Één daarvan is het kunnen 'includen' en inladen van kleinere ejs bestanden. Je kunt kleine stukjes HTML in een ander bestand schrijven en die hergebruiken. Je kunt bijvoorbeeld een formulier in een appart ejs bestand zetten zodat je die dus kan hergebruiken op verschillende pagina's. Je hoeft dan niet steeds de zelfde code opnieuw in schrijven. Het enige dat nodig is is één simpele regel code.
```html
<%- include('example') %>
```
Met EJS kun je ook data invoegen vanuit een database of json bestand. Je ejs bestanden en css fungeren dan alleen als een template of sjabloon want er staat geen statische, hardcoded content meer in en is dus vervangbaar en dynamisch. Dat scheelt een hoop werk want je hebt maar een paar regels code nodig om de data te veranderen op een pagina.
```html
<%= data[index].attrubuteOne%>
```
<% tags gebruikt ejs om dingen toe te voegen. Als je content wilt renderen op een pagina gebruik je <%=. Als je een ander ejs bestand wilt includen in je index gebruik je <%-. En als je js wilt invoegen gebruik je alleen <%.

### HTTP 
Er zijn verschillende HTTP codes die de status van bepaalde processen laten zien.
* 1xx zijn om te informeren
* 2xx zijn om succes en conformatie aan te geven
* 3xx zijn om een omleiding (redirection) aan te geven
* 4xx zijn om errors aan te geven die plaats vinden bij de gebruiker
* 5xx zijn om errors aan te geven die plaats vinden op de server

## Project Tech
### Feedback code van eerste statische prototype
* Hou de zoek functie simpel voor een eerste hobby voorkeuren en gebruik daarna filters op de resultaten pagina.
* Gebruik Checkboxes voor de hobby keuzes in plaats van invoer velden, dat is makkelijker voor later met de database.
* Categorieen van hobby's kun je met progressive disclosure.
* Maak een vaste lijst van hobby's waar gebruikers uit kunnen kiezen.
* Geef aan waar je progressive enhancement gebruikt en hoe het de ervaring dus verrijkt.

### Linters onderzoek
van eslint.org
Linters like JSLint or JSHint can detect potential bugs, as well as code that is difficult to maintain. Since linters are automated tools running them doesn't require manual work once they've been set up.

van performance.com
Linting is the automated checking of your source code for programmatic and stylistic errors. This is done by using a lint tool (otherwise known as linter). A lint tool is a basic static code analyzer.

van cran.r-project.org
Lastly build a Lint object which describes the issue. See ?Lint for a description of the arguments.
Voorbeeld
```js
#' @describeIn linters checks that '<-' is always used for assignment
#' @export
assignment_linter <- function(source_file) {
  lapply(ids_with_token(source_file, "EQ_ASSIGN"),
    function(id) {
      parsed <- source_file$parsed_content[id, ]
      Lint(
        filename = source_file$filename,
        line_number = parsed$line1,
        column_number = parsed$col1,
        type = "style",
        message = "Use <-, not =, for assignment.",
        line = source_file$lines[parsed$line1],
        linter = "assignment_linter"
        )
    })
}
```
# Week 4

## Front-end
In de les hebben we behandeld hoe je een js functie kunt schrijven die kijkt hoe veel elementen van een bepaalde soort er in een document zitten en die elementen terug geeft in een array. 

Hoe kan je één functie gebruiken voor het handelen van meerdere events

Bron:http://jsfiddle.net/oscarj24/h722g/1/
```html
<a href="javascript:void(0);" id="l1">Link 1</a>
<a href="javascript:void(0);" id="l2">Link 2</a>
<a href="javascript:void(0);" id="l3">Link 3</a>
<a href="javascript:void(0);" id="l4">Link 4</a>
<div id="log"></div>
```
```js
$('body').click(function(event) {

  var log = $('#log');

  if ($(event.target).is('#l1')) {
    log.html(event.target.id + ' was clicked.');
  } else if ($(event.target).is('#l2')) {
    log.html(event.target.id + ' was clicked.');
  } else if ($(event.target).is('#l3')) {
    log.html(event.target.id + ' was clicked.');
  } else if ($(event.target).is('#l4')) {
    log.html(event.target.id + ' was clicked.');
  } else {
    log.html('');
  }
});
```
### High order functions
Moeten worden gebruikt voor mijn jobstory. Een high order function is een function die andere functions als argument kan gebruiken of kan returnen. De onderliggende reden waarom dit handig is is omdat als je een groot en complex script gaat schrijven je code wilt kunnen hergebruiken en opdelen in kleinere stukjes zodat het makkelijker wordt om bugs te vinden en verhelpen. Je gaat je code als het ware abstract maken door er over na te denken als acties en niet alleen in waarden.
Brond: https://eloquentjavascript.net/05_higher_order.html

## Back-end
EJS bestanden serveren aan de client en html opsplitsen in partials en die inladen als één geheel.
Data toevoegen en verwijderen van de server. 

Om het doorsturen van data aan de server makkelijker te maken heb ik twee nieuwe npm modules geinstalleerd; slug en body-parser. 

Middleware functions zijn functions die toegang hebben tot het request object (req), hetresponse object (res), en de volgende middleware function in de request-response cycle van de applicatie. De volgende middleware function wordt meestal aangeduid met een variabele met de naam 'next'.

## Project Tech
Ik heb filters toegevoegd aan de resultaat pagina en functionaliteit gehaald uit het eerste zoek formulier. Gebruikers vinden het makkelijker om te filteren dan op iets te zoeken waarvan ze niet zeker weten wat ze zoeken.

Ik voeg deze lijst met hobby soorten toe in de filter balk aan de hand van de feedback van vorige week
* Sport
* Outdoor
* Muziek
* Koken
* Dans
* Lezen
* Gamen
* Development
* Film
* Fotografie
* DIY
* Huisdieren
* Sociale Media

# Week 5

## Front-end

### Prototypes in JavaScript

### Hoisting
"Functies en variabelen zijn hoisted (letterlijk: "getakeld" of "omhoog gehesen") in JavaScript. Hoisting is het gedrag in JavaScript waarbij declaraties naar het begin van een scope verplaatst worden (globale scope of de scope van de huidige functie).
Dit betekent dat men een functie of een variabele kan gebruiken vooraleer ze gedeclareerd is. Met andere woorden: een functie of een variabele kan geclareerd worden nadat ze al is gebruikt."
Bron: https://developer.mozilla.org/nl/docs/Glossary/Hoisting

### Closures

## Back-end

### MongoDB
Nu ik een client side server heb geschreven en daarin data heb toegevoegd,  verwijderd en veranderd is het nu de bedoeling dat ik met MongoDB een database ga hosten met Atlas en die koppelt zal worden aan mijn server en de data zal opslaan die daar in gaat. Atlas is een gratis service die MongoDB aanbied samen met hun UI Compass. Daarmee kun je bijvoorbeeld json bestanden uploaden naar de server en nieuw collections aamaken om data in te stoppen. 
Om te kunnen verbinden met je Mongodb database heeft de server, de port, host en de database naam nodig. Die haalt de server uit een .env bestand en met een functie kan de server de URL "bouwen" en een verbinding maken met de MongoDB Atlas database.

## Project Tech

# Week 6

## Front-end

## Back-end

## Project Tech