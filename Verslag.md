**Verslag**

Toen we voor het eerst aan de PO gingen werken werkte we nog met het fysieke Arduino-board. Hiermee moesten we een kruispunt simuleren met als extra's de voetgangers en de buslijn. Al snel ontdekten we dat we het fysieke bord vrij complex vonden. 

Daarom begonnen we met het gebruiken van Tinkercad(www.tinkercad.com). Tinkercad is de online versie van het Arduino-board. Tinkercad zorgde ervoor dat we niet meer gelimiteerd waren tot het fysieke Arduino-board. Hierdoor konden we veel makkelijker experimenteren met draden en volt gehaltes. 

**Hoe werken de code en de kruisingen?**

De code werkt als volgt: een zo gehete "command" zorgt ervoor dat alle rode ledjes aan gaan. Net als een echt kruispunt waarbij alle stoplichten op rood gaan. Dit zal voor 3 seconden duren door de command "delay(3000)" hierdoor zullen de ledjes 3 seconden aanblijven. 

Als dan bijvoorbeeld links boven een groen ledje aan moet zal daarvoor eerst linksboven de rode uitmoeten, om vervolgens de groene led voor 3 seconden aan te moeten laten gaan. zo zijn er 2^4 mogelijkheden met de de stoplichten.
![](https://cdn.discordapp.com/attachments/522497765872500746/551013080683905026/Schermafbeelding_2019-03-01_om_00.52.46.png)

![](https://cdn.discordapp.com/attachments/522497765872500746/551036983783325697/download.png)

De bovenste afbeelding laat ons bord zien dat we gebruikt hebben op Tinkercad, de onderste afbeelding stelt het kruispunt voor.