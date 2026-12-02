---
layout: kb
title_nl: Dauwpunt — wat het is en waarom het bij ventileren telt
title_en: Dew point — what it is and why it matters for ventilation
title_de: Taupunkt — was er ist und warum er beim Lüften zählt
title: Dauwpunt / Dew point
description: What dew point is, why relative humidity misleads when comparing indoor and outdoor air, and how Polderwatt uses it for the ventilation tip and condensation risk.
---

<div lang="nl" markdown="1">

Het dauwpunt is de temperatuur waarbij lucht verzadigd raakt met waterdamp. Koel
je lucht tot dat punt af, dan kan ze het vocht niet meer vasthouden en slaat het
neer als condens — dauw op het gras, aanslag op een koud glas.

## Waarom niet gewoon de luchtvochtigheid?

Warme lucht kan meer waterdamp vasthouden dan koude. De **relatieve
luchtvochtigheid** (de procenten) zegt daarom alleen hoe vól de lucht zit ten
opzichte van wat er bij díe temperatuur in kán. Het **dauwpunt** zegt hoeveel
vocht er absoluut in zit.

Dat verschil is beslissend zodra je twee luchtmassa's van verschillende
temperatuur vergelijkt — precies wat je doet als je overweegt een raam open te
zetten. Verwarm of koel je lucht, dan verandert de relatieve vochtigheid wél,
maar het dauwpunt **niet**: er komt immers geen vocht bij of af, alleen de
capaciteit verandert.

## Wat er gebeurt als je het raam openzet

Buitenlucht komt binnen en warmt op tot kamertemperatuur. Neem een woonkamer van
22 °C bij 55% (dauwpunt 12,5 °C):

| Buiten | Dauwpunt | Vochtigheid ná opwarmen tot 22 °C | Effect |
|---|---|---|---|
| 8 °C, 95% | 7,2 °C | 39% | flink droger |
| 15 °C, 70% | 9,6 °C | 45% | droger |
| 18 °C, 60% | 10,1 °C | 47% | droger |
| 15 °C, 90% | 13,4 °C | 58% | **natter** |

Buitenlucht van 8 °C bij 95% klinkt doorweekt, maar is eenmaal opgewarmd
kurkdroog. Winterlucht is daarom altijd een goed droogmiddel, hoe mistig het
buiten ook is.

Diezelfde 15 °C klinkt milder, maar bij 90% haal je juist vocht naar binnen: je
koelt af én maakt het klammer. Op de procenten afgaan kan dus beide kanten op
fout gaan; op het dauwpunt afgaan klopt altijd.

## Hoe Polderwatt het gebruikt

De ventilatietip op het dashboard keek vroeger alleen of het buiten koeler was.
Nu kijkt hij naar allebei:

- **Afkoelen** — daarvoor telt de temperatuur: binnen boven 20 °C en buiten
  minstens 1 °C koeler. Het dauwpunt is hier geen voorwaarde maar een rem: is de
  buitenlucht duidelijk vochtiger (meer dan een halve graad dauwpunt), dan blijft
  de tip weg, want dan koel je wel maar maak je het binnen klam.
- **Ontvochtigen** — daarvoor telt het dauwpunt: buiten moet minstens 1 °C
  droger zijn, en het mag er binnen niet warmer van worden.

Die twee staan los van elkaar: elk van beide is op zichzelf een goede reden om
een raam open te zetten. Is het 25 °C binnen en 20 °C buiten met even vochtige
lucht, dan lucht je puur om af te koelen — dat het niet droger wordt, is geen
bezwaar. De tip zegt erbij wat je wint: koelen, drogen, of allebei.

De marges verschillen bewust. Om te bewéren dat het buiten droger is wil je
zekerheid (1 °C); om te voorkómen dat je het binnen klammer maakt wil je juist
voorzichtig zijn (een halve graad). Beide dekken de meetonzekerheid van een
vochtsensor, die er al gauw 2 à 3% naast zit — zonder marge zou de tip op
meetruis aan en uit springen.

Zijn er geen vochtsensoren, dan valt de tip terug op alleen de temperatuur.

Dit artikel hoort bij de **[complete handleiding van Polderwatt](polderwatt-getting-started.html)**;
daar staat hoe je de sensoren koppelt en de ventilatietip instelt.

Op het Klimaat-scherm staat het dauwpunt bij elke sensor, binnen en buiten, zodat
je ze onderling kunt vergelijken. Voor de buitenwaarde gebruikt de app je eigen
vochtsensor als die er is, en anders de weersvoorspelling. Dat scheelt: een
regionale weerwaarde combineren met een lokaal gemeten temperatuur geeft een
dauwpunt dat er flink naast kan zitten.

## Condens en schimmel

Vocht slaat neer op elk oppervlak dat kouder is dan het dauwpunt. Bij een
binnendauwpunt van 12,5 °C krijg je gegarandeerd condens op een raam van 10 °C.

Dat verklaart ook waarom schimmel steevast in de koudste hoek verschijnt: niet
omdat het daar vochtiger is, maar omdat het oppervlak daar onder het dauwpunt
zakt. Hoe lager je binnendauwpunt, hoe kleiner het risico — onder de 10 °C zit je
vrijwel altijd goed, boven de 15 °C wordt het in een woning met koudebruggen
opletten.

## Hoe het aanvoelt

| Dauwpunt | Gevoel |
|---|---|
| onder 10 °C | droog |
| 10–13 °C | aangenaam |
| 13–16 °C | behaaglijk |
| 16–18 °C | licht klam |
| 18–21 °C | klam |
| boven 21 °C | benauwd |

Boven ongeveer 20 °C verdampt zweet nauwelijks nog — vandaar dat een tropische
nacht van 25 °C zoveel zwaarder voelt dan een droge dag van 30 °C.

## Werkt er iets niet?

Ga naar **[Help &amp; support](/support/)** om een probleem te melden of een vraag
te stellen.

</div>

<div lang="en" markdown="1">

The dew point is the temperature at which air becomes saturated with water
vapour. Cool air down to that point and it can no longer hold its moisture, so it
condenses out — dew on the grass, mist on a cold glass.

## Why not just use relative humidity?

Warm air holds more water vapour than cold air. **Relative humidity** (the
percentage) therefore only tells you how full the air is relative to what it
*could* hold at that temperature. The **dew point** tells you how much moisture
is actually in there.

That distinction is decisive as soon as you compare two bodies of air at
different temperatures — exactly what you're doing when you consider opening a
window. Heat or cool air and its relative humidity changes, but its dew point
does **not**: no moisture is added or removed, only the capacity changes.

## What happens when you open a window

Outdoor air comes in and warms up to room temperature. Take a living room at
22 °C and 55% (dew point 12.5 °C):

| Outside | Dew point | Humidity after warming to 22 °C | Effect |
|---|---|---|---|
| 8 °C, 95% | 7.2 °C | 39% | much drier |
| 15 °C, 70% | 9.6 °C | 45% | drier |
| 18 °C, 60% | 10.1 °C | 47% | drier |
| 15 °C, 90% | 13.4 °C | 58% | **wetter** |

Outdoor air at 8 °C and 95% sounds soaking wet, but once warmed up it's bone dry.
Winter air is always a good drying agent, however foggy it looks outside.

That same 15 °C sounds milder, but at 90% you're bringing moisture in: you cool
the room and make it clammier. Going by percentages can mislead you in either
direction; going by dew point never does.

## How Polderwatt uses it

The dashboard's ventilation tip used to check only whether it was cooler
outside. Now it checks both:

- **Cooling** — that's about temperature: above 20 °C indoors and at least 1 °C
  cooler outside. Dew point isn't a condition here but a brake: if the outdoor
  air is clearly damper (more than half a degree of dew point), the tip stays
  away, because then you cool the room but make it clammy.
- **Drying** — that's about dew point: at least 1 °C drier outside, and it must
  not warm the room up.

The two are independent: either one on its own is a good reason to open a window.
At 25 °C indoors and 20 °C outside with equally humid air, you're airing purely
to cool down — that it won't get drier is no objection. The tip says which you're
getting: cooling, drying, or both.

The margins differ on purpose. To *claim* the air outside is drier you want
confidence (1 °C); to *avoid* making the room clammier you want caution (half a
degree). Both cover the uncertainty of a humidity sensor, which is easily 2–3%
off — without a margin the tip would flicker on and off on measurement noise.

With no humidity sensors available, the tip falls back to temperature alone.

This article accompanies the **[complete Polderwatt guide](polderwatt-getting-started.html)**,
which covers connecting the sensors and setting up the ventilation tip.

The Climate screen shows the dew point for every sensor, indoors and out, so you
can compare them. For the outdoor value the app prefers your own humidity sensor
and falls back to the weather forecast. That matters: combining a regional
weather value with a locally measured temperature can put the dew point well off.

## Condensation and mould

Moisture condenses on any surface colder than the dew point. With an indoor dew
point of 12.5 °C you will get condensation on a window at 10 °C, guaranteed.

It also explains why mould always shows up in the coldest corner: not because
it's damper there, but because that's where the surface drops below the dew
point. The lower your indoor dew point, the smaller the risk — below 10 °C you're
nearly always fine; above 15 °C it's worth watching in a home with cold bridges.

## How it feels

| Dew point | Feels like |
|---|---|
| below 10 °C | dry |
| 10–13 °C | pleasant |
| 13–16 °C | comfortable |
| 16–18 °C | slightly muggy |
| 18–21 °C | muggy |
| above 21 °C | oppressive |

Above roughly 20 °C sweat barely evaporates any more — which is why a tropical
night at 25 °C feels so much heavier than a dry day at 30 °C.

## Something not working?

Head to **[Help &amp; support](/support/)** to report a problem or ask a question.

</div>

<div lang="de" markdown="1">

Der Taupunkt ist die Temperatur, bei der Luft mit Wasserdampf gesättigt ist. Kühlt
man Luft bis dorthin ab, kann sie ihre Feuchtigkeit nicht mehr halten, und sie
kondensiert — Tau auf dem Gras, Beschlag auf einem kalten Glas.

## Warum nicht einfach die relative Luftfeuchtigkeit?

Warme Luft kann mehr Wasserdampf aufnehmen als kalte. Die **relative
Luftfeuchtigkeit** (der Prozentwert) sagt daher nur, wie voll die Luft ist im
Verhältnis zu dem, was sie bei dieser Temperatur aufnehmen *könnte*. Der
**Taupunkt** sagt, wie viel Feuchtigkeit tatsächlich darin steckt.

Dieser Unterschied ist entscheidend, sobald du zwei Luftmassen mit
unterschiedlicher Temperatur vergleichst — genau das tust du, wenn du überlegst, ein
Fenster zu öffnen. Erwärmst oder kühlst du Luft, ändert sich ihre relative
Feuchtigkeit, ihr Taupunkt aber **nicht**: Es kommt keine Feuchtigkeit hinzu oder
weg, nur das Fassungsvermögen ändert sich.

## Was passiert, wenn du ein Fenster öffnest

Außenluft kommt herein und erwärmt sich auf Raumtemperatur. Nimm ein Wohnzimmer mit
22 °C und 55 % (Taupunkt 12,5 °C):

| Draußen | Taupunkt | Feuchtigkeit nach Erwärmen auf 22 °C | Wirkung |
|---|---|---|---|
| 8 °C, 95 % | 7,2 °C | 39 % | viel trockener |
| 15 °C, 70 % | 9,6 °C | 45 % | trockener |
| 18 °C, 60 % | 10,1 °C | 47 % | trockener |
| 15 °C, 90 % | 13,4 °C | 58 % | **feuchter** |

Außenluft mit 8 °C und 95 % klingt klatschnass, ist aber nach dem Erwärmen knochentrocken.
Winterluft ist immer ein gutes Trockenmittel, so neblig es draußen auch aussieht.

Dieselben 15 °C klingen milder, aber bei 90 % holst du Feuchtigkeit herein: Du kühlst
den Raum und machst ihn klammer. Wer nach Prozenten geht, kann sich in beide
Richtungen täuschen; wer nach dem Taupunkt geht, nie.

## Wie Polderwatt ihn nutzt

Der Lüftungstipp im Dashboard prüfte früher nur, ob es draußen kühler war. Jetzt
prüft er beides:

- **Kühlen** — da geht es um Temperatur: über 20 °C drinnen und draußen mindestens
  1 °C kühler. Der Taupunkt ist hier keine Bedingung, sondern eine Bremse: Ist die
  Außenluft deutlich feuchter (mehr als ein halbes Grad Taupunkt), bleibt der Tipp
  weg, denn dann kühlst du den Raum, machst ihn aber klamm.
- **Trocknen** — da geht es um den Taupunkt: draußen mindestens 1 °C trockener, und
  der Raum darf dabei nicht wärmer werden.

Beides ist unabhängig: Jedes für sich ist ein guter Grund, ein Fenster zu öffnen. Bei
25 °C drinnen und 20 °C draußen mit gleich feuchter Luft lüftest du rein zum
Abkühlen — dass es nicht trockener wird, ist kein Einwand. Der Tipp sagt, was du
bekommst: Kühlen, Trocknen oder beides.

Die Spielräume sind absichtlich verschieden. Um zu *behaupten*, dass die Luft draußen
trockener ist, willst du Sicherheit (1 °C); um zu *vermeiden*, dass der Raum klammer
wird, willst du Vorsicht (ein halbes Grad). Beide decken die Ungenauigkeit eines
Feuchtigkeitssensors ab, der leicht 2–3 % danebenliegt — ohne Spielraum würde der
Tipp durch Messrauschen ständig an- und ausgehen.

Ohne Feuchtigkeitssensoren greift der Tipp nur auf die Temperatur zurück.

Dieser Artikel gehört zur **[vollständigen Polderwatt-Anleitung](polderwatt-getting-started.html)**,
die das Anbinden der Sensoren und das Einrichten des Lüftungstipps behandelt.

Der Klima-Bildschirm zeigt den Taupunkt für jeden Sensor, drinnen und draußen, damit
du sie vergleichen kannst. Für den Außenwert nimmt die App am liebsten deinen eigenen
Feuchtigkeitssensor und greift sonst auf die Wettervorhersage zurück. Das ist wichtig:
Ein regionaler Wetterwert zusammen mit einer lokal gemessenen Temperatur kann den
Taupunkt deutlich verfälschen.

## Kondenswasser und Schimmel

Feuchtigkeit kondensiert auf jeder Oberfläche, die kälter ist als der Taupunkt. Bei
einem Innentaupunkt von 12,5 °C bekommst du an einem 10 °C kalten Fenster garantiert
Kondenswasser.

Das erklärt auch, warum Schimmel immer in der kältesten Ecke auftaucht: nicht weil es
dort feuchter ist, sondern weil die Oberfläche dort unter den Taupunkt fällt. Je
niedriger dein Innentaupunkt, desto kleiner das Risiko — unter 10 °C bist du fast
immer auf der sicheren Seite; über 15 °C lohnt es sich, in einem Haus mit
Wärmebrücken darauf zu achten.

## Wie es sich anfühlt

| Taupunkt | Fühlt sich an |
|---|---|
| unter 10 °C | trocken |
| 10–13 °C | angenehm |
| 13–16 °C | behaglich |
| 16–18 °C | leicht schwül |
| 18–21 °C | schwül |
| über 21 °C | drückend |

Ab etwa 20 °C verdunstet Schweiß kaum noch — deshalb fühlt sich eine tropische Nacht
mit 25 °C so viel schwerer an als ein trockener Tag mit 30 °C.

## Funktioniert etwas nicht?

Geh zu **[Hilfe &amp; Support](/support/)**, um ein Problem zu melden oder eine
Frage zu stellen.

</div>
