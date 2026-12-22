# Examenplanner

Een webapp die studiedagen verdeelt over examens, op basis van studiepunten en beheersing van elk vak.
De planning verschijnt als kalender per dag en kan achteraf handmatig aangepast worden.

**Online versie:** <https://jefstevens23-ctrl.github.io/examenplanner/>

## Functies

- **Vakken beheren:** naam, studiepunten, examendatum, tijdstip, lokaal en beheersing (1 = slecht, 5 = goed).
- **Planning:** aaneengesloten studieblokken per vak, met herhalingsdagen vlak voor elk examen.
- **Twee bladen:** **Overzicht** (vandaag, vakken, planning) en **Kalender**, te wisselen met de knoppen bovenaan.
- **Kalender:** doorlopend maandoverzicht (maandag tot zondag) of lijst per week, met een kleur per vak. Examendagen tonen tijdstip en lokaal.
- **Vandaag:** het vak van de dag, de notities van de dag en het aantal dagen tot het volgende examen.
- **Handmatig aanpassen:** een dag een ander vak geven, als vrije dag markeren, of als gemist markeren en inhalen.
- **Notities:** per dag meerdere korte notities, zichtbaar in de kalender, elk afzonderlijk af te vinken.
- **Lokale opslag:** alle gegevens blijven in de browser.
- **Exporteren en importeren:** alle gegevens als JSON-bestand, voor een reservekopie of om ze over te zetten.

## Gebruik

1. Open de online versie, of download `index.html` en open het bestand in een browser.
2. Voeg de vakken toe.
3. Kies onder **Planning maken**:
   - een startdatum (standaard vandaag)
   - het aantal herhalingsdagen (standaard 3)
4. Kies **Maak planning**.
5. Open het blad **Kalender** met de knop bovenaan of met **Bekijk de kalender**.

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

### Notities

- Elke dag in de kalender kan meerdere notities hebben, ook examendagen en dagen buiten de planning.
- In het venster van een dag: een notitie typen en op Enter drukken (of **＋ Toevoegen**) voegt ze toe. Bestaande notities kunnen daar aangepast of met **✕** verwijderd worden.
- Alles wordt meteen bewaard. Een notitie zonder tekst wordt bij het sluiten verwijderd.
- Elke notitie afzonderlijk afvinken kan rechtstreeks in de kalender (maand of lijst), bij **Vandaag** of in het venster. Een afgevinkte notitie wordt doorgestreept.
- Boven de kalender staat hoeveel notities er zijn en hoeveel daarvan afgevinkt zijn.
- Notities staan los van de planning: ze blijven bewaard bij **Opnieuw maken** en bij **Planning volledig wissen**.

### Opnieuw maken

Na een wijziging aan vakken of instellingen meldt de app dat de planning verouderd is.
**Opnieuw maken** herberekent alleen de dagen vanaf vandaag:

- Dagen in het verleden blijven ongewijzigd.
- Handmatige aanpassingen blijven ongewijzigd.
- De nieuwe blokken worden rond die aanpassingen geplaatst.

**Planning volledig wissen** verwijdert de planning met alle aanpassingen.

### Gegevens overzetten

Onder **Gegevens** op het blad Overzicht:

| Knop | Resultaat |
|---|---|
| **⬇️ Exporteren naar bestand** | Downloadt `examenplanner-JJJJ-MM-DD.json` met vakken, planning, aanpassingen, notities (met vinkjes) en instellingen |
| **⬆️ Importeren uit bestand** | Leest zo'n bestand in en vervangt na bevestiging alle gegevens in de huidige browser |

- Zo kunnen gegevens van een gedownloade kopie naar de online versie, of van de ene browser of het ene toestel naar het andere.
- Een bestand dat geen geldig exportbestand is, wordt geweigerd. Er verandert dan niets.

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
- Browsergegevens wissen of een privévenster sluiten verwijdert ze. Een export dient als reservekopie.
- Een exportbestand wordt alleen lokaal aangemaakt en ingelezen; het wordt nergens naartoe gestuurd.

## Techniek

- Eén bestand, `index.html`, met HTML, CSS en JavaScript.
- Geen frameworks, geen afhankelijkheden, geen build-stap.
- Gehost via GitHub Pages.
