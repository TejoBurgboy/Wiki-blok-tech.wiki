# Java script from Es5 to Es6

## Intro
Voor dit project heb ik geleerd om javascript in Es5 te schrijven. Es5 is een variant van de javascript code taal uit 2009, maar het schrijven van code verandert want in 2015 kwam Es6 uit de geupdate versie ervan. Hier ga ik een paar belangrijke verschillen tussen Es5 en Es6 uitleggen.

## verschilen

Es5
<ul>
<li>
Uitgebracht in 2009
</li>
<li>
Datatypes zijn string, boolean, number,null en undefined
</li>
<li>
Object manipulatie is trager
</li>
<li>
Lagere prestaties dan Es6
</li>
</ul>
Es6
<ul>
<li>
Uitgebracht in 2015
</li>
<li>
Extra datatypes
</li>
<li>
Object manipulatie is sneller
</li>
<li>
Hogere prestatie dan Es5
</li>
</ul>

## Var, let en const
In Es5 was ik gewend om met var te werken terwijl in Es6 wordt var gesplitst in const en let. Bij const kan de waarde niet veranderen en blijft die constant terwijl bij let kan een waarde later verandert worden.

```
var randomerTekst = Math.random() * 2;

const randomerTekst = Math.random() * 2;

let randomerTekst = Math.random() * 2;

```
## Functions 
Die functies zijn ook veranderd van Es5 naar Es6. Want in Es 5 schreef je een functie zo.
```
function bestfunction(){
        if (randomerTekst >= 1) {
        gameTekstTwo.textContent = "De tegenstander heeft gekozen voor het grass type Turtwig.";
    }
    else {
        gameTekstTwo.textContent = "Het gras is nog niet zo groen want de tegenstander Turtwig heeft er zin in.";
    };
    }
```
 In Es6 wordt er gebruik gemaakt van arrow functions
 ```
const bestfunction = () =>{
        if (randomerTekst >= 1) {
        gameTekstTwo.textContent = "De tegenstander heeft gekozen voor het grass type Turtwig.";
    }
    else {
        gameTekstTwo.textContent = "Het gras is nog niet zo groen want de tegenstander Turtwig heeft er zin in.";
    };
    }
```

## Bronnen
* [Es5 vs Es6](https://www.geeksforgeeks.org/difference-between-es5-and-es6/)
