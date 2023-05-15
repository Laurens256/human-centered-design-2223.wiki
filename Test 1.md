## Voorbereiding

Deze eerste test is al best snel nadat we de opdracht hebben gekregen. Omdat het me toch handig leek om ten minste iets met Petra te testen, heb ik een kleine test gemaakt voor het navigeren van een aantal HTML input elementen. Deze test is niet heel uitgebreid maar geeft me hopelijk wel een beter beeld van hoe Petra met een computer omgaat.

Tijdens het testen ga ik goed letten op mogelijke frustraties of juist pluspunten die Petra ervaart tijdens het gebruiken van de site. Deze punten kan ik dan weer meenemen in de volgende iteratie van mijn project.

<!-- todo: plaatje -->

## Bevindingen

Na het [eerste interview](./interview.md) heb ik de kleine test afgenomen met Petra om te kijken welke manier van het selecteren van kledingstukken het beste werkt. De HTML elementen die ik hiervoor gebruikt heb zijn een `<input type="radio">` en een `<select>`.

Het selecteren met het `<select>` element ging meteen al best moeizaam omdat Petra meteen op tab drukte om naar het volgende kledingstuk te gaan. Hierdoor werd niet het volgende kledingstuk maar de volgende categorie geselecteerd omdat een `<select>` element met de pijltjes toesten bediend moet worden.

Het selecteren met het `<input type="radio">` element ging een stukje beter. Hier werkte het tabben door de kledingstukken wel, maar niet helemaal regelmatig. Meestal werd er door de tab toets wel een volgend kledingstuk gekozen maar soms werd er een volgende categorie gekozen. In verdere iteraties zou ik hier zelf nog meer op kunnen testen, of bijvoorbeeld anders HTML elementen gebruiken voor het selecteren van kledingstukken.

## Conclusie

Voor het uitwerken van mijn eerste concept, zal ik nog goed onderzoek moeten doen naar de meest screenreader vriendelijke manier van het selecteren van kledingstukken. Het `<select>` element is in ieder geval geen goede optie omdat deze niet goed werkt met de tab toets. Het `<input type="radio">` element werkt wel goed met de tab toets maar is niet altijd even consistent. Ik zal dus nog verder moeten onderzoeken welke HTML elementen ik het beste kan gebruiken voor het selecteren van kledingstukken.