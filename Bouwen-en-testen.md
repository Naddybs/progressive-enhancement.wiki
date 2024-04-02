Ik ga stapsgewijs uitleggen hoe ik 3 componenten heb gemaakt met behulp van de principes van progressive enhancement. Voor elke component begon ik met het bouwen van een basis met HTML, zodat de core functionaliteit toegankelijk is voor iedereen, ongeacht hun apparaat of browser. Vervolgens voegde ik stijlen toe met CSS om de visuele presentatie te verbeteren.

## Component 1: Sterrenbeoordeling
> content layer
**Core functionaliteit:** Gebruikers zijn in staat om een beoordeling te geven van 1 tot 5 sterren.

### Contentlayer: basis HTML (core functionaliteit)
Ik ben begonnen met het maken van een basisstructuur in de HTML. Dit omvatte het maken van enkele radio buttons voor elke ster in de beoordeling. Elke radio button heb ik een unieke ID gegeven en een een gemeenschappelijke class om ze te groeperen. dit heeft ervoor gezorgd dat gebruikers een beoordeling konden selecteren, zonder css of javascript.

```HTML
<form method="post" class="rating-form">
			<label for="star-rating"> Jouw beoordeling:</label>
				<div class="star-rating">
			 		 <input id="star1" name="rating" type="radio" value="1" class="star"/>
			 		 <label for="star1" class="star">&#9734;</label>

					 <input id="star2" name="rating" type="radio" value="2" class="star"/>
			  		 <label for="star2" class="star">&#9734;</label>

			 		 <input id="star3" name="rating" type="radio" value="3" class="star"/>
			 		 <label for="star3" class="star">&#9734;</label>

			  		 <input id="star4" name="rating" type="radio" value="4" class="star"/>
			 		 <label for="star4" class="star">&#9734;</label>

			 		 <input id="star5" name="rating" type="radio" value="5" class="star"/>
			 		 <label for="star5" class="star">&#9734;</label>
			</div>
		</form>
```



### Presentatie Layer 2: CSS
Vervolgens heb ik CSS toegevoegd om de radio buttons te verbergen en labels te gebruiken om visuele sterren weer te geven. Ik gebruikte de pseudo class ':hover;' om interactieve effecten toe te voegen, zodat sterren zouden veranderen van kleur wanneer eroverheen gehoverd werd. Ik gebruikte ook ':checked' om de geselecteerde ster en alle sterren ervoor een andere kleur te geven, wat een visuele feedback aan de gebruiker gaf over hun huidige beoordeling.

<img width="1434" alt="Schermafbeelding 2024-04-02 om 03 30 10" src="https://github.com/Naddybs/progressive-enhancement/assets/144009698/28fbc628-78e7-480c-8f0b-c127bbcf681c">

## Component 2: Veelgestelde vragen
**Core Functionaliteit:** Toont een lijst van veelgestelde vragen die uitklappen om antwoorden te tonen wanneer erop geklikt wordt.

Laag 1: HTML
Gebruikt details en summary elementen om in- en uitklapbare vragen en antwoorden te creëren zonder JavaScript.

Laag 2: CSSIk
Ik heb vervolgens css stijlen toegevoegd voor de FAQ items, zoals achtergrondkleuren en tekststijlen, om ze visueel mooier te maken.

CSS voor Stijl: Daarna stijlde ik de <details> en <summary> elementen met CSS om ze visueel aantrekkelijker te maken. Ik voegde kleuren, padding, en border styling toe om het gemakkelijker te maken voor gebruikers om de vragen van de antwoorden te onderscheiden. Ik gebruikte ook CSS om aan te geven wanneer een vraag was geopend door de achtergrondkleur te wijzigen.

## Component 3: Carrousel
**Core Functionaliteit:** Een horizontaal scrollbare lijst van items.

Laag 1: HTML
Voor de carrousel startte ik met een simpele lijst ul van items li, waarbij elk item een deel van de content bevatte die ik wilde tonen. Dit zorgde ervoor dat alle gebruikers door de content konden bladeren, zelfs zonder CSS of JavaScript.

Laag 2: CSS
Ik gebruikte CSS om een horizontale scroll layout te creëren voor de carrousel. Dit deed ik door display: flex; op de <ul> toe te passen en overflow-x: scroll; zodat gebruikers konden scrollen door de items. Ik zorgde ook voor styling zoals achtergrondkleuren en padding om elk item te onderscheiden en de leesbaarheid te verbeteren.


