# Progressive enhancement

## Wat is een progressive enhancement
Progressive enhancement is een onderdeel van website verbeteren wat al goed werkt. 
Bijvoorbeeld door een visuele aanduiding te geven als iets niet werkt.
Het is bij progressive enhancement dat de functie zonder progressive enhancement sowieso werkt. Dit is omdat sommige mensen liever hun javascript willen uitzetten op een browser of zij hebben een oudere versie die nieuwe features niet kan supporten.
Progressive enhancement moet aan de volgende code principes voldoen.
* De inhoud van een site moet te gebruiken zijn op alle web browsers
* De basis functies moeten te gebruiken zijn op alle web browsers
* Spaarzame, semantische opmaak bevat alle inhoud
* Verbeterde stijling wordt gedaan doormiddel buiten af gelinkte CSS
* Verbterd gedrag wordt gedaan door niet te herkennen javascript, die van buitenaf gelinkt is.
* De browser preferenties van een gebruiker worden gerespecteerd.

Progressive enhancement verbetert de gebruikers ervaring. Een voorbeeld van een progressive enhanchement is een roltrap. Als hij geen stroom heeft kan hij ook nog werken als een trap. Als de roltrap stroom heeft, zorgt dat ervoor dat mensen makkelijker naar boven komen.

Een voorbeeld van progressive enhancement kan simpel zijn zoals een bepaald font, het mooier maken van een formulier of een error state eraan toevoegen of het kan een extra functie zijn zoals voice input bij het zoeken op google of iets wil vertalen of google translate of dat een gebruiker datum kan invullen doormiddel van een pop up inplaats van door het in tekst in te vullen.

## Wat is een API
Een API (Aplication Programming Interface) is een manier om gegevens te verwisselen tussen applicaties. Een voorbeeld is hiervan is bijvoorbeeld het ophalen van het weer van weer site om het huidige weer te laten zien op je app of het ophalen van een tijd of datum voor speciale evenementen die aan een bepaalde tijd of datum gekoppeld zijn. Api,s worden voor allemaal dingen gebruikt bijvoorbeeld voor veel IoT producten zoals een slimme lamp die weet wanneer de zon ondergaat maar api,s zijn ook voor op het web te gebruiken. Er zijn 2 soorten web api,s Fetch/thirdparty api,s en ingebouwde web api,s de ingebouwde web api,s zijn web api,s die al in het web zijn gecodeerd zijn makkelijk te bereiken voorbeelden hiervan zijn een geolocation api, keyboard api, fullscreen api en dom (document object model). Third party/fetch api,s zijn api,s van andere websites waarvan je doormiddel van commands zoals een fetch informatie van die site naar jou code toe krijgen dit kan bijvoorbeeld informatie van alle pokemons zijn, een nummer van spotify of een lijst met alle games die bestaan.

## Ideeën voor Progressive enhancement voor mijn feature.
Mijn feature is inloggen en registreren voor een matching site om een nieuwe vriend te vinden op basis van je game interesses en ik ben op de volgende ideeën. Waar ik over na heb gedacht.
* Registreren doormiddel van voice.
* Het kiezen van games meer visueel te maken.
* Een melding geven of de applicatie de game kent of niet.

## Registreren doormiddel van voice
speech to text wordt gebruikt al door veel dingen zoals je mobiel, YouTube maar ook google. speech to text zorgt ervoor dat spraak wordt omgezet in tekst. Dit zou het inloggen makkelijker kunnen maken omdat spraak natuurlijker is, maar speech to text api kunnen vaak dingen fout/niet horen.

## Kiezen van Games visueler maken
Hierbij krijg je een lijst met checkboxes van mogelijke games waarbij dan doormiddel van progressieve enhanchement foto's bij daar foto's worden neergezet van de games. Het nadeel hieraan is dat het heel ingewikkeld is om foto's bij een checkboxes te coderen. Daarnaast zou een lange lijst met allemaal games voor een gebruiker is een enorm onhandig want dan moet hij lang erdoor heen scrollen om de juiste game te vinden. Een text veld neemt minder ruimte in.


## Game recognition
Voor dit onderdeel wil ik dat als de gebruiker registreert dat hij of zijn favoriete game kan kiezen. Dit doet de gebruiker door een game in te vullen in een tekst veld. Mijn idee voor progressive enhancement is dat doormiddel van een api de applicatie een game zou kunnen verifiëren of die game bestaat. Dit doe ik zodat het makkelijker is om mensen met elkaar te matchen. Hiervoor gebruik ik de [Rawg game api](https://rapidapi.com/category/Gaming). Het idee is dat de gebruiker dan de game invult en dan wordt gecheckt waarna wordt gecheckt of de game staat tussen een lijst van allemaal games.

## Gekozen progressieve enhancement
Ik heb gekozen om voor de Game recoginiction progressive enhancement te gaan omdat die het meeste nut heeft in op mijn site. Omdat de andere 2 niet inaccuraat zijn om gewoon veel ruimte innemen of gewoon niet helemaal goed nog werken. Terwijl deze makkelijk te gebruiken is en juist makkelijk te gebruiken is niet veel ruimte inneemt en iets extra's kan geven aan de site.

## Uitwerking
Het idee is dat er een button komt waarmee de gebruiker kan checken of de game die ze invoeren bestaat. De registreer button wordt doormiddel van javascript disabled als de registeer pagina geladen wordt.

```js
const gamekiezer = document.querySelector("#gamechoose");
const buttonInput = document.querySelector("button");
const submitBtn = document.getElementById("submit-btn");
const gameCheck = document.getElementById("game-check");
submitBtn.disabled = true;
submitBtn.classList.add("forum_button_disabeld")
```
![Registeren met een inactiefe registeer knop](https://i.ibb.co/mFS423K/Registeren-java-script-inactive.png)
<br>
Een screenshot van het registreer scherm als de register knop redeactiveert is.

Als de gebruiker een game invult gaat doormiddel van javascript gekeken worden in de rawg api of de game echt bestaat. Dit doet door te kijken of het ingevulde antwoord bij de gekozen game in de database van rawg api zit. Als dat het geval is wordt de registreer knop geactiveerd en krijgt de gebruiker een melding dat de game bestaat en kan de gebruiker de registratie voltooien. Als dat niet geval is blijft de registratie knop gedeactiveerd en krijgt de gebruiker een error dat de game niet gevonden is.

 ```js
 let inputform = () => {
	let gekozenGame = document.querySelector("input#gamechoose").value;
	fetch(
		`https://api.rawg.io/api/games/${gekozenGame
			//Deze code zorgt ervoor dat een spatie in een streepje wordt vervangen.
			.replace(/\s+/g, "-")
			//verandert de tekst in van de gekozen game in lowercase.
			.toLowerCase()}?key=cdc5e6a426f148f89089bd9f8c25dbe2`
	)
		.then((response) => response.json())

		.then((data) => {
			if (!data.detail) {
				//Activeert te registreet knop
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

Tot slot een addeventlistener zodat als je op de knop drukt de event wordt uitgevoerd. Als de knop waarmee wordt gecheckt of de game activeerd is ingedrukt wordt gaat het proces gestart worden.
```js
gameCheck.addEventListener("click", inputform);

```
![Registeer button is geactiveerd](https://i.ibb.co/7XbQk0V/Registeren-java-script-active.png)
<br>
Een screenshot van het registreer scherm als de register knop reactiveer is.
## Fallback
De Fallback is dat als de gebruiker geen javascript heeft de gebruiker dan niet kan checken of een game bestaat en dus niet de game hoeft te cheken om te registeren de registreer knop is namelijk meteen al actief als de gebruiker wil registeren.
![Registeren zonder javascript](https://i.ibb.co/QjPr3mJ/no-javascript-active.png)
<br>
Een screenshot van het registreer scherm als er geen javascript is.


## Bronnen
* [Uitleg over Progressive enhanchment](https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/)
* [Meer uitleg over Progressive enhancement](https://web.dev/progressively-enhance-your-pwa/)
* [Wat is Progressive enhancement](https://www.freecodecamp.org/news/what-is-progressive-enhancement-and-why-it-matters-e80c7aaf834a/)
* [Uitleg over Api,s](https://developer.mozilla.org/en-US/docs/Glossary/API)