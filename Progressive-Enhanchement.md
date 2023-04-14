# Progressive enhancement

## Wat is een progressive enhancement
Progressive enhancement is een functie/onderdeel van een website verbeteren die al goed werkt.
Het idee van een progressive enhancement is dat zonder de progresive enhancement alles nog steeds werkt alleen minder efficient, 
bijvoorbeeld door een visuele aanduiding te geven als iets niet werkt. Progressive enhancement verbetert de gebruikers ervaring. Een voorbeeld van een progressive enhanchement is een roltrap. Als hij geen stroom heeft kan hij ook nog werken als een trap. Als de roltrap stroom heeft, zorgt dat ervoor dat mensen makkelijker naar boven komen.

Progressive enhancement wordt gebruikt omdat sommige mensen liever hun javascript willen uitzetten op een browser of zij hebben een oudere versie die nieuwe features nog niet kan ondersteunen, die mensen willen ook nog gewoon websites bezoeken daarom zou iedere site al moeten werken.

Progressive enhancement moet aan de volgende code principes voldoen
* De inhoud van een site moet te gebruiken zijn op alle web browsers.
* De basis functies moeten te gebruiken zijn op alle web browsers.
* Spaarzame, semantische opmaak bevat alle inhoud.
* Verbeterde styling wordt gedaan doormiddel van buiten af gelinkte CSS.
* Verbeterd gedrag wordt gedaan door niet te herkennen javascript, die van buitenaf gelinkt is.
* De browser preferenties van een gebruiker worden gerespecteerd.



Een voorbeeld van progressive enhancement kan simpel zijn zoals een bepaald font, het mooier maken van een formulier of een error state eraan toevoegen of het kan een extra functie zijn zoals voice input bij het zoeken op google of iets wil vertalen via google translate of dat een gebruiker een datum kan invullen doormiddel van een pop up inplaats van door het in tekst in te vullen.

## Wat is een API
Een API (Aplication Programming Interface) is een manier om gegevens te verwisselen tussen applicaties. Een voorbeeld hiervan is het ophalen van het weer van een weersite om het huidige weer te laten zien op je applicatie of het ophalen van een tijd of datum voor speciale evenementen die aan een bepaalde tijd of datum gekoppeld zijn. APIs worden voor allemaal dingen gebruikt bijvoorbeeld voor veel IoT producten zoals een slimme lamp die weet wanneer de zon ondergaat maar APIs zijn ook voor websites kan gebruiken. Er zijn twee soorten APIs voor websites Fetch/thirdparty APIs en ingebouwde web APIs. De ingebouwde web APIs zijn APIs die al in het web zijn gecodeerd en zijn makkelijk te bereiken voorbeelden hiervan zijn de geolocation API, keyboard API, fullscreen API en DOM (document object model). Thirdparty/fetch APIs zijn APIs van andere websites waarvan je doormiddel van commands zoals een fetch informatie van die site naar jou code toe kan krijgen, dit kan bijvoorbeeld informatie van alle pokemons zijn, een nummer van spotify of een lijst met alle games die bestaan.

## Ideeën voor progressive enhancement voor mijn feature.
Mijn feature is inloggen en registreren voor een matching site om een nieuwe vriend te vinden op basis van je game interesses en ik ben op de volgende ideeën gekomen.
* Registreren/inloggen doormiddel van voice.
* Het kiezen van games visueler te maken.
* Een melding geven of de applicatie de game kent of niet.

## Registreren doormiddel van voice
speech to text wordt gebruikt al door vele aplicaties zoals je mobiel, YouTube maar ook Google. Speech to text zorgt ervoor dat spraak wordt omgezet in tekst. Dit zou het inloggen makkelijker kunnen maken omdat spraak natuurlijker is maar speech to text API kunnen vaak dingen fout/niet horen. Een voorbeeld van een speech to text API is de [Assembly api](https://www.assemblyai.com/?utm_source=google&utm_medium=cpc&utm_campaign=speech_to_text_api&utm_term=best%20speech%20to%20text%20api&gclid=CjwKCAjw8-OhBhB5EiwADyoY1TCxfGV4gtg-xQJrc3NQ6L0JEYoay9z3zCra431CAKhugC-PTzGQMhoCmsQQAvD_BwE)

## Kiezen van Games visueler maken
Hierbij krijg je een lijst met checkboxes van mogelijke games waarbij dan doormiddel van progressieve enhanchement foto's van de game worden neergezet. Het nadeel hiervan is dat het heel ingewikkeld is om foto's bij een checkboxes te coderen. Daarnaast zou een lange lijst met allemaal games voor een gebruiker is een enorm onhandig zijn want het kost veel tijd om erdoor heen scrollen om de juiste game te vinden. Een text veld neemt minder ruimte in. Hier is een manier om doormiddel van javascript [tekst te veranderen in een afbeelding](https://gist.github.com/tanaikech/f84831455dea5c394e48caaee0058b26)

## Game recognition
Een onderdeel van mijn site is dat als de gebruiker registreert hij zijn favoriete game kan invullen. Dat doet de gebruiker door een game in te vullen in een tekst veld. Mijn idee voor progressive enhancement is dat doormiddel van een API in de applicatie een game zou kunnen verifiëren. Dit doe ik zodat het makkelijker is om mensen met elkaar te matchen. Hiervoor gebruik ik de [Rawg game API](https://rapidapi.com/category/Gaming). Het idee is dat de gebruiker dan de naam van de game invult waarna wordt gecheckt of de game staat tussen een lijst van allemaal games.

## Gekozen progressive enhancement
Ik heb gekozen om voor de Game recoginiction progressive enhancement te gaan omdat die het meeste nut heeft voor mijn site, omdat de andere twee er gewoon niet bij passen veel ruimte innemen of  werken niet goed/efficient/inacuraat. Terwijl deze juist makkelijk te gebruiken is en niet veel ruimte inneemt maar wel iets extra's kan geven aan de site.

## Uitwerking
Het idee is dat er een button komt waarmee de gebruiker kan checken of de game die ze invoeren bestaat. De registreer button wordt doormiddel van javascript disabled als de registeer pagina geladen wordt.

```js
const gamekiezer = document.querySelector("#gamechoose");
const buttonInput = document.querySelector("button");
const submitBtn = document.getElementById("submit-btn");
const gameCheck = document.getElementById("game-check");
submitBtn.disabled = true;
submitBtn.classList.add("forum_button_disabeld")
gameCheck.classList.remove("forum_button_disabeld");
```
![Registeren met een inactiefe registeer knop](https://i.ibb.co/mFS423K/Registeren-java-script-inactive.png)
<br>
Een screenshot van het registreer scherm als de register knop redeactiveert is.

Als de gebruiker een game invult, gaat doormiddel van javascript gekeken worden in de Rawg API of de game echt bestaat. Dit worst gedaan door te kijken of het ingevulde antwoord bij de gekozen game in de database van Rawg API zit. Als dat het geval is wordt de registreer knop geactiveerd en krijgt de gebruiker een melding dat de game bestaat en kan de gebruiker de registratie voltooien. Als dat niet geval is, blijft de registratie knop gedeactiveerd en krijgt de gebruiker een error dat de game niet gevonden is.

 ```js
 let inputform = () => {
	let gekozenGame = document.querySelector("input#gamechoose").value;
	fetch(
		`https://api.rawg.io/api/games/${gekozenGame
			.replace(/\s+/g, "-")
			.toLowerCase()}?key="hier zet je api key neer"`
	)
		.then((response) => response.json())

		.then((data) => {
			if (!data.detail) {
				submitBtn.disabled = false;
				submitBtn.classList.remove("forum_button_disabeld")
				alert("Dit is een bestaande game");
			} else {
				alert("Sorry we hebben deze game niet kunnen vinden probeer opnieuw");
			}
		})
		.catch((err) => console.error(err),);
};
```
![Game niet herkent](https://i.ibb.co/2Zd1GX7/error-geen-game.png)
<br>
Een screenshot van het bericht dat verschijnt als de game niet herkent wordt.
<br>
<br>
![Game herkent](https://i.ibb.co/mcX8QY1/error-game.png)
<br>
Een screenshot van het bericht dat verschijnt als de game wel herkent wordt.

Tot slot een addeventlistener zodat als je op de knop drukt de event wordt uitgevoerd. Als de knop waarmee wordt gecheckt of de game activeerd is, ingedrukt wordt, gaat het proces gestart worden.
```js
gameCheck.addEventListener("click", inputform);

```
![Registeer button is geactiveerd](https://i.ibb.co/7XbQk0V/Registeren-java-script-active.png)
<br>
Een screenshot van het registreer scherm als de register knop reactiveer is.
## Fallback
De Fallback is dat als de gebruiker geen werkend javascript heeft. De gebruiker dan niet kan checken of een game bestaat en dus niet de game hoeft te cheken om te kunnen registeren. De registreer knop is dan al meteen actief als de gebruiker wil registeren. Omdat de gebruiker niet kan checken of de game bestaat wordt de verifieer knop automatisch disabled zodat de gebruiker niet die knop gaat gebruiken en dan ziet dat er niks gebeurd wat verwarring kan veroorzaken. 
![Registeren zonder javascript](https://i.ibb.co/QjPr3mJ/no-javascript-active.png)
<br>
Een screenshot van het registreer scherm als er geen (werkend) javascript is.


## Bronnen
* [Uitleg over progressive enhanchment](https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/)
* [Meer uitleg over progressive enhancement](https://web.dev/progressively-enhance-your-pwa/)
* [Wat is progressive enhancement](https://www.freecodecamp.org/news/what-is-progressive-enhancement-and-why-it-matters-e80c7aaf834a/)
* [Uitleg over Apis](https://developer.mozilla.org/en-US/docs/Glossary/API)