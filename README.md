# BordLink: installatie en updates

BordLink toont het scherm en het geluid van een Windows-laptop of Chromebook op een Android-smartboard, zonder kabel. Wie het bord aanraakt, bedient de laptop (niet bij een Chromebook). De app is gemaakt voor leerkrachten: bord kiezen, één keer een code typen en delen.

**Deze opslagplaats bevat enkel de installatiebestanden.** BordLink op de laptop en op het bord kijkt hier of er een nieuwe versie is. De broncode staat hier niet.

> Verwijder of hernoem deze opslagplaats niet, en maak ze niet privé. Dan vinden geïnstalleerde apps geen updates meer.

## Downloaden
Alles staat bij [de nieuwste release](https://github.com/bondtje/bordlink-updates/releases/latest). Wat er per versie veranderde, lees je in de [changelog](CHANGELOG.md).

BordLink is een testversie en voorlopig gratis. Door het te installeren, ga je akkoord met de [gebruiksvoorwaarden](GEBRUIKSVOORWAARDEN.md).

| Bestand | Waarvoor |
|---|---|
| `BordLink-laptop-x.y.z.exe` | Laptop met Windows 10 of 11 |
| `BordLink-laptop-x.y.z.msi` | Dezelfde laptop-app, voor uitrol via Intune |
| `BordLink-bord-x.y.z.apk` | Smartboard met Android 6 of hoger |
| `BordLink-bord-google-play-x.y.z.aab` | Dezelfde bord-app, enkel voor uitrol via beheerde Google Play. Zie **Uitrollen met Google Play** |
| `Bordlink-android-x.y.z.apk` | Android-tablet of gsm (prototype), **niet** voor een Chromebook |
| Map `chromebook` | Extensie voor Chromebooks. Zie **Chromebooks** |
| `latest.yml`, `.blockmap`, `bord.json` | Nodig voor de updatecontrole, niet zelf downloaden |

## Installeren
**Laptop:** open het `.exe`-bestand. Je hebt beheerdersrechten nodig. Windows kan waarschuwen voor een onbekende uitgever, omdat het bestand geen betaald certificaat heeft. Ga enkel verder als je het bestand van deze pagina hebt.

**Bord:** open het `.apk`-bestand op het bord, via de browser of een USB-stick. Android vraagt de eerste keer toestemming om apps uit deze bron te installeren.

## Gebruiken
Een korte versie hiervan staat ook in de app op de laptop en de Chromebook: klik bovenaan op **Handleiding**.

**1. Open BordLink op het bord.** Er verschijnt een code van 6 cijfers. Geef het bord één keer een naam met **Naam wijzigen**, bijvoorbeeld het lokaal.

<img src="beelden/bord-wachten.jpg" width="640" alt="Wachtscherm op het bord met de naam Lokaal 12 en een code van 6 cijfers">

**2. Open BordLink op de laptop en kies het bord.** Het bord dat je het laatst gebruikte, krijgt een grote gele knop. Het geluid speelt standaard op het bord.

<img src="beelden/laptop-kiezen.jpg" width="420" alt="Startscherm op de laptop met de lijst van borden, de geluidskeuze en de schermkeuze">

**3. Typ de code die op het bord staat.** Laat je **Dit bord onthouden** aangevinkt, dan is er de volgende keer geen code nodig.

<img src="beelden/laptop-code.jpg" width="420" alt="Scherm op de laptop om de code van het bord te typen">

**4. Je scherm staat op het bord.** Het venster van BordLink wordt vanzelf klein. Wie het bord aanraakt, bedient de laptop. Linksboven op het bord staat een groene menuknop met drie streepjes. Tik erop om **Stoppen met delen** te zien.

<img src="beelden/bord-delen.jpg" width="640" alt="Een les op het bord, met links de groene menuknop en Stoppen met delen">

**5. Pauzeren, geluid wijzigen of stoppen** doe je op de laptop. Openen kan via het icoon naast de klok. Tijdens een pauze blijft het laatste beeld op het bord staan, zodat je ongezien iets kan opzoeken.

<img src="beelden/laptop-delen.jpg" width="420" alt="Scherm op de laptop tijdens het delen, met Pauzeren, Stoppen met delen en de geluidskeuze">

### Meerdere borden tegelijk
Handig in een grote zaal. Kies **Met meerdere borden tegelijk delen**, vink de borden aan en klik op **Delen met ... borden**.

<img src="beelden/laptop-meerdere.jpg" width="420" alt="Twee borden aangevinkt, met de knop Delen met 2 borden">

### Een bord zonder de app
Kan je op een bord geen app installeren, gebruik dan de browser van het bord. Kies op de laptop **Staat je bord er niet bij?** en daarna **Mijn bord heeft geen BordLink-app**. Typ het adres en de code op het bord.

<img src="beelden/laptop-browser.jpg" width="420" alt="Adres en code om op het bord in de browser te typen">

Deze weg is minder goed beveiligd dan de app: de pagina en de code gaan onversleuteld over het netwerk. Gebruik ze enkel op een netwerk dat je vertrouwt.

## Chromebooks
Voor Chromebooks is er een Chrome-extensie. Ze toont het volledige scherm met geluid. Het bord heeft bord-app 0.7.0 of nieuwer nodig. Bedienen vanaf het bord en delen met een bord zonder app kan niet.

**Uitrollen (beheerder):** ga in admin.google.com naar **Apparaten > Chrome > Apps en extensies > Gebruikers en browsers**. Kies een groep, klik op de knop met het Chrome-logo en kies **Vanaf een aangepaste URL**.
- ID: `fncnabnenadelpkpgcljgpiikacnbbac`
- URL: `https://raw.githubusercontent.com/bondtje/bordlink-updates/main/chromebook/update.xml`

Zet het beleid op **Afgedwongen installeren**. Nieuwe versies komen vanzelf.

**Groot netwerk of borden in een ander VLAN:** de extensie zoekt zelf in de 1022 adressen rond de Chromebook (/22), en elk gevonden bord noemt de andere borden in zijn netwerk. Is je netwerk groter, of zitten de borden in een ander VLAN, zet dan bij de extensie onder **Beleid voor extensies** het adres van enkele borden, of hun netwerk (/20 of kleiner):

```json
{ "borden": { "Value": ["10.5.12.0/24", "10.6.0.15"] } }
```

**Gebruiken:** klik op het icoon van BordLink, kies het bord en typ de code. Kies daarna **Volledig scherm** en zet in dat venster het geluid aan.

<img src="beelden/chromebook-kiezen.jpg" width="420" alt="Startscherm van de extensie met de borden in de buurt">

**Geluid wisselen:** het geluid speelt standaard op het bord en de Chromebook is dan zelf stil. Kies tijdens het delen **Op deze Chromebook** om het daar te horen. Ga je terug naar **Op het bord**, dan vraagt Chrome opnieuw je scherm: kies weer **Volledig scherm** en zet het geluid aan. Het bord blijft verbonden.

**Beveiligde video of website:** kies tijdens het delen **Beveiligde video of website tonen**, plak de link en klik op **Open op het bord**. Het bord speelt de pagina zelf af.

**Hapert een filmpje?** Laat het bord de link zelf afspelen, zoals hierboven. Kan dat niet, zet dan tijdens het delen **Vlot beeld (HD)** aan. Kleine tekst is dan minder scherp.

<img src="beelden/chromebook-delen.jpg" width="420" alt="De extensie tijdens het delen, met Pauzeren, Stoppen en de geluidskeuze">

## Als iets niet lukt
| Probleem | Wat te doen |
|---|---|
| Het bord staat niet in de lijst | Open BordLink op het bord en klik op **Vernieuwen**. Lukt het niet, kies **Staat je bord er niet bij?** en typ het adres dat op het bord staat |
| Bij het bord staat **Offline** | Het bord staat uit of BordLink is er niet open. Zodra het bord antwoordt, kan je het weer kiezen |
| Verbinden lukt niet | Laptop en bord moeten elkaar op het netwerk kunnen bereiken. Op gastwifi of met client isolation gaat dat niet |
| Het beeld hapert | Kies een lagere resolutie. BordLink stelt dat zelf voor als de laptop niet kan volgen |
| Geen geluid op het bord | Kijk bij **Geluid** of **Op het bord** gekozen is, en of het volume van het bord aan staat |
| Een video blijft zwart | Die video is beveiligd tegen opnemen, zoals bij Netflix. Kies **Beveiligde video of website tonen** om de website op het bord zelf te openen |

## Voor de netwerkbeheerder
| Van | Naar | Poort |
|---|---|---|
| Laptop | Bord | UDP 47800 (zoeken), TCP 47800 (koppelen) |
| Chromebook met extensie | Bord | TCP 47801 (zoeken en koppelen) |
| Laptop, UDP 47820 tot 47839 | Bord, wisselende UDP-poort | Beeld, geluid en touch, in beide richtingen |
| Bord zonder app | Laptop | TCP 8080 (of 8088, 8181) |

Staan laptops en borden in een verschillend VLAN, dan werkt automatisch zoeken meestal niet. Verbinden via het adres kan wel, als de firewall het verkeer toelaat.

## Updates
De apps kijken bij het starten en daarna om de zes uur. Een nieuwe versie staat klein onderaan het startscherm, nooit tijdens het delen.

| Toestel | Bijwerken |
|---|---|
| Laptop | **Bijwerken** en daarna **Installeren** (beheerdersrechten nodig) |
| Laptop beheerd met Intune (MSI) | De beheerder zet de nieuwe MSI in Intune. De app toont geen melding |
| Bord | **Bijwerken** en daarna bevestigen in Android |
| Bord beheerd met Google Play | De beheerder vervangt het bestand in Google Play. De app toont geen melding |

De controle zit in de laptop-app vanaf 0.5.0 en in de bord-app vanaf 0.4.0. Oudere versies werk je één keer zelf bij.

## Uitrollen met Intune
Gebruik het `.msi`-bestand. Voeg het in Intune toe als **Line-of-business-app** voor Windows. Extra opdrachtregelopties zijn niet nodig.

- **Nieuwe versie:** vervang de MSI bij dezelfde app. De oude versie wordt automatisch vervangen. Wil je een bericht bij een nieuwe release, kies dan bovenaan deze pagina **Watch**, **Custom** en **Releases**.
- **Staat BordLink open**, dan stopt de installatie met code **1603** en wijzigt er niets. Zo wordt een les niet onderbroken.
- **Stond de `.exe`-versie al op de laptop**, dan wordt die eerst verwijderd. De instellingen blijven staan.
- Installeer de `.exe` niet over de MSI heen.

Begin met een kleine groep laptops. De MSI is getest op een gewone Windows 11-pc, nog niet via Intune zelf.

## Uitrollen met Google Play
Voor borden met Google (EDLA) die je beheert via admin.google.com of een ander beheersysteem. Gebruik het `.aab`-bestand: de `.apk` is te groot voor Google Play. Google maakt er per bord een app op maat van, zodat een bord ongeveer 100 MB downloadt in plaats van 182.

1. Voeg in beheerde Google Play een **privé-app** toe en kies het `.aab`-bestand.
2. Wacht tot de app klaar is, meestal binnen 10 minuten, en wijs ze toe aan de borden.

- **Nieuwe versie:** bewerk dezelfde app en vervang het bestand.
- **Staat de `.apk`-versie al op het bord**, verwijder die dan eerst. Beide samen op één bord werkt niet.
- Een `.aab` kan je niet zelf op een bord openen. Gebruik voor USB of een download de `.apk`.
- Google Play aanvaardt deze app maar bij één organisatie. Beheer je een andere school met een eigen Google-omgeving, vraag dan een eigen versie.

Getest in een emulator, nog niet via Google Play zelf.

## Privacy
Beeld, geluid en touch gaan versleuteld en rechtstreeks van de laptop naar het bord. Er is geen cloudserver. Voor de updatecontrole maken de laptop-app en de bord-app verbinding met GitHub. Meer daarover staat in de [gebruiksvoorwaarden](GEBRUIKSVOORWAARDEN.md#7-privacy).

## Voor de beheerder: een nieuwe versie uitbrengen
1. Verhoog het versienummer en bouw de apps in het privéproject van BordLink. De volledige stappen staan in de README daar, onder **Updates**.
2. Zet **alle acht** bestanden in één nieuwe release, ook als maar één app wijzigde. De apps kijken enkel naar de nieuwste release.
3. Zet de release pas online als alle bestanden erin staan.
4. Zet hier nooit broncode, sleutels of wachtwoorden.

De bord-app moet altijd met dezelfde sleutel ondertekend zijn. Anders weigert Android de update.

---
Ontwikkeld door Jurgen De Bondt
