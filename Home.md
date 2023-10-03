# **analyseren**
Ik heb de les gevolgd over CSS normal flow, grid en flexbox. Daarna heb de opdracht erbij gepakt op Github, de instructies gelezen en de deeltaak geforkt naar mijn eigen repository.
<img width="545" alt="Scherm­afbeelding 2023-10-03 om 20 57 02" src="https://github.com/wingsvn/layout-in-css/assets/144009709/90fff8b4-a019-4baa-b679-842973c6c8cf">
Ik heb nog even naar de powerpoint slides van de les gekeken en de toegevoegde artikelen/bronnen globaal doorgenomen. En hoewel ik de opdracht begreep wat de bedoeling was van de opdracht, wist ik toch niet zo goed hoe of waar ik moest beginnen.

# **ontwerpen**
Ik had de eerste layout nagetekend, maar wist verder nog steeds niet hoe ik verder moest. Ik heb mijn klasgenoot gevraagd hoe zij dit heeft aangepakt en bij haar meegekeken met de eerste CSS layout oefening. Ik heb hierna gelijk een beter beeld gekregen bij hoe ik de opdracht moet uitwerken en zowel hoe de code als de breakdownschets moet.
Hieronder zie je de breakdownschetsen van de 9 basic lay-out oefeningen.



Ik ben begonnen met het benoemen van de elementen in mijn "basic lay-out 1" schets. Vervolgens heb ik grid-lijnen in "basic lay-out 1" ingetekend, hiermee verdeel ik mijn schets in kolommen en rijen. Vervolgens ben ik verder gegaan met bouwen
Na de eerste ging het schetsen van de rest van de "basic lay-out's" een stuk gemakkelijker.

<img width="501" alt="image" src="https://github.com/wingsvn/layout-in-css/assets/144009709/ab360efe-11bf-4df8-b279-376a1223420a">
<img width="445" alt="image" src="https://github.com/wingsvn/layout-in-css/assets/144009709/8362aa59-923a-4cac-a473-5961f6e84e82">
<img width="430" alt="image" src="https://github.com/wingsvn/layout-in-css/assets/144009709/a0b3f513-f99b-42c6-adb3-b95417a3e6cc">


# **bouwen**
Doordat ik mijn schetsen had verdeeld in kolommen en rijen, heb ik een goed beeld gekregen van de vlakverdeling van de layouts. Deze vlakverdeling heb ik kunnen toepassen in mijn code via "grid-template-areas", "grid-template-columns" en "grid-template-rows".

"display:grid": hiermee geef ik aan dat de grid toegepast moet worden op de desbetreffende elementen.
"grid-template-areas": hiermee geef ik steeds aan hoeveel rijen en kolommen er zijn en met welke elementen ik deze heb ingedeeld.

"grid-template-columns en -rows": hiermee geef ik aan hoe breed of hoe lang elke kolom of rij moet zijn ten opzichte van elkaar.

"gap": hiermee geef ik aan hoeveel ruimte er moet zitten tussen de kolommen en rijen.

"padding": hiermee geef ik aan hoeveel ruimte er om de elementen moet komen.

"grid-area" hiermee geef ik aan waar elke element staat in de lay-out.

example: basics lay-out 3

<img width="375" alt="image" src="https://github.com/wingsvn/layout-in-css/assets/144009709/c1405136-8d7e-4c15-be3f-6b103a31a6d4">
De grid van "basic lay-out 3" ziet er als volgt uit: 2 kolommen en 3 rijen. Deze vlakverdeling kun je terug vinden in de code "grid-template-areas.
Omdat de 2 kolommen een gelijke breedte hebben, heb ik ze beiden 1fr 1fr gegeven, zo wordt de kolombreedte van de kolommen gelijk verdeeld over de ruimte.
Omdat de rij van het element "main" een groot deel van de lengte van de hele ruimte inneemt in vergelijking tot de andere elementen, heb ik dit 5fr gegeven. De rij van het element "footer" is weer ongeveer 5x zo klein als "main", dus heb ik dit 1fr gegeven. Hetzelfde geldt voor de laatste rij "header" en "nav".

Nadat ik er 2 had gedaan, ging de rest ook prima. Aan de advanced lay-outs ben ik niet toegekomen, daar begon ik ook weer een beetje vast te lopen.

# **integreren**
Ik heb mijn code live gezet door te pushen naar Github.

# **testen**
Tussendoor bij de basic lay-out oefeningen test ik altijd even of de lay-out er uit ziet zoals ik hem moet hebben. Af en toe moet ik dan nog wat aanpassen aan bijv. de waardes. Maar na een paar aanpassingen, is alles eruit gekomen zoals het bedoeld is.
