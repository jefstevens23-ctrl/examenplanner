# Examenplanner

Een eenvoudige webapp die je studiedagen verdeelt over je examens.
Alles zit in één bestand (`index.html`): gewone HTML, CSS en JavaScript, zonder frameworks en zonder server.

**Online:** <https://jefstevens23-ctrl.github.io/examenplanner/> (zodra GitHub Pages aanstaat, zie [Op je gsm](#op-je-gsm)).

## Wat de app doet

- **Vandaag:** bovenaan zie je welk vak je vandaag studeert (studie of herhaling) en hoeveel dagen het nog is tot je volgende examen, met tijdstip en lokaal.
- **Vakken bijhouden:** naam, studiepunten, examendatum, tijdstip, lokaal en hoe goed je het vak beheerst (1 = slecht, 5 = goed).
- **Planning maken:** per dag zie je welk vak je studeert, in lange blokken, met herhalingsdagen vlak voor elk examen.
- **Kalender:** per week, met een kleur per vak. Examendagen vallen op en tonen tijdstip en lokaal.
- **Zelf aanpassen:** een dag een ander vak geven, vrij nemen, of als gemist markeren en inhalen.
- **Bewaren:** je gegevens blijven in je browser staan, ook na herladen.

## Gebruiken

1. Open de app (online of door `index.html` te openen in je browser).
2. Voeg je vakken toe met het formulier.
3. Kies bij **Planning maken** een startdatum (standaard vandaag) en het aantal herhalingsdagen (standaard 3).
4. Druk op **Maak planning**.

### Zelf aanpassen

Tik op een dag in de kalender:

| Knop | Wat gebeurt er |
|---|---|
| **Vak opslaan** | De dag krijgt een ander vak (studie of herhaling) |
| **🌴 Vrije dag** | De dag telt voor geen enkel vak, bv. Kerstmis |
| **❌ Gemist** | Daarna kies je een andere dag die je opgeeft om in te halen. Je kan ook **Later kiezen**. |
| **Terugzetten** | De dag krijgt terug wat de planning oorspronkelijk zei |

- Examendagen kun je niet aanpassen: die volgen de datum van het vak.
- Aangepaste dagen hebben een stippellijn en een label (✏️, 🌴, ❌, ↩️).
- De tabel met dagen en percentages telt altijd de echte dagen na je aanpassingen.

### Opnieuw maken

Wijzig je een vak of een instelling, dan meldt de app dat de planning verouderd is.
**Opnieuw maken** herberekent dan alleen de dagen vanaf vandaag:

- Dagen in het verleden blijven staan.
- Jouw aanpassingen blijven staan, ook in de toekomst.
- De nieuwe blokken worden rond je aanpassingen gelegd.

Wil je helemaal opnieuw beginnen? Gebruik **Planning volledig wissen**.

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

## Op je gsm

De app staat gratis online via **GitHub Pages**. Dat moet je één keer zelf aanzetten op GitHub:

1. **Settings → General** → helemaal onderaan **Change visibility** → **Public**.
2. **Settings → Pages** → Source: **Deploy from a branch** → branch `main`, map `/ (root)` → **Save**.
3. Wacht ongeveer een minuut. De app staat dan op <https://jefstevens23-ctrl.github.io/examenplanner/>.
4. Open die link op je gsm en kies **Zet op beginscherm**:
   - iPhone: in Safari via de deelknop.
   - Android: in Chrome via het menu ⋮.

Na elke merge naar `main` wordt de online versie vanzelf bijgewerkt.

## Goed om te weten

- Je gegevens staan in de `localStorage` van je browser. Ze worden nergens naartoe gestuurd, ook niet als de app online staat.
- Ze horen bij **één browser op één toestel**:
  - Vakken die je op je computer invoert, zie je niet op je gsm, en omgekeerd.
  - In een privévenster worden ze gewist wanneer je het sluit.
  - Als je je browsergegevens wist, ben je ze kwijt.
- Een publieke repository betekent dat iedereen de code en de geschiedenis kan lezen, ook de naam en het e-mailadres bij de commits.
