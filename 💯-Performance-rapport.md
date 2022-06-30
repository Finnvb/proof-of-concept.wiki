Om de performance van mijn applicatie te verbeteren heb ik gebruik gemaakt van twee technieken: `Minifying` en `compressie`. Om deze te gebruiken heb ik de volgende dependencies geinstalleerd: `compression` en `postcss`,`cssnano`,`autoprefixer` voor het minifyen. Met compression worden de bestanden in totaal aantal kb's verkleint. En minifying zorgt ervoor dat er een nieuwe CSS bestand wordt aangemaakt waarin alle regels code achtereenvolgens op één string worden geschreven. Deze bestand noem ik `style.min.css` en stop ik in de header van het EJS bestand. Dit scheelt ook in het totaal aantal KB's.

## Voor:
![Capture](https://user-images.githubusercontent.com/26089533/176651873-088b67b9-66a0-40d6-9dd9-b54c9ee9ecb8.PNG)

## Na:
![Capture2](https://user-images.githubusercontent.com/26089533/176651920-420c399c-546d-4d62-962d-5d0cad5d70a4.PNG)

