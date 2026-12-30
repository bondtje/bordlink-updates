# Gebruiksvoorwaarden van BordLink

Versie 1, 30 december 2026

BordLink is ontwikkeld door Jurgen De Bondt ("ik" in deze tekst). Deze voorwaarden gelden voor alle onderdelen: de app voor Windows, de app voor het bord, de app voor Android en de extensie voor Chromebooks. Door BordLink te installeren of te gebruiken, ga je ermee akkoord. Installeer je BordLink voor een school, bedrijf of andere organisatie, dan aanvaard je ze namens die organisatie.

## 1. Testversie
BordLink is nog in ontwikkeling en nog niet uitgebreid getest op echte borden. Probeer het eerst uit op je eigen toestellen. Gebruik het niet als enige oplossing wanneer een storing ernstige gevolgen kan hebben.

## 2. Wat mag
- BordLink gratis gebruiken tijdens de testperiode, thuis, op school of in een bedrijf.
- BordLink op zoveel toestellen van je organisatie installeren als je wil.
- De ongewijzigde installatiebestanden binnen je organisatie verspreiden, bijvoorbeeld via Intune, Google Play of een USB-stick.

## 3. Wat niet mag
Zonder mijn schriftelijke toestemming mag je niet:
- BordLink verkopen, verhuren of als deel van een betaald product of betaalde dienst aanbieden;
- BordLink buiten je organisatie verspreiden of in een openbare appwinkel zetten. Verwijzen naar de officiële downloadpagina mag wel;
- BordLink aanpassen, namaken of ontleden, behalve waar de wet dat uitdrukkelijk toelaat;
- de naam van BordLink of van de ontwikkelaar verwijderen of vervangen.

Je mag BordLink ook niet gebruiken voor iets dat verboden is, of om zonder toestemming te verbinden met een toestel van iemand anders.

## 4. Later betalend
BordLink kan later betalend worden. Je betaalt nooit automatisch: daarvoor moet je eerst zelf een bestelling of overeenkomst aanvaarden. Ik kondig het minstens drie maanden vooraf aan op de [downloadpagina](https://github.com/bondtje/bordlink-updates). Wil je dan niet betalen, dan stop je met BordLink zodra het gratis gebruik eindigt.

## 5. Eigendom
De rechten op BordLink blijven bij de ontwikkelaar. Je krijgt enkel het recht om het te gebruiken zoals hier beschreven. BordLink bevat ook software van anderen, met een eigen licentie. Die licenties gaan voor op deze voorwaarden, zie [onderaan](#software-van-anderen).

Windows, Chromebook, Google Play en andere namen zijn van hun eigenaars. BordLink is niet met hen verbonden.

## 6. Wat je toont
Je bent zelf verantwoordelijk voor wat je op een bord toont en voor de rechten op die inhoud. BordLink omzeilt geen beveiliging van video's. Een website die je op het bord opent, heeft haar eigen voorwaarden en privacyregels.

Kijk voor je deelt na of er geen vertrouwelijke gegevens op je scherm staan. Iedereen bij het bord kan meekijken en, bij een laptop, het scherm ook bedienen.

## 7. Privacy
- **Geen account, reclame of gebruiksstatistieken.** Ik krijg geen gegevens over wat je doet met BordLink.
- **Beeld, geluid en aanrakingen** gaan versleuteld en rechtstreeks tussen je toestel en het bord. BordLink neemt niets op en gebruikt geen eigen server.
- **Een bord zonder de app** gebruikt de browser. De pagina en de code gaan dan onversleuteld over je netwerk. Doe dat enkel op een netwerk dat je vertrouwt.
- **Op de toestellen zelf** staan de instellingen, een willekeurig nummer en, als je kiest voor onthouden, de naam en een sleutel van het andere toestel. Je laptop of Chromebook bewaart ook het netwerkadres van het bord. Het bord krijgt de naam van je toestel te zien. Je kan een onthouden toestel altijd laten vergeten.
- **Updates:** de laptop-app en de bord-app kijken bij GitHub of er een nieuwe versie is. GitHub ziet daarbij, zoals elke website, je IP-adres. Installeer of update je via Google of een beheersysteem, dan gelden de regels van die dienst.
- **Websites op het bord:** bij het openen van een website maakt het bord er rechtstreeks verbinding mee. Als het delen stopt, wist BordLink de cookies en gegevens van die website op het bord.

## 8. Updates en ondersteuning
Ik probeer fouten op te lossen, maar beloof geen updates, hulp of beschikbaarheid. Functies kunnen wijzigen of verdwijnen, en ik kan met BordLink stoppen. Een betalende klant kan daar andere afspraken over maken.

## 9. Garantie en aansprakelijkheid
BordLink wordt gratis aangeboden zoals het is, zonder garantie dat het foutloos werkt of op elk toestel past.

Voor zover de wet het toelaat, ben ik niet aansprakelijk voor schade door het gebruik van BordLink, zoals tijdverlies, gegevensverlies, gemiste inkomsten of schade aan toestellen. Deze beperking geldt niet bij opzet of bedrog, bij schade aan iemands leven of gezondheid, of in andere gevallen waarin de wet ze verbiedt. Ben je consument, dan behoud je al je wettelijke rechten.

## 10. Stoppen
Je kan altijd stoppen door BordLink te verwijderen. Hou je je niet aan deze voorwaarden, dan vervalt je recht om BordLink te gebruiken.

## 11. Wijzigingen
Ik kan deze voorwaarden aanpassen. De nieuwste versie staat altijd op de [downloadpagina](https://github.com/bondtje/bordlink-updates/blob/main/GEBRUIKSVOORWAARDEN.md), met bovenaan de datum. Belangrijke wijzigingen gelden pas 30 dagen nadat ze daar staan. Ga je niet akkoord, dan stop je met het gebruik.

## 12. Recht en contact
Het Belgische recht is van toepassing en de Belgische rechtbanken zijn bevoegd. Ben je consument in een ander land, dan behoud je de bescherming die de wet van je eigen land je geeft. Is één punt ongeldig, dan blijven de andere gelden.

Vragen kan je stellen via [GitHub](https://github.com/bondtje/bordlink-updates/issues). Dat is openbaar, dus zet er geen persoonlijke of vertrouwelijke gegevens in.

## Software van anderen
| Onderdeel | Gebruikt in | Licentie |
|---|---|---|
| [Electron](https://github.com/electron/electron), met Chromium | Windows | MIT; de licenties van alle onderdelen staan in de installatiemap (`LICENSES.chromium.html`) |
| [electron-updater](https://github.com/electron-userland/electron-builder), [koffi](https://koffi.dev), [ws](https://github.com/websockets/ws), [dns-packet](https://github.com/mafintosh/dns-packet) | Windows | MIT |
| [GeckoView](https://github.com/mozilla-firefox/firefox), de browsermotor van Firefox | Bord | [MPL 2.0](https://www.mozilla.org/MPL/2.0/). De broncode staat bij Mozilla. BordLink laat enkel de klassen `org.webrtc` weg |
| [stream-webrtc-android](https://github.com/GetStream/webrtc-android) | Bord, Android | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| [WebRTC](https://webrtc.org) | Bord, Android | [BSD](https://webrtc.org/support/license) |
| [AndroidX](https://github.com/androidx/androidx), [Kotlin](https://github.com/JetBrains/kotlin) | Bord, Android | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |

---
© 2026 Jurgen De Bondt
