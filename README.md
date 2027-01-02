
# 🅿️ Ons pensioen

Met deze pensioenteller kun je op een overzichtelijke manier aftellen naar je pensioendatum. Zodra je eerste pensioendag is aangebroken, schakelt de teller automatisch over naar een opteller die bijhoudt hoelang je inmiddels van je pensioen geniet.

De kaart toont twee personen onder één gezamenlijke titel. Per persoon worden de jaren, maanden, dagen, uren en minuten afzonderlijk berekend. Afhankelijk van de pensioendatum verschijnt automatisch een tekst die aangeeft of het pensioen nog in het vooruitzicht ligt, vandaag ingaat of inmiddels is begonnen.

***Wil je de kaart voor 1 persoon gebruiken, gebruik dan het dashboard "Mijn Pensioen".***

## Namen en pensioendata wijzigen

Open de YAML-code van de Markdown-kaart en zoek onderaan naar deze regels:

```yaml
{{ pensioen('Persoon1', '12.04.2026 00:00') }}

{{ pensioen('Persoon2', '04.10.2025 00:00') }}
```

Wijzig hier de naam en de pensioendatum tussen de aanhalingstekens.

Voorbeeld:

```yaml
{{ pensioen('Jan', '15.06.2028 00:00') }}
```

De datum moet altijd worden ingevuld volgens het formaat:

**DD.MM.JJJJ UU:MM**

- DD = dag
- MM = maand
- JJJJ = jaartal
- UU:MM = tijdstip

Wil je alleen met de datum rekenen? Zet dan boven in de YAML `HoudRekeningMetTijd` op `false`. De tijd wordt dan automatisch op 00:00 gezet.

## Werking

De kaart berekent de tijd op basis van kalenderjaren en kalendermaanden. Daardoor wordt rekening gehouden met verschillende maandlengtes en schrikkeljaren.
De berekening wordt automatisch bijgewerkt. Zodra de pensioendatum voorbij is, telt de kaart verder hoeveel tijd er sinds het pensioen verstreken is.

## Licentie

Dit project is beschikbaar onder de Creative Commons
Attribution-NonCommercial 4.0 International License (CC BY-NC 4.0).

Je mag dit project gratis gebruiken, kopiëren, aanpassen en delen,
mits je Henk Hoekema als oorspronkelijke maker vermeldt.

Commercieel gebruik is niet toegestaan zonder voorafgaande
schriftelijke toestemming.

Licentievoorwaarden:
https://creativecommons.org/licenses/by-nc/4.0/



