# El & Valuta – Android PWA

En liten installerbar webbapp som visar:
- aktuellt 15-minuters spotpris i SE4 (öre/kWh), nästa kvart samt dagens lägsta/högsta och ett diagram
- DKK → SEK referensväxelkurs och en enkel omräknare
- automatisk uppdatering (elpris var 5:e minut, valutakurs varje timme)

## Installera på Android
PWA:n behöver ligga på en HTTPS-webbplats för att kunna installeras och använda service worker.
Ett enkelt sätt är GitHub Pages:

1. Skapa ett nytt repository på GitHub.
2. Ladda upp alla filer i denna mapp till repositoryts rot.
3. Öppna repositoryts **Settings → Pages**.
4. Välj **Deploy from a branch**, välj `main` och `/ (root)`, och spara.
5. När GitHub Pages visar webbplatsens adress, öppna den i Chrome på Android.
6. Tryck på Chrome-menyn (⋮) och välj **Installera app** eller **Lägg till på startskärmen**.

## Datakällor
- Elpris: https://www.elprisetjustnu.se/elpris-api
- Valuta: https://frankfurter.dev/ (DKK/SEK, referenskurs)

## Viktigt om priserna
Spotpriset visas exklusive moms, energiskatt, elnätsavgifter och elbolagets påslag. Det är alltså inte nödvändigtvis samma sak som ditt totala elpris på fakturan.
Växelkursen är en referenskurs och kan skilja sig från bankens eller växlingskontorets köp-/säljkurs.

Appen kräver internet för att hämta nya värden. Den cachar själva appskalet så att den kan öppnas även vid tillfälligt nätavbrott, men livevärden kan då saknas.
Uppdatering för publicering av El & Valuta.
