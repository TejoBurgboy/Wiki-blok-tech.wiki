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
Daarnaast voor de rest van de css gebruik ik persoon niet the nth of type ipv daarvan gebruik ik het > teken voor het lokaliseren van een specifiek element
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
