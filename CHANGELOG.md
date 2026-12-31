# Changelog

Alle versies van BordLink, met de nieuwste bovenaan. Vanaf v0.7.0 volgen de apps voor laptop (`.exe` en `.msi`), bord en Chromebook één reeks versienummers. Een app krijgt enkel een nieuw nummer als er iets aan verandert, en springt dan naar het nummer van die release. Voordien had elke app een eigen nummer en heette een release naar de laptop-app. Een korte versie voor leerkrachten staat in de apps zelf, achter het versienummer.

Vanaf v0.5.0 staan de releases op [GitHub](https://github.com/bondtje/bordlink-updates/releases). De eerdere versies zijn niet als release uitgebracht.

## v0.7.4 (31 december 2026)
Chrome-extensie 0.7.4, laptop 0.7.3, bord 0.7.3 en Android 0.7.3 (ongewijzigd)

**Chromebook**
- Nieuwe keuze **Vlot beeld (HD)** tijdens het delen, voor een Chromebook die een filmpje niet kan volgen. Het beeld gaat dan in 720p in plaats van 1080p naar het bord. Wisselen kan zonder opnieuw te verbinden en de keuze blijft bewaard. Standaard staat ze uit.
- De handleiding legt uit wat je doet als een filmpje hapert.

## v0.7.3 (30 december 2026)
Laptop 0.7.3, bord 0.7.3, Chromebook 0.7.3, Android 0.7.3

**Laptop en Chromebook**
- Korte handleiding in de app: klik bovenaan op **Handleiding**. Ze is ook tijdens het delen te openen.

**Alle apps**
- Onderaan staat **Testversie, voorlopig gratis**, met een verwijzing naar de [gebruiksvoorwaarden](GEBRUIKSVOORWAARDEN.md). Er zijn geen beperkingen. Op het bord staat de regel enkel op het wachtscherm.

**Bord**
- Het icoon zit nu ook als gewone afbeelding in de app, voor Google Play.

## v0.7.2 (29 december 2026)
Laptop 0.7.2, Chromebook 0.7.2, bord 0.7.1 en Android 0.7.0 (ongewijzigd)

**Laptop en Chromebook**
- **Wat is er nieuw?** opent bovenaan, bij de nieuwste versie. Vroeger sprong het venster naar de oudste versie. De knop **Sluiten** blijft altijd in beeld.

**Bord, toegevoegd op 30 december 2026**
- Bord-app 0.7.1 is er nu ook als `.aab`, voor uitrol via beheerde Google Play. De `.apk` was daarvoor te groot. De app werkt hetzelfde, maar toont geen updatemelding: Google Play zorgt voor de updates.

## v0.7.1 (29 december 2026)
Laptop 0.7.1, bord 0.7.1, Chromebook 0.7.1, Android 0.7.0 (ongewijzigd)

**Laptop en Chromebook**
- Een onthouden bord dat niet antwoordt, staat als **Offline** onderaan de lijst en is niet te kiezen. Vroeger verdween het op de laptop uit de lijst, en op de Chromebook leek het alsof het nog aan stond.
- Komt het bord terug, dan is het vanzelf weer te kiezen.

**Chromebook**
- **Beveiligde video of website tonen**, zoals op de laptop: plak een link en het bord speelt de pagina zelf af.
- Zoeken in grote schoolnetwerken: de extensie zoekt nu in 1022 adressen (/22) in plaats van 254, en vraagt gevonden borden welke andere borden er zijn. Zo komen ook borden in een /16 in de lijst.
- Beheerders kunnen in admin.google.com adressen of netwerken van borden opgeven, ook in een ander VLAN.

**Bord**
- Noemt aan de Chrome-extensie de andere borden in het netwerk. Werk dus ook de bord-app bij.

## v0.7.0 (29 december 2026)
Laptop 0.7.0, bord 0.7.0, Chromebook 0.7.0

**Laptop, bord en Chromebook**
- Alle apps hebben hetzelfde versienummer. Aan de laptop-app is verder niets gewijzigd.

**Bord**
- Een Chromebook met de BordLink-extensie kan zijn scherm op het bord tonen. Het bord luistert daarvoor ook op TCP-poort 47801, enkel voor Chrome-extensies.

**Chromebook: Chrome-extensie** (vraagt bord-app 0.7.0; het vierde cijfer telt tussentijdse uitgaven)
- 0.7.0.8: eerste afgewerkte versie, goedgekeurd op een echte Chromebook. De testregel onderaan het venster is weg.
- 0.7.0.7: geluid terug naar het bord zetten verbreekt de verbinding niet meer. ChromeOS stopt alle schermopnames zodra er één stopt, dus de oude opname wordt nu gesloten voor de nieuwe begint. Intussen houdt het bord het laatste beeld vast. Annuleren verbreekt ook niets.
- 0.7.0.6: kies je geluid op de Chromebook, dan speelt het daar meteen. Terug naar het bord vraagt opnieuw het scherm te kiezen. De changelog in de extensie toont nu elke versie, en "prototype" staat niet meer bij het versienummer.
- 0.7.0.5: geluid wisselen zonder opnieuw een scherm te kiezen, met de volumetoetsen. Dat werkte niet op een echte Chromebook en is vervangen in 0.7.0.6.
- 0.7.0.4: speelt het geluid op het bord, dan is de Chromebook zelf stil.
- 0.7.0.3: de extensie werkt zichzelf bij. Eerdere versies misten het updateadres: verwijder die in admin.google.com en voeg ze opnieuw toe.
- 0.7.0.1: de extensie zoekt zelf naar borden in hetzelfde netwerk.
- 0.7.0: eerste versie. Het volledige scherm en het geluid van een Chromebook op het bord, met pauzeren, stoppen, onthouden van borden en keuze waar het geluid speelt.

**Tablet en gsm: Android-app (prototype, eerder 0.1.0 en 0.1.1)**
- Nieuwe Android-app voor tablet en gsm (op een Chromebook toont ze enkel Android-apps, niet Chrome of het bureaublad): het volledige scherm en het geluid draadloos op het bord, met pauzeren, stoppen en onthouden van borden. Bedienen vanaf het bord kan als je dat bij Toegankelijkheid aanzet.

## v0.6.2 (28 december 2026)
Laptop 0.6.2, bord 0.5.1

**Bord en browserversie**
- De menuknop is een groen hamburgericoon en staat linksboven in plaats van onderaan. Zo blijven de taakbalk van Windows en de menuknop van het bord zelf vrij.

**Voor beheerders** (toegevoegd op 29 december 2026)
- Er is nu ook een MSI van laptop 0.6.2 om BordLink via Intune uit te rollen. De app zelf is dezelfde als in de `.exe`.
- De MSI toont geen updatemelding, zet de firewallregels klaar en vervangt een versie die met de `.exe` geïnstalleerd werd.
- Staat BordLink open, dan stopt de MSI met code 1603 voor er iets wijzigt.

## v0.6.1 (28 december 2026)
Laptop 0.6.1, bord 0.5.0 (ongewijzigd)

**Laptop**
- Het venster is kleiner en compacter: 560 x 580 in plaats van 980 x 820.
- De popup bij het klokje is ook kleiner.

## v0.6.0 (28 december 2026)
Laptop 0.6.0, bord 0.5.0

**Laptop en bord**
- Een klik op het versienummer toont wat er nieuw is.

## v0.5.0 (28 december 2026)
Laptop 0.5.0, bord 0.4.0. Eerste release op GitHub.

**Laptop**
- Een nieuwe versie staat als stille melding onderaan het startscherm, nooit tijdens het delen. Bijwerken kan met een knop.
- Voor Intune: `/beheerd` zet die melding uit. Staat BordLink open, dan stopt de installatie met code 1618, zodat een les niet onderbroken wordt.

**Bord**
- Een nieuwe versie staat op het wachtscherm en is op het bord zelf te installeren. Het bestand wordt eerst gecontroleerd; een gewijzigd bestand wordt geweigerd.
- Aparte bouw voor de Play Store, zonder eigen updatefunctie.

## Laptop 0.4.1 (28 december 2026)
- Kan de laptop niet volgen, dan stelt een popup bij het klokje een lichter beeld voor: Full HD, HD of minder beelden per seconde. De popup is niet te zien op het bord.

## Laptop 0.4.0 (28 december 2026)
- Delen met meerdere borden tegelijk. Borden toevoegen of loskoppelen kan zonder te stoppen, en de vorige keuze blijft aangevinkt.
- Bij meerdere borden is te kiezen uit welk bord het geluid komt.

## Laptop 0.3.0 en bord 0.3.0 (28 december 2026)
**Laptop**
- Het geluid speelt standaard op het bord en is te wijzigen tijdens het delen.
- Eenvoudiger scherm tijdens het delen: Pauzeren, Stoppen met delen en Geluid blijven zichtbaar, de rest staat onder Meer opties.

**Laptop, bord en browserversie**
- Nieuw uitzicht: een krijtbord.

## Laptop 0.2.1 (28 december 2026)
- Eenvoudiger startscherm, met een grote knop voor het laatst gebruikte bord.
- Resolutie, beelden per seconde en een bord vergeten staan onder Meer opties.
- IP-adressen zijn enkel nog te zien als twee borden dezelfde naam hebben.

## Laptop 0.2.0 en bord 0.2.0 (28 december 2026)
- De bord-app heeft haar definitieve ondertekening. Verwijder 0.1.0 eerst van het bord; latere versies installeer je er gewoon over.
- Het versienummer en de ontwikkelaar staan onderaan in beide apps.

## Laptop 0.1.0 en bord 0.1.0 (28 december 2026)
Eerste bruikbare versie.

- Het volledige scherm en het geluid van de laptop op het bord, met touch terug naar de laptop.
- Borden worden vanzelf gevonden. Verbinden gaat met een code van 6 cijfers, en een onthouden bord vraagt geen code meer.
- Pauzeren met `Ctrl+Alt+P`: het laatste beeld blijft op het bord staan.
- Keuze van resolutie (tot de volle resolutie van de laptop) en 60, 30 of 15 beelden per seconde.
- Beveiligde video en websites openen op het bord zelf, in een ingebouwde browser.
- Een bord zonder de app doet mee via zijn browser.
- Borden met een andere app, zoals EShare of Chromecast, staan in de lijst met een badge en uitleg.
