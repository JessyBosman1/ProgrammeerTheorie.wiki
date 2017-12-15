**Momenteel zijn we deze algoritmen nog aan schrijven, natuurlijk zijn ze maandag af, maar we willen graag laten weten wat we nog gaan experimenteren**

# Experimentatie D
Bij D hebben we eerst een random algoritme gescreven, om te kijken hoe de kosten vallen als de schepen random ingedeeld worden. Daarna hebben wij de hillclimber aangepast dat deze optimaler runt voor vraag D, aangezien wij dachten dat dit een betere oplossing kan geven. 
Momenteel komt de hillclimber het goedkoopst uit:
* Random: 34562143500 dollar met 11 keer vliegen
* HillClimber: 23456234500 met 8 keer vliegen

**Echter willen we de hillclimber nog optimaliseren**

# Experimentatie E
Bij E dachten wij: _wat nou als het het goedkoopste/meestoptimaal vulbare spacecraft alleen maar stuurt, en de rest niet stuurt? Zal dit goedkoper zijn?_  
Hiervoor is het algoritme Send1Spacecraft.py geschreven, die berekend hoe duur het is om een spacecraft te sturen, bij elk spacecraft. Het bleek niet goedkoper te zijn dan bij vraag D

Hierna dachten wij _wat als je probeert combinaties van schepen te optimaliseren?_  
Dit zal waarschijnlijk goedkoper zijn maar kunnen we nu nog niet zeggen aangezien het algoritme nog niet af is. We zijn momenteel bezig met een hillclimber schrijven om hier ook een "optimale" vulling te zoeken.



