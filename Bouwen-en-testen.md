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

```CSS
.rating-form {
				display: flex;
				flex-direction: column;
			}
			.star + label {
				cursor: pointer;
				font-size: 3em;
				color: #66E5BF;
			}
			.star:checked + label {
				color: #000000;
			}
			input[type="radio"] {
				display: none;
			}
			.star + label:hover,
			.star + label:hover ~ label,
			.star:checked + label:hover,
			.star:checked + label:hover ~ label,
			.star + label:hover ~ .star:checked + label,
			.star + label:hover ~ .star:checked ~ label {
 	   		   color: #090a09; /* Kleur van de hover sterren */
			} 
		.star:checked + label,
		.star:checked ~ label {
 		color: #000000; /* Kleur van de geselecteerde sterren */
		}
```


## Component 2: Veelgestelde vragen
**Core Functionaliteit:** Toont een lijst van veelgestelde vragen die uitklappen om antwoorden te tonen wanneer erop geklikt wordt.

Laag 1: HTML
Gebruikt details en summary elementen om in- en uitklapbare vragen en antwoorden te creëren zonder JavaScript.

```HTML
<h1>Veelgestelde vragen</h1>
		<ul>
			<li>
				<details closed>
					<summary>Wat is frontend development?</summary>
						<p>Wat is frontend development?
						Een frontend developer ontwerpt en bouwt websites in HTML, CSS en JavaScript. Deze frontend talen leer je bij ons, je hebt dus geen voorkennis nodig.
						</p>
					</p>
				</details>
			</li>
			<li>
				<details closed>
					<summary>Moet ik al kunnen coderen?</summary>
					<p>
						Nee, je hebt helemaal geen voorkennis nodig om te beginnen aan deze opleiding, 
						we kunnen je alles leren! Als je wel al voorkennis hebt, is dat alleen maar goed, 
						dan kunnen we je helpen je skills te verbeteren en te verdiepen in de stof.
					</p>
				</details>
			</li>
			<li>
				<details closed>
					<summary>Wat is een Associate Degree?</summary>
					<p>
					Een Associate degree-opleiding is een tweejarige hbo-opleiding op niveau 5. Een Ad slaat een brug tussen het mbo-4 (niveau 4) en een hbo-bachelor (niveau 6).
					Met een Associate degree kies je voor een praktijkgerichte hbo-opleiding; je wordt opgeleid voor een beroep dat aansluit bij de praktijk. 
					In dit geval word je opgeleid tot ‘frontend designer/developer' of kortweg ‘frontender’. 
					Frontenders ontwerpen en maken interactieve, toegankelijke toepassingen voor het web. Frontenders werken binnen het gebied van software development, interactieontwerp en digitaal visueel ontwerp.
					Na afronding van deze tweejarige hbo-opleiding, krijg je een wettelijk erkend hbo-diploma met de graad Associate degree. 
					Met dit Ad-diploma kun je direct aan de slag in het werkveld of doorstromen naar de bacheloropleiding Communication and Multimedia Design (CMD).
					</p>
				</details>
			</li>
```

Laag 2: CSS
Daarna stijlde ik de <details> en <summary> elementen met CSS om ze visueel aantrekkelijker te maken. Ik voegde kleuren, padding, en border styling toe om het gemakkelijker te maken voor gebruikers om de vragen van de antwoorden te onderscheiden. Ik gebruikte ook CSS om aan te geven wanneer een vraag was geopend door de achtergrondkleur te wijzigen.

```CSS
<style>
		ul{
			list-style-type: none;
			& li{
				margin-bottom: 1rem;
				& details{
					border: 3px solid #6211cd;
					border-radius: 5px;
					padding: 1rem;
					background-color: #00ffd5;
					min-width: 10em;
					& summary{
						font-weight: bold;
						cursor: pointer;
					}
					& p{
						margin-top: 1rem;
					}
				}
			}
		}
		li details[open]{
			background-color: #6211cd;
			& summary{
				color: #00ffd5;
			}
			& p{
				color: #00ffd5;
			}
		}
		li:nth-child(2) details[open]{
			background-color:  hsl(153, 100%, 50%);
			& summary{
				color: #6211cd;
			}
			& p{
				color: #6211cd;
			}
		}
		li:nth-child(3) details[open]{
			background-color: #fff01b;
			& summary{
				color: #6211cd;
			}
			& p{
				color: hsl(244, 85%, 44%);
			}
		}
		</style>
```

## Component 3: Carrousel
**Core Functionaliteit:** Een horizontaal scrollbare lijst van items.

Laag 1: HTML
Voor de carrousel startte ik met een simpele lijst ul van items li, waarbij elk item een deel van de content bevatte die ik wilde tonen. Dit zorgde ervoor dat alle gebruikers door de content konden bladeren, zelfs zonder CSS of JavaScript.
```HTML
<section class="carrousel">
		<ul>
			<li>
				<blockquote>
					“Websites leren bouwen, én 
					praktijkervaring opdoen?”
				</blockquote>
			</li>
			<li>
				<blockquote>
					“FDND is de enige HBO-opleiding voor 
					Frontend Development in Nederland, in twee 
					jaar stomen wij jou klaar voor het werkveld”
				</blockquote>
			</li>
			<li>
				<blockquote>
					“In het studiomodel werken studenten onder 
					begeleiding van coaches en experts uit het vakgebied 
					aan praktijkgerichte opdrachten”
				</blockquote>
			</li>
			<li>
				<blockquote>
					“Bij FDND leer je websites bouwen en andere 
					belangrijke skills die jij in de praktijk toe kan passen”
				</blockquote>
			</li>
			<li>
				<blockquote>
					“Een Associate degree-opleiding is een tweejarige 
					hbo-opleiding op niveau 5”
				</blockquote>
			</li>
		</ul>
		<button>Vorige</button>
		<button>Volgende</button>
	</section>
```

Laag 2: CSS
Ik gebruikte CSS om een horizontale scroll layout te creëren voor de carrousel. Dit deed ik door display: flex; op de <ul> toe te passen en overflow-x: scroll; zodat gebruikers konden scrollen door de items. Ik zorgde ook voor styling zoals achtergrondkleuren en padding om elk item te onderscheiden en de leesbaarheid te verbeteren.

```CSS
ul{
				list-style-type: none;
				display: flex;
				overflow-x: scroll;
				& li{
					display: flex;
					justify-content: center;
					padding: 2em 5em;
					background-color: aquamarine;
					min-width: 100%;
					height: 20em;
					justify-content: center;
				}
				& li:nth-child(odd){
					background-color: hsl(268, 91%, 61%);
				}
				& blockquote{
					font-weight: 900;
				    font-style: italic;
					font-size: 2em;
					font-family: 'Open Sans', sans-serif;
					white-space: pre-line;
				}
			}
```

## Testing en Browsersupport
> can i use
<img width="1434" alt="Schermafbeelding 2024-04-02 om 03 28 19" src="https://github.com/Naddybs/progressive-enhancement/assets/144009698/05dfe199-370b-4b17-b599-c1c324712f88">

<img width="1431" alt="Schermafbeelding 2024-04-02 om 03 28 36" src="https://github.com/Naddybs/progressive-enhancement/assets/144009698/0c472a62-f956-48c8-b655-2b3f730cac2c">

<img width="1428" alt="Schermafbeelding 2024-04-02 om 03 29 28" src="https://github.com/Naddybs/progressive-enhancement/assets/144009698/127702f1-eb0d-4308-ae51-acb7489a31aa">

<img width="1434" alt="Schermafbeelding 2024-04-02 om 03 30 10" src="https://github.com/Naddybs/progressive-enhancement/assets/144009698/d2c9d98c-b3ce-42d6-8c9a-8a1aac652796">

<img width="1424" alt="Schermafbeelding 2024-04-02 om 03 31 14" src="https://github.com/Naddybs/progressive-enhancement/assets/144009698/4c0f3080-05a5-4e3d-b850-aee9ab21f25d">

### Browser support

**Veelgestelde vragen**
Op safari wordt mijn stijling niet geondersteund:

<img width="1440" alt="Schermafbeelding 2024-04-02 om 10 07 48" src="https://github.com/Naddybs/progressive-enhancement/assets/144009698/3cbdb4c4-1090-4184-8e4a-9823c9ca202d">

Op chrome wel..? interessant
<img width="1440" alt="Schermafbeelding 2024-04-02 om 10 08 02" src="https://github.com/Naddybs/progressive-enhancement/assets/144009698/96f3e6c0-a204-45a2-8cbc-3206b44faeee">

**Beoordeling**

Op beide browsers (safari en chrome) worden alle elementen ondersteund
<img width="1440" alt="Schermafbeelding 2024-04-02 om 10 09 51" src="https://github.com/Naddybs/progressive-enhancement/assets/144009698/3492a973-102b-4fe9-8e55-a6c9ad3457b6">

<img width="1440" alt="Schermafbeelding 2024-04-02 om 10 10 01" src="https://github.com/Naddybs/progressive-enhancement/assets/144009698/0796617b-36d7-4c30-ac77-740269ac1e8d">

**Carrousel**
Chrome ondersteunt wel alle elementen
Safari weer niet..
<img width="1440" alt="Schermafbeelding 2024-04-02 om 10 11 19" src="https://github.com/Naddybs/progressive-enhancement/assets/144009698/9198364b-8eef-4d1c-b8b9-dc740d9b2804">


Safari weer niet..

<img width="1440" alt="Schermafbeelding 2024-04-02 om 10 11 35" src="https://github.com/Naddybs/progressive-enhancement/assets/144009698/81df2bca-94c8-4d3b-8ab2-4476b7a2bbe7">





