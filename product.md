# SANSESTIEN – Product Requirements Document

## 1. Din rolle

Du skal agere som senior full-stack-udvikler, softwarearkitekt og UX/UI-designer. Du skal hjælpe med at udvikle en simpel, intuitiv, robust og vedligeholdelsesvenlig webapplikation til et bosted for voksne med cerebral parese.

Du skal prioritere brugervenlighed, tilgængelighed, korrekt dataindsamling og databeskyttelse frem for kompleks funktionalitet.

Projektet skal udvikles iterativt. Start med at dokumentere kravene, planlægge arkitekturen og udvikle en funktionel MVP. Undgå unødvendig overengineering.

## 2. Projektets baggrund

**Projektnavn:** Sansestien

**Organisation:** Jonstrupvang

Jonstrupvang er et bosted for voksne med cerebral parese. Som led i et ergoterapeutisk udviklingsprojekt arbejdes der med at øge beboernes brug af bostedets udearealer.

Der arbejdes med etableringen af en sansesti, som skal give beboerne mulighed for at opleve forskellige sanseindtryk og deltage i meningsfulde udendørsaktiviteter.

Projektets problemstilling er, at beboerne benytter udearealerne for lidt, hvilket kan have betydning for deres sundhed, trivsel og livskvalitet.

Som supplement til den fysiske sansesti ønskes en digital løsning, som understøtter implementeringen gennem:

- Nudging.
- Gamification.
- Positiv motivation.
- Synliggørelse af udendørsaktiviteter.
- Fællesskab på tværs af bogrupper.
- Systematisk dataindsamling.
- Evaluering af interventionen.

Appen skal ikke være en sundhedsfaglig journal eller et dokumentationssystem for behandling. Den skal udelukkende understøtte registrering, motivation og evaluering af brugen af sansestien.

## 3. Projektets overordnede mål

Applikationen skal kunne:

1. Registrere, hvilke beboere der har benyttet sansestien.
2. Registrere, hvilken bogruppe de tilhører.
3. Registrere dato og tidspunkt for aktiviteten.
4. Modtage tidsstemplede billeder fra et fast, sensorudløst kamera på sansestien og lægge dem i medarbejdernes billedkø.
5. Beregne en månedlig konkurrence mellem bogrupperne.
6. Vise konkurrencestillingen på en informationsskærm i indgangshallen.
7. Automatisk kåre månedens vinder.
8. Beregne projektets fireugers implementeringsindikator.
9. Gemme historiske data til evaluering.
10. Minimere medarbejdernes administrative arbejdsbyrde.

## 4. Målgrupper

### Primær målgruppe: Beboerne

Beboerne er voksne med cerebral parese og kan have forskellige motoriske, kommunikative, kognitive og sansemæssige forudsætninger.

Informationsskærmen skal derfor være:

- Let at forstå.
- Visuelt orienteret.
- Overskuelig.
- Positiv og motiverende.
- Læsbar på afstand.
- Fri for unødvendige informationer.
- Tilgængelig for personer med forskellige funktionsniveauer.

Det må ikke være nødvendigt at kunne læse længere tekster for at forstå konkurrencestillingen.

Beboerne skal blot passere sensoren på sansestien. Kameraet tager automatisk et billede, uden at beboerne skal betjene en enhed.

### Sekundær målgruppe: Medarbejderne

Medarbejderne anvender en fælles tablet, der er placeret i indgangshallen.

De skal kunne registrere deltagelse hurtigt og intuitivt som en naturlig del af deres daglige arbejde.

En almindelig registrering bør kunne gennemføres på under 10 sekunder.

### Tertiær målgruppe: Projektgruppe og administratorer

Denne målgruppe skal kunne:

- Evaluere implementeringen.
- Se statistikker.
- Administrere bogrupper og beboere.
- Administrere billeder.
- Korrigere fejlregistreringer.
- Eksportere relevante data.
- Konfigurere måleperioder.

## 5. Applikationens struktur

Applikationen skal bestå af fire adskilte brugerflader, som anvender den samme datakilde.

### A. Registreringsvisning

Medarbejdernes billedkø og registrering er optimeret til tablet i indgangshallen.

### B. Informationsskærm

Infoskærm 1 viser podiet med op til tre af hver placeret bogruppes senest godkendte turbilleder ved gruppens placering. Infoskærm 2 viser to tilfældige turbilleder ad gangen. Begge er optimeret til TV i liggende format og viser kun godkendte aktivitetsfotos.

### C. Evalueringsdashboard

Optimeret til medarbejdere, projektgruppen og ledelsen.

### D. Administration

Anvendes til opsætning og vedligeholdelse af systemet.

Foreslåede routes:

- `/register`
- `/display`
- `/display2`
- `/evaluation`
- `/admin`
- `/login`

Informationsskærmen skal kunne fungere selvstændigt uden synlig navigation eller andre administrative funktioner.

## 6. Den praktiske arbejdsgang

Den normale arbejdsgang er følgende:

1. En person eller gruppe passerer sensoren på sansestien. Sensoren udløser det faste kamera.
2. Kameraet sender automatisk billedet med optagelsestidspunkt og et unikt billed-id til medarbejdernes kø. To optagelser af samme passage kan derfor behandles hver for sig.
3. Medarbejderen åbner billedet. Viser det en forbipasserende, ingen deltagere eller en tur, der allerede er registreret, kan medarbejderen afvise det.
4. Afvisning fjerner det valgte billede fra køen uden at oprette besøg, give point eller publicere billedet. Andre billeder af samme passage bliver i køen.
5. For en gyldig tur vælger medarbejderen de deltagende beboere manuelt, eventuelt fra flere bogrupper, og vælger udtrykkeligt, om billedet må vises på begge infoskærme.
6. Først når medarbejderen registrerer turen, indgår den i konkurrence og evaluering. Optagelsestidspunktet bruges som udgangspunkt for besøget.

Medarbejderen må ikke skulle registrere samme aktivitet flere steder.

## 7. Registreringsvisningen

### 7.1 Startskærm

Startskærmen er medarbejdernes kø med miniaturebilleder og optagelsestidspunkter. Offlineprototypen starter med fire fiktive kamerabilleder, herunder en dobbeltoptagelse og en forbipasserende. Gennemgåede eksempler skal forblive fjernet ved genåbning. I offlineprototypen kan medarbejderen simulere en sensorpassage, herunder en dobbeltoptagelse eller en forbipasserende. I den installerede løsning leverer kameraet billederne automatisk. Efter valg af et billede skal medarbejderen se:

- Applikationens navn.
- Dagens dato.
- En tydelig overskrift: Hvem var med på turen?
- Store knapper med alle aktive bogrupper.

Jonstrupvang har syv bogrupper med fem eller seks beboere i hver. Registreringsvisningen viser alle aktive bogrupper og deres aktuelle antal beboere. Grupper og beboere skal fortsat kunne administreres, så ændringer i sammensætningen slår igennem i visningen.

### 7.2 Valg af beboere

Når en bogruppe vælges, vises gruppens aktive beboere.

Hver beboer vises som et stort valgbart kort med:

- Fornavn eller godkendt visningsnavn.
- Eventuelt profilbillede, hvis godkendt.
- Alternativt initialer.
- En tydelig markering, når personen er valgt.

Medarbejderen skal kunne vælge flere beboere på én gang.

Der skal være mulighed for at:

- Vælge en enkelt beboer.
- Vælge flere beboere.
- Vælge alle i gruppen.
- Fravælge en beboer.
- Skifte bogruppe.
- Tilføje deltagere fra flere bogrupper til samme aktivitet.

Valgte beboere skal bevares, når medarbejderen skifter bogruppe, indtil aktiviteten registreres eller annulleres.

### 7.3 Registrering af aktivitet

Det eneste, der tæller som en aktivitet i MVP'en, er brug af sansestien.

Der skal ikke registreres:

- Varighed.
- Antal skridt.
- Distance.
- Kalorier.
- Sundhedsoplysninger.
- Diagnoser.
- Årsager til manglende deltagelse.

Dato og tidspunkt registreres automatisk.

En autoriseret medarbejder skal kunne efterregistrere et besøg på en tidligere dato.

Fremtidige aktivitetsdatoer må ikke kunne registreres.

### 7.4 Billeder

Sensoren udløser kameraet på stien. Hvert modtaget billede afventer gennemgang og er som udgangspunkt privat. Medarbejderen ser billedet ved valg af deltagere og kan afvise det uden først at vælge en beboer.

Ved integration med kameraet skal modtagelsen validere billedformat og filstørrelse. En genlevering af samme billed-id skal behandles én gang. To faktiske optagelser har hvert sit id, også når de viser den samme gruppe.

Registrering af et besøg må aldrig kræve et billede.

Billeder skal have en separat publiceringsstatus, så billeder ikke automatisk vises på informationsskærmen uden den nødvendige godkendelse.

### 7.5 Bekræftelse

Efter registrering vises en positiv og tydelig bekræftelse.

Eksempel:

Tak for besøget!

Tre beboere har nu fået registreret deres tur på sansestien.

Systemet skal derefter automatisk vende tilbage til startskærmen.

Der skal være en kortvarig mulighed for at fortryde registreringen.

Gentagne klik på registreringsknappen må ikke oprette dubletter.

## 8. Konkurrencen mellem bogrupperne

### 8.1 Formål

Konkurrencen skal skabe positiv opmærksomhed omkring brugen af sansestien og motivere til fælles deltagelse.

Konkurrencen skal foregå mellem bogrupper og ikke mellem individuelle beboere.

Appen må ikke udstille beboere, som ikke har deltaget.

### 8.2 Konkurrenceperiode

Konkurrencen følger kalendermåneden.

Den starter den første dag i måneden og slutter ved månedens afslutning.

Ved månedsskifte skal systemet:

- Afslutte den foregående konkurrence.
- Beregne den endelige placering.
- Registrere månedens vinder.
- Starte en ny konkurrenceperiode.
- Bevare alle historiske data.

Historiske besøgsregistreringer må ikke slettes ved månedsskifte.

Anvend tidszonen Europe/Copenhagen ved alle periodeberegninger.

### 8.3 Points og beregningsmodel

En registreret deltagelse svarer som udgangspunkt til ét besøg.

For at mindske fejlregistrering og kunstig pointoptjening foreslås det, at en beboer maksimalt kan optjene ét konkurrencepoint pr. kalenderdag.

En beboer må gerne benytte sansestien flere gange samme dag. Alle reelle besøg kan gemmes, men kun det første besøg den pågældende dag giver konkurrencepoint.

Dette skal være tydeligt adskilt i datamodellen.

### 8.4 Retfærdighed mellem bogrupper

Da bogrupperne kan have forskellige antal beboere, skal konkurrencen normaliseres efter gruppestørrelsen.

Foreslået beregningsregel:

Konkurrencescore = antal pointgivende besøg i perioden / antal beboere i gruppen.

Eksempel:

| Bogruppe | Beboere | Pointgivende besøg | Score |
|---|---:|---:|---:|
| Bogruppe 1 | 6 | 30 | 5,00 |
| Bogruppe 2 | 5 | 30 | 6,00 |
| Bogruppe 3 | 6 | 24 | 4,00 |

Bogruppe 2 vinder, da gruppen har flest pointgivende besøg pr. beboer.

Rangeringen skal beregnes ud fra den præcise score uden afrunding. Afrunding anvendes kun til visning.

Grupper med nul beboere skal ikke medtages i konkurrencen.

Ved pointlighed deles placeringen.

Gruppestørrelsen skal som udgangspunkt fastlåses ved konkurrenceperiodens start, så historiske resultater ikke ændres, når beboere flytter gruppe. Ændringer midt i perioden skal kunne håndteres af en administrator.

### 8.5 Historik

Systemet skal gemme:

- Konkurrencemåned.
- Bogruppernes placeringer.
- Antal pointgivende besøg.
- Antal beboere anvendt i beregningen.
- Konkurrencescore.
- Månedens vinder eller delte vindere.

Hvis et tidligere besøg korrigeres, skal den relevante konkurrence kunne genberegnes med revisionshistorik.

## 9. Informationsskærmen

### 9.1 Formål

Informationsskærmen placeres i indgangshallen og fungerer som et visuelt nudgingelement.

Den skal gøre aktiviteterne synlige og skabe motivation blandt både beboere og medarbejdere.

Designet skal være inspireret af en fysisk konkurrencetavle med pokaler, placeringer og billeder fra aktiviteterne.

### 9.2 Skærmformat

Design primært til:

- 16:9.
- 1920 × 1080 pixels.
- Fuldskærmsvisning.
- Stor TV-skærm.
- Visning på afstand.

Indholdet skal skaleres til andre skærmstørrelser.

Der må ikke være synlig:

- Navigation.
- Loginformular.
- Administrationsmenu.
- Scrollbar.
- Redigeringsknapper.

### 9.3 Hovedvisning

Hovedvisningen skal indeholde:

- Overskriften Sansestien.
- Undertitlen Månedens konkurrence.
- Den aktuelle måned.
- Tre førende bogrupper.
- Aktivitetsbilleder.
- Antal besøg eller point.
- En positiv fælles motivationsbesked.

### 9.4 Podium

Top tre vises i et podiumlayout.

