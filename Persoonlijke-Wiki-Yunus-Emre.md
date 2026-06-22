Week 4

Deze week heb ik de opdrachten geprobeerd die we in de les hebben gekregen. Omdat ik de filterfunctie ga maken, heb ik eerst de ListJS opdrachten gedaan om te begrijpen hoe filteren werkt. Daarna heb ik een wireframe gemaakt om te zien hoe ik de filterpagina het beste kan maken. Het was toch eerst een prototype maar ik heb wel geprobeerd om vergelijkbare kleuren te gebruiken.

Week 5

Deze week kon ik helaas niet deelnemen aan de lessen omdat ik ziek was. Ik heb de docenten wel op Teams bericht gestuurd om ziek te melden en vertellen over mijn situatie. 

Week 6

Deze week heb ik geprobeerd de opdrachten van de vorige week in te halen, omdat ik door mijn ziekte weinig had kunnen doen. Ik heb me vooral gericht op keyframe animaties en hoe je die maakt. Als groep hebben we ook nagedacht over welke animatie het beste bij onze app zou passen. We besloten om op de matchingpagina een handgebaar te tonen als hint voor de swipefunctie. Daarnaast ben ik begonnen met de basis van het .ejs-bestand voor de filterpagina.

Week 7

Deze week heb ik hard gewerkt om de filterfunctie helemaal af te ronden. Ik had al een wireframe als basis, dus ik heb het bestaande .ejs bestand verder uitgewerkt en gestyled zodat het aansluit bij het ontwerp van de app. Ook heb ik de keyframe animatie die we eerder hadden bedacht uitgewerkt en klaargezet voor later gebruik.

Week 8

Dit was de week waarin ik het meest heb gedaan. Ik ben begonnen met het bouwen van de profielpagina. Het ontwerp heb ik eenvoudig gehouden, belangrijkste knoppen voor de gebruiker en in de rechterbovenhoek heb ik een instellingenknop toegevoegd, van waaruit gebruikers toegang hebben tot vier opties: profiel bewerken, een huisdier toevoegen, wachtwoord wijzigen en account verwijderen. De functies voor profiel bewerken, huisdier toevoegen en account verwijderen heb ik zelf gemaakt. De wachtwoordwijzigingsfunctie hebben we gecombineerd met de pagina die Ceren al had gebouwd.

Tijdens het bouwen van de profielpagina liep ik tegen een probleem aan met de sessie: na de registratie werd de gebruiker doorgestuurd naar de profielpagina, maar de sessie was op dat moment nog niet opgeslagen. Hierdoor kon de pagina de ingelogde gebruiker niet herkennen en werd er een foutmelding gegeven. De oplossing was om req.session.save() te gebruiken voor de redirect, zodat de sessiedata eerst volledig wordt opgeslagen voordat de gebruiker wordt doorgestuurd.

Daarnaast heb ik geprobeerd de filterfunctie samen te voegen met de matchingpagina van Vincent. Omdat de branches lastig te mergen waren, heb ik dit handmatig gedaan via git checkout. Eerst probeerde ik mijn branch naar die van hem over te zetten, maar omdat mijn branch complexer was, lukte dat niet goed. Uiteindelijk heb ik zijn branch handmatig naar mijn branch overgebracht. Dit kostte veel tijd, maar met behulp van Claude heb ik alles uiteindelijk in één branch samengevoegd.

Een ander probleem was dat de CSS van de twee pagina's met elkaar in conflict kwam. De matchingpagina van Vincent gebruikte andere stijlen dan mijn filterpagina, waardoor de kaarten en knoppen er verkeerd uitzagen na het samenvoegen. Ik heb de twee CSS-bestanden handmatig samengevoegd en daarbij ook de stijlvariabelen van onze huisstijl toegepast, zoals de root kleuren en em/rem eenheden. Ook hier heb ik hulp gevraagd aan Claude om te begrijpen welke stijlen met elkaar conflicteerden en hoe ik dat het beste kon oplossen.

Daarna heb ik de filteropties uitgebreid. Waar er eerst alleen filters waren op basis van het huisdier, heb ik ook filters toegevoegd op basis van de eigenaar, zoals stad, meetupfrequentie en voorkeur voor ontmoetingslocatie. Om dit mogelijk te maken moest de backend aangepast worden: de /api/pets endpoint haalde alleen data op uit de animals collectie, maar voor de ownerfilters was ook data uit de users collectie nodig. Dit heb ik opgelost met een MongoDB $lookup, waarmee je twee collecties aan elkaar kunt koppelen. Omdat ik hier zelf niet bekend mee was, heb ik dit ook met behulp van Claude uitgewerkt en zo beter begrepen hoe het werkt.

Daarnaast heb ik een resetknop toegevoegd waarmee alle filters in één keer gewist kunnen worden, en heb ik de live locatiefunctie dat Ceren al had gemaakt gekoppeld met de locatie icoontje en dit ook werkend gemaakt op de matchingpagina, zodat gebruikers hun locatie kunnen delen door op het locatie icoontje te klikken.

Ook heb ik de footer gemaakt als partial, zodat deze eenvoudig op alle pagina's kon worden ingesloten via een include. Dit zorgde voor consistentie in het ontwerp zonder dat ik de footer op elke pagina opnieuw hoefde te schrijven.

Tot slot heeft Ceren de laatste merge uitgevoerd om alles samen te brengen in de uiteindelijke branch.

HERKANSING

Voor de herkansing van mijn Project Tech heb ik mijn eigen onderdelen; Filtering en Profile Page klein beetje verbeterd. 

**Betere Structuur:** 
Ik heb mijn code schoner gemaakt door mijn onderdelen van js code in een andere bestand verplaatst, namelijk profileRoutes. Alle code voor het filteren, profiel bekijken, huisdieren toevoegen en verwijderen staat nu netjes hierin. Zo staat er alleen basisinstellingen in server.js en het blijft overzichtelijker.

**Profiel pagina en meerdere huisdieren:** 
Eerst kon een gebruiker maar één huisdier hebben in de database. Ik heb de database-queries aangepast met .find().toArray() zodat je nu een hele lijst met huisdieren kunt toevoegen en zien op je profiel.

Als je nu op "Edit Profile" klikt, kom je eerst op een nieuwe overzichtspagina. Hier kies je welk huisdier je wilt aanpassen, net zoals je een profiel kiest op Netflix.
Ik heb een veilige /delete-pet/:userId/:petId POST-route gebouwd. Ook heb ik een handige pop-up toegevoegd (confirm) in de frontend zodat je niet per ongeluk je huisdier verwijdert.

**Filters:**
Er was een fout in de database logica. De app zocht naar de stad in de animals collectie, maar steden staan opgeslagen bij de users. Ik heb de backend zo herschreven dat hij eerst de baasjes in die stad zoekt, en daarna pas hun huisdieren ophaalt.
Er was een andere probleem met de namen van const breeds in meerdere bestanden. Bij één bestand waren ze anders geschreven en daardoor kon de filter functie niet goed werken. Dat heb ik herschreven.

**JavaScript & CSS Opschonen:**
Ik heb losse bestanden zoals profile.js samengevoegd in één overzichtelijk bestand. Dubbele code voor de filter-chips is opgeruimd met een slimme herbruikbare functie