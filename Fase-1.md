= Resultaat =
* Landkaart met tegels met eigenschappen. Eigenschappen zijn hoogte en voedingswaarde en is het boven of onder water. Landkaart wordt gegenereerd door Perlin noise, [http://www-cs-students.stanford.edu/~amitp/game-programming/polygon-map-generation zie ook].

* Verschillende landkaart kleuringen naar de wiki, waarbij water blauw is en land gekleurd wordt door hoogte of voedingswaarde. Ook experimenteren met licht donker door hoogte/kleur door voedingswaarde.

* Simpele tool met een GUI die lokaal draait om map grootte en generatie parameters in te stellen. Vorm van continenten, hoogte van water, algemene rijkheid van het land.

= Invoer =
* Map grootte en generatie parameters

= Ontwerp =
* We gebruiken python

* klasse WikiApi

* klasse Wereld
  * met 2d array van tegels, de index in de array bepaalt de coördinaat
  * waterniveau
  * function geef2darray van hoogtes
  * function geef2darray van voedingswaardes

* klasse Tegel
  * Hoogte (eventueel functie)
  * Voedingswaarde, (eventueel functie)




  



