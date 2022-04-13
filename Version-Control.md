# Version Control git

## Wat is version control?
version control is een systeem die wijzingen bijhoudt aan files of bestanden. Hij houdt dus de geschiedenis bij van oudere versies van je code. Ook kan het ervoor zorgen dat je oude versies van de code kan terug halen stel je verwijderd iets. Daarnaast kan je ook version control gebruiken om te kijken waar een wanneer je iets verandert heb in het verleden.

## Hoe kan je de version control in de gaten houden
Er zijn 2 manieren om de version control in de gaten te houden. De een is een extensie van git op visual studio code en de ander is op github zelf. Beiden laten zien wie en de wijzigingen gemaakt zijn maar beide hebben we verschillen.

### Github
Als je de wijzingen op github wil zien ga je bij de repo drukken op commits.

#### voordelen
* Je kan zien waar de wijzigingen gemaakt zijn.
* Je kan de exacte wijzigingen zien.
* Bij een goed gebruik van commits kan de gebruiker makkelijk zien wat er gebeurde.

#### Nadelen
* Je kan maar kijken in 1 branche per keer.

### Git graph
Als je de wijzingen op visual studio code wil zien moet je de [De git graph](https://code.visualstudio.com/docs/editor/versioncontrol) downloaden.

#### voordelen
* Je kan de wijzigingen op branches gemaakt zijn.
* Je kan zien wie de wijzigingen gemaakt heeft.
* je kan zien welke bestanden zijn bewerkt en hoeveel.

#### nadelen
* Je kan niet de exacte wijzigingen zien.

## Beste manier van version control
Ik ga beide gebruiken. De git graph is heel makkelijk als je wil checken in welke branches en wijzigingen gemaakt zijn en hoeveel en gemaakt zijn. Terwijl als je op github kijkt dan kan je beter zien wat er precies gewijzigt is.

## Commits
Als je een versie verstuurt doe je dat doormiddel van een commit.
een commit is een van de 3 stappen bij het versturen van je code.
Hieronder staan al die 3 stappen.
```
git add -A
git commit -M "vertel-wat-je-gedaan-heb"
git push
```
Met name de commits zijn heel handig bij in dit proces aangezien je daar kan laten zien welke wijzigingen je gemaakt heb. Dit is ook heel handig voor als je in de geschidenis wil kijken wat je gedaan heb of als je in een groep zit en wil kijken wat de andere gedaan hebben.



## Bronnen
* [Uitleg version control](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control)