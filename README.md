# Examenplanner

Een eenvoudige webapp die je studiedagen verdeelt over je examens.
Alles zit in één bestand (`index.html`): gewone HTML, CSS en JavaScript, zonder frameworks en zonder server.

## Wat de app doet

- **Vakken bijhouden:** naam, studiepunten, examendatum, tijdstip, lokaal en hoe goed je het vak beheerst (1 = slecht, 5 = goed).
- **Planning maken:** per dag zie je welk vak je studeert, in lange blokken, met herhalingsdagen vlak voor elk examen.
- **Kalender:** per week, met een kleur per vak. Examendagen vallen op en tonen tijdstip en lokaal.
- **Bewaren:** je gegevens blijven in je browser staan, ook na herladen.

## Gebruiken

1. Download `index.html` en open het in je browser (dubbelklikken volstaat).
2. Voeg je vakken toe met het formulier bovenaan.
3. Kies bij **Planning maken** een startdatum (standaard vandaag) en het aantal herhalingsdagen (standaard 3).
4. Druk op **Maak planning**.
5. Wijzig je later een vak of een instelling? Dan meldt de app dat de planning verouderd is. Druk dan op **Opnieuw maken**.

## Hoe de planning rekent

1. Elk vak krijgt een gewicht:

   ```
   gewicht = studiepunten × (6 − beheersing)
   ```

   Veel studiepunten en een slechte beheersing betekent een hoog gewicht, en dus meer dagen.

2. **Vóór het eerste examen:**
   - De laatste dagen zijn herhaling voor het eerste examen.
   - De overige dagen worden volgens gewicht verdeeld over alle vakken.
   - Elk vak krijgt één aaneengesloten blok, in examenvolgorde.

3. **Tussen twee examens:** alle dagen gaan naar het volgende examen. De laatste dagen daarvan zijn herhaling.

4. **Examendagen** zijn geen studiedagen.

5. **Afronden:** eerst krijgt elk vak zijn deel naar beneden afgerond. De dagen die overblijven gaan naar de vakken met de grootste rest. Zo klopt het totaal altijd.

## Goed om te weten

- Je gegevens staan in de `localStorage` van je browser. Ze worden nergens naartoe gestuurd.
- Ze horen bij **één browser op één toestel**:
  - Vakken die je in Chrome invoert, zie je niet in Firefox of op je gsm.
  - In een privévenster worden ze gewist wanneer je het sluit.
  - Als je je browsergegevens wist, ben je ze kwijt.
