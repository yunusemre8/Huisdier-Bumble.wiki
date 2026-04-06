
Week 4

In week 4 ben ik begonnen met het maken van de wireframes en het stijlblad. Voor het stijlblad heb ik onderzoek gedaan naar de lettertypes die verschillende datingsites gebruiken, en gekeken naar welke combinaties zowel speels als professioneel ogen. Uiteindelijk heb ik gekozen voor het lettertype Nunito, omdat dit naar mijn mening het beste bij deze combinatie past.
Voor de kleuren heb ik een kleurenpalet samengesteld op basis van verschillende afbeeldingen die aansluiten bij het onderwerp van de app.
Daarna zijn Alisa en ik aan de slag gegaan met de wireframes. Met behulp van het stijlblad hebben we deze verder uitgewerkt. Hierdoor kregen we een duidelijk beeld van hoe onze app eruit komt te zien. Dit maakte het ook mogelijk om gerichte feedback te verzamelen en vervolgens te starten met de ontwikkeling van de app.

Week 5

In week 5 ben ik begonnen met de styling van de pagina’s. Ik heb me vooral gericht op de registratiepagina zodat er een duidelijke basis is. Hierbij heb ik het stijlblad en de wireframes zo goed mogelijk gevolgd, zodat de vormgeving consistent blijft met de rest van het ontwerp.
Daarnaast heb ik back-buttons toegevoegd, zodat gebruikers eenvoudig tussen de verschillende pagina’s kunnen navigeren. Dit was wel een uitdaging, omdat het soms lastig was om de styling precies overeen te laten komen met de wireframes. Kleine details zoals uitlijning, spacing kostten meer tijd dan verwacht. 

Week 6

In het begin van deze week hebben wij als groep besloten dat Ceren verder gaat met de register pagina, omdat zij al veel backend hiervoor gemaakt had. Mijn nieuwe opdracht was de matching pagina maken.
Als eerste heb ik alle html geschreven en ben ik begonnen met het ontwikkelen van de swipefunctie voor de afbeeldingen, dit is namelijk een belangrijk aspect voor onze dating app. Het doel was om een soort kaarten over elkaar heen te laten liggen, zodat gebruikers deze konden swipen, vergelijkbaar met een dating-app. Hiervoor moesten de afbeeldingen op elkaar gestapeld worden. Dit heb ik opgelost door gebruik te maken van de z-index in CSS, waardoor ik kon bepalen welke kaart bovenaan ligt. Door deze waarde aan te passen na een swipe, kon ik ervoor zorgen dat de volgende kaart naar voren kwam.
Tijdens dit proces liep ik tegen een probleem aan: de kaarten bleven na het swipen soms gedeeltelijk in beeld hangen. Dit zorgde voor een minder vloeiende gebruikerservaring. Het was lastig om te bepalen wanneer een swipe volledig was en hoe de kaart daarna netjes uit beeld moest verdwijnen.
Om dit op te lossen heb ik in de javascript een grens ingesteld: zodra een kaart tot een bepaald punt wordt geswipet, wordt er automatisch een animatie geactiveerd die de kaart volledig uit het scherm laat bewegen. Hierdoor verdwijnen de kaarten vloeiend en komt de volgende kaart direct goed in beeld.
Door dit probleem op te lossen heb ik geleerd hoe belangrijk het is om niet alleen naar functionaliteit te kijken, maar ook naar de gebruikerservaring. Daarnaast heb ik mijn kennis, met name op het gebied van z-index, animaties en transitions, verder ontwikkeld.

Week 7

In deze week heb ik mij vooral gefocust op het ophalen van data uit de database en het toepassen hiervan op de pagina. Dit verliep over het algemeen vrij soepel, mede doordat groepsgenoten hier al ervaring mee hadden en mij hierin goed hebben geholpen. Door hun uitleg kreeg ik een beter begrip van hoe ik data kon ophalen en gebruiken binnen de applicatie.
Als eerste heb ik ervoor gezorgd dat elke gebruiker een persoonlijke pagina krijgt. Dit heb ik gedaan door de user-id te koppelen aan de body. Hierdoor kon ik ervoor zorgen dat de juiste data aan de juiste gebruiker werd gekoppeld.
Vervolgens heb ik de afbeeldingen uit de database opgehaald en deze in een stack over elkaar heen geplaatst, zodat de swipe functionaliteit goed kon werken. Hierbij liep ik tegen een probleem aan: de afbeeldingen werden niet goed over elkaar heen weergegeven en kwamen soms verspreid op de pagina terecht. Dit bleek te komen door een verkeerde instelling van de z-index. Om dit op te lossen heb ik de waardes van de z-index aangepast tot dat het goed op de pagina pastte.
Daarnaast heb ik ervoor gezorgd dat swipes worden opgeslagen in de database, zodat er matches kunnen ontstaan tussen gebruikers. Een uitdaging hierbij was om goed te begrijpen hoe de communicatie tussen de frontend en de database werkt. In het begin vond ik het lastig om te zien hoe data precies werd doorgestuurd en opgeslagen. Door hiermee te oefenen en vragen te stellen aan mijn groepsgenoten, kreeg ik hier steeds meer inzicht in.
Wat ik deze week vooral heb geleerd, is hoe belangrijk samenwerking is bij technische onderdelen. Door hulp te vragen en uitleg te krijgen, kon ik sneller stappen maken. Daarnaast heb ik mijn kennis over het werken met databases, het ophalen en weergeven van data en het koppelen van gebruikersinformatie verder ontwikkeld.

Week 8

In deze week ben ik aan de slag gegaan met het verbeteren van de swipefunctionaliteit. Ik heb ervoor gezorgd dat dieren die al geswipet zijn, niet opnieuw terugkomen in de lijst. Dit was belangrijk voor de gebruikerservaring, omdat het anders verwarrend zou worden als dezelfde kaarten steeds opnieuw verschijnen.
Om dit te maken heb ik de geswipete dieren opgeslagen, zodat ik deze bij het opnieuw laden van de kaarten kon uitsluiten. In het begin vond ik het lastig om goed bij te houden welke dieren al geswipet waren en hoe ik deze effectief kon filteren uit de dataset. Door dit stap voor stap uit te werken en te testen, lukte het uiteindelijk om alleen nieuwe dieren te tonen.
Daarnaast heb ik een functie toegevoegd waarmee je de kaarten kunt omdraaien, zodat gebruikers extra informatie over de dieren kunnen bekijken. Voor deze functionaliteit heb ik gebruikgemaakt van code van Ceren, die dit in een eerder project al had ontwikkeld. Ik heb deze code bestudeerd en aangepast zodat het binnen ons project en design paste.
Ook hierbij liep ik tegen een uitdaging aan, namelijk het goed laten samenwerken van de flip-animatie met de swipefunctionaliteit. Soms zorgde het omdraaien van de kaart ervoor dat de swipe niet meer goed werkte, of andersom. Door te experimenteren en kleine aanpassingen te maken in de code, heb ik uiteindelijk een goede balans gevonden tussen beide functies. Zo heb ik ervoor gekozen dat je dubbel moet klikken om de kaart te laten draaien zodat dit niet in conflict komt met de swipe functie.
