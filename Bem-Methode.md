# Bem Methode

## Wat is de Methode
Tijdens het groeps project voor blok-tech heb ik kennis gemaakt met de bem methode voor het ordenen van de css.
Ik heb daarom besloten om voor mijn individuele project het ook te gaan gebruiken en er research na te doen omdat ik denk dat ik het later kan nodig hebben.
De bem methode is een bepaalde manier van ordenen van de stylesheet (css). 
Organisatie bij je stylesheet is erg handig als je grote projecten heb waarin je heel veel css voor moet schrijven.

## Hoe werkt Bem
Bem maakt gebruik van classes die je een element in html geeft.
De classes worden op een speciafieke manier opgebouwt.
Met als eerste iets vrij makkelijk herkenbaar wat later steeds speciafieker word.
Een voorbeeld hiervan is een form.

```
        <form action="/login" method="post" class="login--forum">
        <legend class="login--forum-header">Log in</legend>
        <fieldset class="login--forum-content">
            <label for="name">Vul hier je naam in </label>
            <input class="login--forum-input" type="name" id="name" name="name" required>
            <label for="password"> Vul hier je wachtwoord in </label>
            <input class="login--forum-input" type="password" id="wachtwoord" name="wachtwoord" required>
            <button class="login--forum-button" type="submit">Log in</button>
        </fieldset>
    </form>
```
Je ziet hier dat de standaard is login--forum maar het wordt per lagere stap steeds specifieker.
Bijvoorbeeld de input velden worden login--forum-input. Hiermee kan je de input van het login forum makkelijker vinden.

## Bronnen
* [De officiële site van Bem](https://www.youtube.com/watch?v=IXVmc4WITckg)
