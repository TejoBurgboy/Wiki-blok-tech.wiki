# Code Standards
## Zijn Code Standards
Code standaarden zijn regels waar je aan vasthoud bij het schrijven van je code. Bijvoorbeeld het indelen van je html, js en css.

## Css
Voor de css heb ik geprobeerd de BEM methode te gebruiken ik heb hier ook een [Onderzoekje](https://github.com/TejoBurgboy/Wiki-blok-tech/wiki/Bem-Methode/) na gedaan. Dit is te zien in de stijging van de forms.
```
form{
	max-width: 22em;
	margin: 0 auto;
	margin-bottom: 2em;
	border-radius: 5px;
	overflow: hidden;
	background: var(--forum-background);
	border: 2px solid var(--border-kleur);
}

.forum__header{
	font-weight: bold;
	margin-top: 1em;
}

.forum__content{
padding: 2em;
border: none;

}
```
Daarnaast voor de rest van de css gebruik ik persoon niet the nth of type i.p.v. daarvan gebruik ik het > teken voor het lokaliseren van een specifiek element
```
nav>ul {
	margin: 1em;
	justify-content: center;
	padding: 10px 0px;
	list-style-type: none;
	display: flex;
}

nav>ul>li>a {
	border-radius: 1ch;
	margin: 6px;
	padding: 8px;
	border: 2px solid var(--border-kleur);
	background-color: white;
	opacity: 0.6;
}
```

## Javascript
Voor javascript gebruikte ik voor dit blok es6. Dit betekent dat ik gebruik heb gemaakt van const en let in plaats van var. Daarnaast maak ik ook gebruik van error functions.
```
const gamekiezer = document.querySelector("#gamechoose");
const buttonInput = document.querySelector("button");
const games = ["Mario","Pokemon","Gta","Fifa","World of war craft", "Zelda", "Kirby","Super Smash", "Heardstone", "League of Legends", "mario", "pokemon","LOL", "WOWC", "minecraft", "Civ", "FM", "Football manager"];

let inputform = () => {
console.log(gamekiezer);
let gekozenGame = document.querySelector("input#gamechoose").value;
console.log(gekozenGame);
```

