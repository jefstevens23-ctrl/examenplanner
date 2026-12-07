# Examenplanner

Een webapp die studiedagen verdeelt over examens, op basis van studiepunten en beheersing van elk vak.
De planning verschijnt als kalender per dag en kan achteraf handmatig aangepast worden.

**Online versie:** <https://jefstevens23-ctrl.github.io/examenplanner/>

## Functies

- **Vakken beheren:** naam, studiepunten, examendatum, tijdstip, lokaal en beheersing (1 = slecht, 5 = goed).
- **Planning:** aaneengesloten studieblokken per vak, met herhalingsdagen vlak voor elk examen.
- **Kalender:** maandoverzicht (maandag tot zondag) of lijst per week, met een kleur per vak. Examendagen tonen tijdstip en lokaal.
- **Vandaag:** het vak van de dag en het aantal dagen tot het volgende examen.
- **Handmatig aanpassen:** een dag een ander vak geven, als vrije dag markeren, of als gemist markeren en inhalen.
- **Lokale opslag:** alle gegevens blijven in de browser.

## Gebruik

1. Open de online versie, of download `index.html` en open het bestand in een browser.
2. Voeg de vakken toe.
3. Kies onder **Planning maken**:
   - een startdatum (standaard vandaag)
   - het aantal herhalingsdagen (standaard 3)
4. Kies **Maak planning**.

De app werkt ook op een smartphone en kan via de browser aan het beginscherm toegevoegd worden.

### Dagen aanpassen

Tik of klik op een dag in de kalender, in de maand- of de lijstweergave:

| Actie | Resultaat |
|---|---|
| **Vak opslaan** | De dag krijgt een ander vak (studie of herhaling) |
| **🌴 Vrije dag** | De dag telt voor geen enkel vak |
| **❌ Gemist** | Er wordt een andere dag gekozen die opgegeven wordt om de gemiste dag in te halen. Kiezen kan ook later. |
| **Terugzetten** | De dag krijgt opnieuw de oorspronkelijke inhoud uit de planning |

- Examendagen volgen de datum van het vak en zijn niet aanpasbaar.
- Aangepaste dagen zijn gemarkeerd met een stippellijn en een label: ✏️ aangepast, 🌴 vrij, ❌ gemist, ↩️ inhaal.
- De samenvatting (dagen en percentage per vak) telt de werkelijke dagen na aanpassingen.

### Opnieuw maken

Na een wijziging aan vakken of instellingen meldt de app dat de planning verouderd is.
**Opnieuw maken** herberekent alleen de dagen vanaf vandaag:

- Dagen in het verleden blijven ongewijzigd.
- Handmatige aanpassingen blijven ongewijzigd.
- De nieuwe blokken worden rond die aanpassingen geplaatst.

**Planning volledig wissen** verwijdert de planning met alle aanpassingen.

## Berekening

1. **Gewicht per vak:**

   ```
   gewicht = studiepunten × (6 − beheersing)
   ```

   Veel studiepunten en een lage beheersing geven een hoog gewicht, en dus meer studiedagen.

2. **Dagen vóór het eerste examen:**
   - De laatste *h* dagen zijn herhaling voor het eerste examen.
   - De overige dagen worden volgens gewicht verdeeld over alle vakken.
   - Elk vak krijgt één aaneengesloten blok, in de volgorde van de examens.

3. **Dagen tussen twee examens:** gaan volledig naar het volgende examen. De laatste *h* dagen daarvan zijn herhaling.

4. **Examendagen** zijn geen studiedagen.

5. **Afronding:** elk vak krijgt eerst zijn aandeel naar beneden afgerond. De resterende dagen gaan naar de vakken met de grootste rest. Zo is het totaal altijd exact.

### Voorbeeld

Startdatum ma 4 jan, *h* = 3:

| Vak | Studiepunten | Beheersing | Gewicht | Examen | Studiedagen | Aandeel |
|---|---|---|---|---|---|---|
| Statistiek | 6 | 2 | 24 | ma 18 jan | 8 | 40 % |
| Economie | 4 | 4 | 8 | do 21 jan | 3 | 15 % |
| Recht | 5 | 1 | 25 | di 26 jan | 9 | 45 % |

## Privacy

- Alle gegevens worden opgeslagen in de `localStorage` van de browser.
- Er is geen server, geen account en geen tracking. Er wordt niets verzonden.
- Gegevens zijn gebonden aan één browser op één toestel. Ze worden niet gesynchroniseerd tussen toestellen.
- Browsergegevens wissen of een privévenster sluiten verwijdert ze.

## Techniek

- Eén bestand, `index.html`, met HTML, CSS en JavaScript.
- Geen frameworks, geen afhankelijkheden, geen build-stap.
- Gehost via GitHub Pages.
