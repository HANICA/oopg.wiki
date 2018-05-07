# Is zo makkelijk als 1-2-3
Grofweg bestaat dit uit de volgende stappen:

1. Start aparte package/folder voor je game met zijn eigen public static main
2. extend hierin OOPG's GameEngine
3. roep Processings's Main aan (met String[] { "klasse naam" } (of met reflectie ;)
4. en implementeer de benodigde methoden (update(), updateGame)
5. voeg velden (ArrayList<GameObject> objecten etc.) analoog aan Waterworld.

Makkelijk toch!?

## Ho stop!
Stap 1-2-3 zijn prima, maar duik voor stappen 4 en 5 niet direct in de code. Je moet eerst uitwerking doen van je TO en deze afstemmen/goed laten keuren door een docent. Dus begin niet direct met code. Schrijf eerst een FO. En werk je beschreven functionaliteiten daarna uit in je TO, met een klasse diagram en beschrijving van klassen, hun verantwoordelijkheden en verdeling ervan. En hoe ze onderling gaan communiceren (=methodes aanroepen).

Hierbij duik je overigens wel in de code, maar dan in andersmans code en zonder hier aanpassingen te doen. Je moet namelijk de code van de OOPG engine en het Waterworld voorbeeld goed doornemen. Deze zijn erg belangrijk om tot een goed en realistisch TO te komen.

## Slag om de arm
NB Deze stappen worden mogelijk nog uitgebreid. Dit is fhankelijk of we OOPG aparte repo is en via Maven includen waarvoor al wat stappen zijn gezet, of dat we de huidige opzet behouden van games en engine in één repo/Eclipse project. En nette separatie voor OOSE laten, want dit vereist wel weer meer kennis (hoewel ondersteuning in IDE's al redelijk is  om het zonder veel begrip te doen via volgen stappenplan).

## Of check deze video
Todo...