#Week 1

In de eerste week lag de focus op het bedenken van een concept voor een matching website. Mijn rol binnen het team was het actief stimuleren van het ideatieproces. Hoewel mijn eerste idee een matching app voor speeldates tussen huisdieren, uiteindelijk gekozen werd, heb ik bewust ruimte gemaakt om meerdere ideeën te verkennen. We hebben meer dan vijftien ideeën besproken voordat we een keuze maakten.

# Week 2
In week twee heb ik gewerkt met Express, EJS en MongoDB. Samen met Yunus heb ik de server gekoppeld aan de database. Hier heb ik geleerd hoe je data opslaat en structureert in verschillende collections.
We maakten een taakverdeling waarbij ik verantwoordelijk werd voor filtering en later de matchingpagina. Op dat moment leek de planning duidelijk, maar in de praktijk bleek dat afspraken niet altijd werden nageleefd.

# Week 3
In week drie liep ik vast op het onderwerp API’s. Binnen de groep werd hier weinig richting aan gegeven, waardoor ik dit zelfstandig ben gaan onderzoeken.

Tijdens dit proces heb ik geleerd dat er een belangrijk onderscheid is tussen twee soorten API’s:
•	Browser Web API: deze draait in de browser en kan direct worden aangesproken door frontend code (bijvoorbeeld via navigator). 
•	Online Data API: deze draait op een externe server en is via HTTP requests benaderbaar, waarbij data vaak in JSON-formaat wordt teruggegeven. 
Op basis van dit inzicht hebben we bepaald hoe we API’s in ons project wilden gebruiken. We wilden API inzetten voor twee functies:
1.	het ophalen van de locatie van de gebruiker 
2.	het tonen van parken als mogelijke afspreeklocaties.
Voor de locatie heb ik gebruikgemaakt van de Geolocation API in de frontend. Hierbij heb ik geleerd dat:
•	Geolocation + fetch plaatsvindt in script.js, omdat dit in de browser draait en toegang heeft tot navigator 
•	Opslag in MongoDB via server.js verloopt, omdat alleen de backend toegang heeft tot de database 
Dit inzicht hielp mij om de scheiding tussen frontend en backend beter te begrijpen en bewuster keuzes te maken in waar functionaliteit wordt geïmplementeerd.


# Week 4

In deze week heb ik gewerkt aan het correct gebruik van ObjectId’s en het opzetten van meerdere collections. Een concreet leerpunt was dat gebruikers niet op basis van naam geïdentificeerd moeten worden. Ik ontdekte dat wanneer twee gebruikers dezelfde naam hebben, data zoals locatie verkeerd gekoppeld kan worden. Daarom is het essentieel om met unieke identifiers te werken.
Daarnaast begon de samenwerking binnen het team te verslechteren. Deadlines werden minder serieus genomen en taken werden verschoven.
Tijdens dit project heb ik mij ook ontwikkeld in het gebruik van de terminal. Voor dit blok had ik hier nog geen ervaring mee, maar gaandeweg ben ik de terminal actief gaan gebruiken voor het runnen van mijn server, het beheren van bestanden en het werken met Git.

Een moment dat voor mij bijzonder was, vond plaats in week 4 tijdens de securityles. De docent (Ivo) ging ervan uit dat ik al langer met de terminal werkte, terwijl ik hier pas net mee was begonnen. Dit gaf mij het gevoel dat ik in korte tijd grote stappen had gezet in mijn technische ontwikkeling.

In week drie en vier heb ik mij specifiek gericht op de opbouw van de registratie en de bijbehorende screenflow. Ik heb nagedacht over welke vragen we op welk moment aan de gebruiker stellen en hoe we dit zo eenvoudig en overzichtelijk mogelijk kunnen maken.

Door deze focus heb ik beter inzicht gekregen in hoe een gebruikersflow samenhangt met de technische structuur van de applicatie. Het werken met EJS heeft mij hierbij geholpen om de verschillende stappen logisch op te bouwen en te koppelen aan de backend.


# Week 5 

In week vijf heb ik een belangrijke werkwijze geleerd van een student uit een andere groep (Benjamin), namelijk het werken met gescheiden CSS- en JavaScriptbestanden. Dit maakt samenwerken en mergen overzichtelijker. Vanaf dat moment ben ik bewust op deze manier gaan werken.

In dezelfde week werd een actief teamlid ziek. Hierdoor nam mijn werklast toe. Hij heeft de kennisbank probeerde bij te houden maar soms was ik alleen in de les. 

**MongoDB en Locaties**

_Waar loop ik vast? _
Wanneer twee gebruikers dezelfde naam hebben, worden de locaties automatisch aan één gebruiker gekoppeld. Daarom is het belangrijk dat gebruikers unieke namen krijgen.
_Oplossing_
Username moet uniek zijn en daarvoor moeten we een foutmelding geven als de de gebruikernaam al is gebruikt. 

# Week 6

In week zes heb ik gewerkt met middleware en gebruikersvalidatie. Mijn grootste ontwikkeling lag hier in het begrijpen van datalogica en screenflows.

Een belangrijk inhoudelijk inzicht was dat ons concept (één huisdier per gebruiker) niet realistisch was. Daarom heb ik een oplossing bedacht waarbij gebruikers meerdere dieren kunnen toevoegen via hun profiel.

# Week 7

In week zeven heb ik gewerkt aan wachtwoordfunctionaliteiten zoals resetten en wijzigen met bcrypt. Ik heb geleerd hoe wachtwoorden veilig gehasht en vergeleken worden.

In eerste instantie heb ik één change password functionaliteit opgezet, met het idee dat deze zowel gebruikt kon worden voor “wachtwoord vergeten” als voor het aanpassen van het wachtwoord binnen het profiel. Tijdens het uitwerken realiseerde ik mij echter dat dit eigenlijk twee verschillende features zijn, met elk een eigen gebruikersflow en beveiligingsniveau.

# Week 8

Voor het mergen hadden we een duidelijke afspraak gemaakt: op donderdag 2 april moest alle code klaar zijn, zodat we tijd hadden voor integratie, debugging en het publiceren van de website.
De dag daarvoor was ik zelf ziek, maar ik heb donderdag de hele dag online met mijn team gewerkt om het proces te ondersteunen. Uiteindelijk werd pas op zondagavond (6 april) aangegeven dat de code klaar was om te mergen.

Tijdens de bespreking op maandag bleek dat:
•	de matchingfunctionaliteit niet volgens afspraak was geïmplementeerd 
•	er geen API gebruikt was 
•	de CSS en JavaScript niet responsive waren 

Wat voor mij moeilijk was, is dat deze problemen binnen het team niet als kritisch werden gezien. Er werd voorgesteld om het project zo in te leveren.
Op dat moment heb ik bewust een grens gesteld en ervoor gekozen om mij te focussen op mijn eigen onderdelen: login, registratie, change password en reset password. Dit was een keuze om kwaliteit te waarborgen binnen mijn eigen verantwoordelijkheid.

Yunus en ik hebben succesvol alles gemerged op GitHub. Daarna hebben we geprobeerd de applicatie te deployen via zowel Render als Railway, maar op beide platforms kregen we een 'Internal Server Error'. We hebben samen de logs gecontroleerd en de configuratie meerdere keren aangepast. Uiteindelijk is het ons op het laatste moment toch gelukt om het probleem op te lossen en de applicatie succesvol live te zetten! ( [live-website](https://huisdier-bumble.onrender.com/) )

#Algemene reflectie

Dit blok was technisch zeer leerzaam, maar organisatorisch uitdagend.

Ik heb geleerd hoe frontend en backend samenwerken, hoe data gestructureerd wordt en hoe je veilige gebruikerssystemen bouwt. Tegelijkertijd heb ik ervaren hoe groot de impact van samenwerking is op het eindresultaat.

Een belangrijk leerpunt voor mij is dat ik in toekomstige projecten:
•	eerder moet ingrijpen bij slechte samenwerking 
•	duidelijkere grenzen moet stellen 
•	en actiever moet sturen op afspraken en verantwoordelijkheden 

Wat mij binnen het groepsproces vooral heeft uitgedaagd, was niet zozeer dat bepaalde kennis ontbrak of dat niet alles direct begrepen werd. Ik heb juist ervaren dat leren ook betekent dat je dingen nog niet weet en daar samen in groeit.

Wat voor mij zwaarder woog, was het gebrek aan actieve betrokkenheid bij het leerproces. Ondanks dat er gebruik kon worden gemaakt van slides en de kennisbank, en bronnen binnen de groep werden gedeeld, werd hier niet altijd verantwoordelijkheid voor genomen. Dit zorgde ervoor dat kennisontwikkeling niet gezamenlijk plaatsvond, maar vaak individueel bleef.

Daarnaast realiseerde ik mij dat coderen slechts de tweede stap is binnen het ontwerpproces. De eerste stap ligt in het maken van doordachte conceptuele keuzes: waarom gebruikt een gebruiker deze applicatie, hoe beweegt een gebruiker door het systeem en hoe kun je interacties zo eenvoudig en betekenisvol mogelijk maken.

Binnen ons project merkte ik dat deze conceptuele laag soms onderbelicht bleef. Matching werd bijvoorbeeld voornamelijk gezien als een swipe-mechanisme, terwijl er juist meer waarde ligt in het ontwerpen van betekenisvolle connecties tussen gebruikers. Het gebrek aan gezamenlijke verdieping in deze fase heeft naar mijn idee invloed gehad op de kwaliteit en het leerpotentieel van het eindproduct.

Dit inzicht neem ik mee naar toekomstige projecten, waarin ik niet alleen wil bijdragen aan de technische uitwerking, maar ook actiever wil sturen op de conceptuele kwaliteit en het gezamenlijke denkproces.
Daarnaast heb ik binnen het team een rol genomen in het bewaken van de kwaliteit van de front-end. Ik heb actief gelet op het gebruik van consistente CSS-structuren, zoals het werken met :root variabelen en het vermijden van vaste pixelwaarden waar dit de responsive weergave beïnvloedt.

Door dit regelmatig te benoemen en te controleren binnen het team, heb ik bijgedragen aan een meer consistente en schaalbare styling. Dit was voor mij een waardevolle ervaring in het nemen van verantwoordelijkheid voor de kwaliteit van het eindproduct.

Als ik dit project opnieuw zou doen, zou ik mij vooral willen verdiepen in:
•	Routers
•	API-integratie (bijvoorbeeld voor parken in Nederland) 
•	en betere keyframe animatie 


# HERKANSING | Week 1
Nieuw branch: herkansing-ceren

Schone code: Voor de herkansing heb ik het project opgeschoond. Ik heb gekeken welke packages echt nodig zijn voor mijn onderdeel (registratie, login, database en sessies) en onnodige dependencies verwijderd. Zo blijft de code overzichtelijker en kan ik beter uitleggen hoe mijn feature werkt.

## Registratie

**POST-route** 
Wanneer een gebruiker het registratieformulier invult en op "Create account" klikt, worden alle gegevens naar de server gestuurd. 
Met _req.body_ lees ik de gegevens uit het formulier, zoals naam, e-mailadres en geboortedatum. Vervolgens controleer ik of de gebruiker 18 jaar of ouder is en of de twee wachtwoorden overeenkomen
_findOne()_ Of het e-mailadres al bestaat in de database.
_Veiligheid:_ Voordat het wachtwoord wordt opgeslagen, maak ik met bcrypt een hash.
_insertOne()_ De gebruiker wordt opgeslagen in de MongoDB database. Daarna maak ik een apart object aan voor het huisdier en sla ik deze op in de animals-collectie.

**Database**
const { MongoClient, ObjectId } = require("mongodb"); => wordt MongoDB geimporteerd. ObjectID is unieke id van elke gebruiker. 
async & await => Met await wacht de server tot MongoDB klaar is met de actie, voordat de volgende stap wordt uitgevoerd.

## Login
## Reset Password
**messageMiddleware toegevoegd. 
## Change Password
**userValidate : Omdat ik userValidate middleware gebruik, hoef de link geen userId te bevatten. 
## Logout
https://bnieskens.notion.site/Login-logout-met-session-1d40e9dd962080e8bb72c8c1695b5263
##Routers
Routes zorgen ervoor dat aanvragen naar de juiste code worden gestuurd. Voor het beter begrijpen van routes heb ik gebruikgemaakt van de documentatie van Mozilla Developer Network (MDN). 

# Belangrijskte wijzigingen 
## 1.Routes structureren
Mijn oorspronkelijke server.js-bestand was ongeveer 500 regels lang. Om de code overzichtelijker en beter onderhoudbaar te maken heb ik de applicatie opgesplitst in verschillende routes:

authRoutes: registreren, inloggen en uitloggen.
passwordRoutes: wachtwoord vergeten en wachtwoord wijzigen.
homeRoutes: Home pagina. Hoewel dit voor een klein project niet strikt noodzakelijk is, sluit deze structuur beter aan bij hoe Express-applicaties worden opgebouwd.

<img width="263" height="888" alt="oude-code" src="https://github.com/user-attachments/assets/4aac4e0d-acaa-461a-8a3b-8661efc1c99c" /> => 
<img width="269" height="777" alt="mijn-gedeelte" src="https://github.com/user-attachments/assets/3767528f-e871-4af4-a30b-f98f1354c2ff" />

## 2.Toegangscontrole
Ik heb gecontroleerd of een gebruiker is ingelogd voordat changePassword en home pagina's worden weergegeven. Hiervoor gebruik ik middleware die de sessie controleert. 

<img width="468" height="124" alt="image" src="https://github.com/user-attachments/assets/953634c4-ed34-4cc5-bee6-6920b9feb9ba" />

## 3.Databaseverbinding
Voor het beschikbaar maken van de database in de routes heb ik verschillende oplossingen onderzocht:
•Een aparte database.js
•Routes exporteren als functie en de databaseverbinding meegeven vanuit server.js.
•De databaseverbinding opslaan in server.js en via middleware beschikbaar maken:
app.use((req, res, next) => {
req.db = db
next()
})
Hierdoor heb ik beter geleerd hoe middleware gebruikt kan worden om gedeelde functionaliteit beschikbaar te maken binnen meerdere routes.
Ik heb voor de derde oplossing gekozen omdat deze eenvoudig is en goed aansluit bij de bestaande projectstructuur. 

## 4.Logout-functionaliteit
Ik heb een logout-functionaliteit toegevoegd (authRoutes, regel 110-118). Bij het uitloggen wordt de sessie vernietigd en wordt de gebruiker teruggestuurd naar de loginpagina. 

## 5.Script.js if conditions
Eerst ging mijn script ervan uit dat alle HTML-elementen altijd op elke pagina bestaan. Maar omdat dezelfde script.js op meerdere pagina's wordt geladen, waren sommige HTML-elementen niet altijd aanwezig. Hierdoor ontstonden fouten zoals: ‘cannot read properties of null’.
Daarom heb ik gecontroleerd of elementen bestaan voordat ik deze gebruik. Bijvoorbeeld:
<img width="544" height="512" alt="if-controles" src="https://github.com/user-attachments/assets/9f4b9377-c449-4ba2-93e2-5f80693c499c" />
Hierdoor kan dezelfde JavaScript-code veilig op meerdere pagina's worden gebruikt zonder runtime errors.

## 6.Leeftijdscontrole
De functie voor het berekenen van de leeftijd had ik al eerder gemaakt, maar tijdens de herkansing ben ik beter gaan begrijpen waarom dezelfde controle zowel in de frontend als in de backend nodig is. In script.js controleer ik de leeftijd om direct feedback aan de gebruiker te geven. Hierdoor hoeft de gebruiker niet eerst het volledige formulier te versturen. 

In server.js voer ik dezelfde controle opnieuw uit voordat de gebruiker wordt opgeslagen in MongoDB. Frontend-validatie alleen is namelijk niet voldoende, omdat gebruikers JavaScript kunnen uitschakelen of handmatig requests kunnen versturen. Hierdoor blijft de opgeslagen data betrouwbaar en voldoet de applicatie aan de eis dat gebruikers minimaal 18 jaar oud moeten zijn.

**Bronnen dat ik tijdens project regelmatig heb gebruikt**

1. Mozilla Developer Network. (z.d.). Express web framework (Node.js/JavaScript): Routes. Geraadpleegd op 20 juni 2026, van https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Server-side/Express_Nodejs/routes
2.B. Nieskens. (z.d.). Login-logout met session. Geraadpleegd op 20 juni 2026, van https://bnieskens.notion.site/Login-logout-met-session-1d40e9dd962080e8bb72c8c1695b5263
3.Stack Overflow. (z.d.). Stack Overflow. Geraadpleegd op 20 juni 2026, van https://stackoverflow.com
4.Hogeschool van Amsterdam. (z.d.). Project Tech kennisbank en lesmateriaal
5.Mozilla Developer Network. (z.d.). MDN Web Docs. Geraadpleegd op 20 juni 2026, van https://developer.mozilla.org
6.W3Schools. (z.d.). W3Schools Online Web Tutorials. Geraadpleegd op 20 juni 2026, van https://www.w3schools.com

