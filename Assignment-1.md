## bruteForceA.py

Dit algoritme is simpelweg een brute force algoritme. Alle mogelijke volgordes worden afgegaan en de hoogst gevonden score wordt steeds opgeslagen totdat er een hoger aantal pakketten is gevonden.

Voordelen:
* Het meest optimale antwoord wordt ooit gevonden.

Nadelen:
* De hele state space doorrekenen duurt ontzettend lang.

## randomA.py

Er wordt gebruikt gemaakt van een random verdeling. Er wordt een willekeurige volgorde gegenereerd van het aantal parcels, en deze wordt over de spacecrafts verdeeld. De gegenereerde volgorde wordt toegevoegd aan iedere mogelijke volgorde van spacecrafts voordat er een nieuwe willekeurige volgorde parcels wordt gegenereerd. 

Voordelen:
* het algoritme vindt sneller een hoger antwoord dan het brute force algoritme.

Nadelen:
* Het is mogelijk dat het optimale antwoord nooit/na hele lange tijd pas wordt gevonden.
* Er is geen garantie het hoogste antwoord dat het algoritme vindt na x aantal iteraties het optimale antwoord is. 


## randomLogicA.py

Dit algoritme is een uitbreiding op het random algoritme. In plaats van opnieuw te beginnen na elke random lijst met parcels afgewerkt te hebben gaat dit algoritme door met rekenen. De  minst "goed" gevulde schepen (de schepen met een scheve verdeling) worden leeggemaakt en de parcels uit deze schepen worden terug in de pool met nog niet gevulde parcels gestopt. Vervolgens worden deze schepen weer een x aantal keer random gevuld met de beschikbare parcels. 

Voordelen:
* Vindt (over het algemeen) sneller hoge antwoorden dan Random.

Nadelen:
* Geen garantie dat het hoogst mogelijke antwoord gevonden is.
* Als het algoritme doorrekent op de 1e random rotatie is het niet per definitie mogelijk dat er een beter antwoord uit kan komen, waardoor het algoritme mogelijk nutteloos aan het rekenen is.

## vectorBasedA.py

## hillClimber.py

## SolutionA.py