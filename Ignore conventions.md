Ignore conventions is het principe dat we als ontwikkelaars niet blindelings moeten geloven in standaard conventies. Hoewel deze conventies (meestal) voor een gemiddelde gebruiker het beste zijn, zijn ze niet altijd het beste voor iedereen. Door deze conventies te negeren en met een open mind te kijken naar nieuwe ideeën, kunnen we een product ontwikkelen wat het beste voor een persoon werkt.

## Bevindingen

Veel standaard conventies op het web zijn in theorie toegspitst op toegankelijkheid. Na zelf veel te testen, ben ik erachter gekomen dat deze conventies in realiteit niet altijd goed werken of soms echt gewoon bagger zijn. Een voorbeeld hiervan is het html element: `<input type="radio">`. Dit element is ervoor bedoeld om een keuze te maken uit meerdere opties. In de praktijk werkt dit element echter niet goed / consistent met de tab toets.

Een ander probleem waar ik tegenaan liep was dat teksten niet altijd werden voorgelezen door Petra's screenreader. Dit kwam omdat Petra door de elementen heen tabbed waardoor alleen interactieve elementen worden voorgelezen.

## Toegepast in mijn project

Om bovenstaande observaties in mijn project te verwerken heb ik het volgende gedaan:
- Conventionele HTML form elementen zijn vervangen door `<a href="#">` elementen.
- `<fieldset>` tags worden gebruikt zonder form elementen zodat de `<legend>` tag gebruikt kan worden.
- Half conventioneel: het `aria-live` attribuut wordt gebruikt om Petra's screenreader dynamisch met Javascript tekst te laten oplezen.


Via [Vasilis van Gemert Ignore conventions](https://exclusive-design.vasilis.nl/flipping-things/#beconsistent→ignoreconventions)
