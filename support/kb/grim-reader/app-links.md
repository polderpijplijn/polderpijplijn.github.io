---
layout: kb
title_nl: Grim Reader — app-links
title_en: Grim Reader — app links
title_de: Grim Reader — App-Links
title: Grim Reader — app-links / app links / App-Links
description: Links that open Grim Reader in a fixed place — continue reading, continue listening, search with filters, reading overview. Every path, every search option and examples.
---

<div lang="nl" markdown="1">

Met een app-link open je Grim Reader direct op een vaste plek: verder lezen, verder
luisteren, zoeken of je leesoverzicht. Zet zo'n link in Notities, in een
snelkoppeling, op een webpagina of in een gesprek met ChatGPT. App-links werken vanaf
versie 5.89 van de app.

Een link opent alleen de app. Er staat nooit een serveradres, gebruikersnaam of boek
in. Welk boek en welke positie het zijn, zoekt de app op je toestel op.

## De links
{: #links-nl}

| Wat de link doet | Link |
| --- | --- |
| **Verder lezen**: het boek dat je het laatst las, op je positie | `https://www.polderpijplijn.nl/grim-reader/continue` |
| **Verder luisteren**: het luisterboek dat je het laatst hoorde | `https://www.polderpijplijn.nl/grim-reader/listen` |
| **Zoeken**: de boekenlijst, eventueel met filters | `https://www.polderpijplijn.nl/grim-reader/search` |
| **Leesoverzicht**: je leestijd, schrijvers en thema's | `https://www.polderpijplijn.nl/grim-reader/overview` |

Is er geen boek of luisterboek om verder te gaan, dan meldt de app dat en opent hij
de bibliotheek.

Elke link bestaat ook in een korte vorm die alleen werkt als Grim Reader op het
toestel staat: `grimreader://continue`, `grimreader://listen`,
`grimreader://search` en `grimreader://overview`. Gebruik bij voorkeur de lange
vorm. Die werkt ook op een toestel zonder de app: je komt dan op een pagina met een
knop naar de App Store.

## Zoekopties
{: #zoeken-nl}

Achter de zoeklink zet je een `?` en daarna een of meer opties, gescheiden door
`&`. Alle opties zijn vrijwillig. Zonder opties opent de zoeklink de boekenlijst
zonder filters.

De namen van de opties en de statuswaarden zijn Engels, in welke taal je app ook staat.

| Optie | Waarde | Voorbeelden |
| --- | --- | --- |
| `q` | Zoekterm op titel en schrijver | `q=Tolkien`, `q=De%20Storm` |
| `language` (taal) | Taalcode of naam van de taal | `language=nl`, `language=en`, `language=dutch`, `language=en-GB` |
| `subject` (onderwerp) | Naam van een onderwerp in je bibliotheek | `subject=geschiedenis`, `subject=Science%20Fiction` |
| `status` | `unread` (ongelezen), `reading` (bezig), `read` (gelezen) of `abandoned` (gestopt) | `status=read` |

Goed om te weten:

- **Spaties** schrijf je als `%20` of `+`. Een echte plus schrijf je als `%2B`.
- **Hoofdletters, accenten en dubbele spaties** tellen bij `subject` niet mee.
- Bij `status` begrijpt de app ook `finished` voor `read`.
- De Engelse namen werken vanaf versie 5.93. De oudere Nederlandse namen (`taal`,
  `onderwerp`, `ongelezen`, `bezig`, `gelezen`, `gestopt`) blijven werken. Staan
  `language` en `taal` (of `subject` en `onderwerp`) allebei in een link, dan telt de
  Engelse.
- **Een onbekende of lege waarde** valt weg zonder foutmelding; de andere filters
  blijven werken. Kent je bibliotheek een onderwerp niet, dan krijg je dus een
  bredere lijst in plaats van een lege.
- **Een boek openen** gaat via `q`: de app toont de treffers en jij tikt het boek
  aan.
- Extra toevoegingen aan de link, zoals `?utm_source=chatgpt.com`, negeert de app.

## Voorbeelden
{: #voorbeelden-nl}

| Wat je krijgt | Link |
| --- | --- |
| Verder lezen | `https://www.polderpijplijn.nl/grim-reader/continue` |
| Verder luisteren | `https://www.polderpijplijn.nl/grim-reader/listen` |
| Je leesoverzicht | `https://www.polderpijplijn.nl/grim-reader/overview` |
| Boeken met "De Storm" in titel of schrijver | `https://www.polderpijplijn.nl/grim-reader/search?q=De%20Storm` |
| Nederlandse boeken die je nog niet las | `https://www.polderpijplijn.nl/grim-reader/search?language=nl&status=unread` |
| Geschiedenisboeken die je uitlas | `https://www.polderpijplijn.nl/grim-reader/search?subject=geschiedenis&status=read` |
| Engelse fantasy van Tolkien | `https://www.polderpijplijn.nl/grim-reader/search?language=en&subject=fantasy&q=Tolkien` |

## Leer het aan ChatGPT of Claude
{: #ai-nl}

Je AI kan deze links voor je maken. Dan vraag je bijvoorbeeld "welke Nederlandse boeken
heb ik nog niet gelezen?" en krijg je een link die Grim Reader op die lijst opent.

**De snelle manier.** Plak het adres van deze pagina in het gesprek:

`https://www.polderpijplijn.nl/support/kb/grim-reader/app-links.html`

en vraag: "Lees deze pagina en onthoud hem. Geef me voortaan de passende Grim Reader-link
als ik naar mijn boeken vraag." Dat werkt als je AI webpagina's kan lezen (zoeken op het
web staat aan). Kan hij dat niet, plak dan de opdracht hieronder.

**Onthouden.** Staat het geheugen van je AI aan, dan bewaart hij wat je hem vraagt te
onthouden ook voor volgende gesprekken. Dat geheugen is een korte samenvatting, dus het
betrouwbaarst is de opdracht hieronder in de vaste instructies te zetten: in ChatGPT bij
**Instellingen › Personalisatie › Aangepaste instructies**, in Claude in de instructies van
een project of bij **Instellingen › Profiel**.

```
Ik gebruik de leesapp Grim Reader. Als ik naar mijn boeken vraag, geef
me dan een link die de app op de juiste plek opent:
- Verder lezen: https://www.polderpijplijn.nl/grim-reader/continue
- Verder luisteren: https://www.polderpijplijn.nl/grim-reader/listen
- Leesoverzicht: https://www.polderpijplijn.nl/grim-reader/overview
- Zoeken: https://www.polderpijplijn.nl/grim-reader/search met deze
  optionele opties: q (titel of schrijver), language (bv. nl, en),
  subject (bv. geschiedenis), status (unread, reading, read,
  abandoned). Spaties als %20.
  Voorbeeld: .../grim-reader/search?language=nl&status=unread
Je ziet mijn bibliotheek niet; maak alleen de link.
```

Je AI ziet je bibliotheek niet. Hij maakt alleen de link; de app zoekt de boeken erbij.
Tik op de link om Grim Reader te openen.

## Opent de link de app niet?
{: #problemen-nl}

- Werk Grim Reader bij via de App Store als er een update beschikbaar is.
- Plak de link in Notities, houd hem ingedrukt en kies **Open in Grim Reader**
  als die optie verschijnt.
- Opent de link een webpagina? Tik daar op **Open in Grim Reader**.
- Verwijder de app niet om dit te testen: dan kunnen lokale appgegevens verloren gaan.

<nav class="chapter-nav" aria-label="Hoofdstukken">
  <a href="bibliotheekbeheer.html">‹ Bibliotheekbeheer</a>
  <a href="index.html">Inhoud</a>
  <a href="siri-en-opdrachten.html">Siri en Opdrachten ›</a>
</nav>

</div>

<div lang="en" markdown="1">

An app link opens Grim Reader straight to a fixed place: continue reading, continue
listening, search, or your reading overview. Put such a link in Notes, in a
shortcut, on a web page or in a conversation with ChatGPT. App links work from
version 5.89 of the app.

A link only opens the app. It never contains a server address, user name or book.
The app looks up which book and which position on your device.

## The links
{: #links-en}

| What the link does | Link |
| --- | --- |
| **Continue reading**: the book you read last, at your position | `https://www.polderpijplijn.nl/grim-reader/continue` |
| **Continue listening**: the audiobook you heard last | `https://www.polderpijplijn.nl/grim-reader/listen` |
| **Search**: the book list, optionally with filters | `https://www.polderpijplijn.nl/grim-reader/search` |
| **Reading overview**: your reading time, authors and themes | `https://www.polderpijplijn.nl/grim-reader/overview` |

If there is no book or audiobook to continue, the app tells you so and opens the
library.

Every link also has a short form that only works when Grim Reader is installed:
`grimreader://continue`, `grimreader://listen`, `grimreader://search` and
`grimreader://overview`. Prefer the long form. It also works on a device without the
app: you land on a page with a button to the App Store.

## Search options
{: #search-en}

After the search link, add a `?` followed by one or more options, separated by `&`.
All options are optional. Without options the search link opens the book list
without filters.

The option names and status values are English, whatever language your app is in.

| Option | Value | Examples |
| --- | --- | --- |
| `q` | Search term for title and author | `q=Tolkien`, `q=The%20Storm` |
| `language` | Language code or language name | `language=en`, `language=nl`, `language=english`, `language=en-GB` |
| `subject` | Name of a subject in your library | `subject=history`, `subject=Science%20Fiction` |
| `status` | `unread`, `reading`, `read` or `abandoned` | `status=read` |

Good to know:

- Write **spaces** as `%20` or `+`. Write a real plus as `%2B`.
- **Capitals, accents and double spaces** don't count for `subject`.
- For `status` the app also understands `finished` for `read`.
- The English names work from version 5.93. The older Dutch names (`taal`,
  `onderwerp`, `ongelezen`, `bezig`, `gelezen`, `gestopt`) keep working. If a link has
  both `language` and `taal` (or `subject` and `onderwerp`), the English one counts.
- **An unknown or empty value** is dropped without an error; the other filters keep
  working. If your library doesn't know a subject, you get a broader list rather
  than an empty one.
- **Opening a book** goes through `q`: the app shows the matches and you tap the
  book.
- The app ignores extras added to the link, such as `?utm_source=chatgpt.com`.

## Examples
{: #examples-en}

| What you get | Link |
| --- | --- |
| Continue reading | `https://www.polderpijplijn.nl/grim-reader/continue` |
| Continue listening | `https://www.polderpijplijn.nl/grim-reader/listen` |
| Your reading overview | `https://www.polderpijplijn.nl/grim-reader/overview` |
| Books with "The Storm" in title or author | `https://www.polderpijplijn.nl/grim-reader/search?q=The%20Storm` |
| English books you haven't read yet | `https://www.polderpijplijn.nl/grim-reader/search?language=en&status=unread` |
| History books you finished | `https://www.polderpijplijn.nl/grim-reader/search?subject=history&status=read` |
| English fantasy by Tolkien | `https://www.polderpijplijn.nl/grim-reader/search?language=en&subject=fantasy&q=Tolkien` |

## Teach it to ChatGPT or Claude
{: #ai-en}

Your AI can make these links for you. Ask, for example, "which English books haven't I
read yet?" and you get a link that opens Grim Reader on that list.

**The quick way.** Paste the address of this page into the conversation:

`https://www.polderpijplijn.nl/support/kb/grim-reader/app-links.html`

and ask: "Read this page and remember it. Whenever I ask about my books, give me the
matching Grim Reader link." That works if your AI can read web pages (web search is on).
If it can't, paste the instructions below instead.

**Remembering it.** If your AI's memory is on, it keeps what you ask it to remember for
later conversations too. That memory is a short summary, so the most reliable way is to
put the instructions below in its standing instructions: in ChatGPT under
**Settings › Personalization › Custom instructions**, in Claude in a project's
instructions or under **Settings › Profile**.

```
I use the reading app Grim Reader. When I ask about my books, give me
a link that opens the app in the right place:
- Continue reading: https://www.polderpijplijn.nl/grim-reader/continue
- Continue listening: https://www.polderpijplijn.nl/grim-reader/listen
- Reading overview: https://www.polderpijplijn.nl/grim-reader/overview
- Search: https://www.polderpijplijn.nl/grim-reader/search with these
  optional options: q (title or author), language (e.g. en, nl),
  subject (e.g. history), status (unread, reading, read, abandoned).
  Spaces as %20.
  Example: .../grim-reader/search?language=en&status=unread
You can't see my library; just make the link.
```

Your AI can't see your library. It only makes the link; the app finds the books. Tap the
link to open Grim Reader.

## The link doesn't open the app?
{: #problems-en}

- Update Grim Reader through the App Store if an update is available.
- Paste the link into Notes, touch and hold it, and choose **Open in Grim Reader**
  if that option appears.
- If the link opens a web page, tap **Open in Grim Reader** on that page.
- Don't delete the app to test a link. You may lose data stored locally in the app.

<nav class="chapter-nav" aria-label="Chapters">
  <a href="bibliotheekbeheer.html">‹ Library management</a>
  <a href="index.html">Contents</a>
  <a href="siri-en-opdrachten.html">Siri and Shortcuts ›</a>
</nav>

</div>

<div lang="de" markdown="1">

Mit einem App-Link öffnest du Grim Reader direkt an einer festen Stelle: weiterlesen,
weiterhören, suchen oder deine Leseübersicht. Lege so einen Link in Notizen, in einem
Kurzbefehl, auf einer Webseite oder in einem Gespräch mit ChatGPT ab. App-Links
funktionieren ab Version 5.89 der App.

Ein Link öffnet nur die App. Er enthält nie eine Serveradresse, einen Benutzernamen
oder ein Buch. Welches Buch und welche Stelle, sucht die App auf deinem Gerät heraus.

## Die Links
{: #links-de}

| Was der Link tut | Link |
| --- | --- |
| **Weiterlesen**: das zuletzt gelesene Buch, an deiner Stelle | `https://www.polderpijplijn.nl/grim-reader/continue` |
| **Weiterhören**: das zuletzt gehörte Hörbuch | `https://www.polderpijplijn.nl/grim-reader/listen` |
| **Suchen**: die Bücherliste, auf Wunsch mit Filtern | `https://www.polderpijplijn.nl/grim-reader/search` |
| **Leseübersicht**: deine Lesezeit, Autoren und Themen | `https://www.polderpijplijn.nl/grim-reader/overview` |

Gibt es kein Buch oder Hörbuch zum Fortsetzen, sagt die App das und öffnet die
Bibliothek.

Jeden Link gibt es auch in einer Kurzform, die nur funktioniert, wenn Grim Reader
installiert ist: `grimreader://continue`, `grimreader://listen`,
`grimreader://search` und `grimreader://overview`. Nimm am besten die lange Form.
Sie funktioniert auch auf einem Gerät ohne die App: Du landest dann auf einer Seite
mit einer Schaltfläche zum App Store.

## Suchoptionen
{: #suche-de}

Hänge an den Suchlink ein `?` und danach eine oder mehrere Optionen an, getrennt
durch `&`. Alle Optionen sind freiwillig. Ohne Optionen öffnet der Suchlink die
Bücherliste ohne Filter.

Die Namen der Optionen und die Statuswerte sind englisch, egal in welcher
Sprache deine App läuft.

| Option | Wert | Beispiele |
| --- | --- | --- |
| `q` | Suchbegriff für Titel und Autor | `q=Kafka`, `q=Der%20Sturm` |
| `language` (Sprache) | Sprachcode oder Name der Sprache | `language=de`, `language=en`, `language=german`, `language=de-AT` |
| `subject` (Thema) | Name eines Themas in deiner Bibliothek | `subject=Geschichte`, `subject=Science%20Fiction` |
| `status` | `unread` (ungelesen), `reading` (am Lesen), `read` (gelesen) oder `abandoned` (abgebrochen) | `status=read` |

Gut zu wissen:

- **Leerzeichen** schreibst du als `%20` oder `+`. Ein echtes Plus schreibst du als
  `%2B`.
- **Groß- und Kleinschreibung, Akzente und doppelte Leerzeichen** zählen bei
  `subject` nicht.
- Bei `status` versteht die App auch `finished` für `read`.
- Die englischen Namen funktionieren ab Version 5.93. Die älteren niederländischen
  Namen (`taal`, `onderwerp`, `ongelezen`, `bezig`, `gelezen`, `gestopt`) funktionieren
  weiter. Stehen `language` und `taal` (oder `subject` und `onderwerp`) beide in einem
  Link, zählt der englische.
- **Ein unbekannter oder leerer Wert** fällt ohne Fehlermeldung weg; die anderen
  Filter funktionieren weiter. Kennt deine Bibliothek ein Thema nicht, bekommst du
  also eine breitere statt einer leeren Liste.
- **Ein Buch öffnen** geht über `q`: Die App zeigt die Treffer, und du tippst das
  Buch an.
- Zusätze am Link wie `?utm_source=chatgpt.com` ignoriert die App.

## Beispiele
{: #beispiele-de}

| Was du bekommst | Link |
| --- | --- |
| Weiterlesen | `https://www.polderpijplijn.nl/grim-reader/continue` |
| Weiterhören | `https://www.polderpijplijn.nl/grim-reader/listen` |
| Deine Leseübersicht | `https://www.polderpijplijn.nl/grim-reader/overview` |
| Bücher mit „Der Sturm“ in Titel oder Autor | `https://www.polderpijplijn.nl/grim-reader/search?q=Der%20Sturm` |
| Deutsche Bücher, die du noch nicht gelesen hast | `https://www.polderpijplijn.nl/grim-reader/search?language=de&status=unread` |
| Geschichtsbücher, die du ausgelesen hast | `https://www.polderpijplijn.nl/grim-reader/search?subject=Geschichte&status=read` |
| Englische Fantasy von Tolkien | `https://www.polderpijplijn.nl/grim-reader/search?language=en&subject=fantasy&q=Tolkien` |

## ChatGPT oder Claude beibringen
{: #ki-de}

Deine KI kann diese Links für dich erstellen. Frag zum Beispiel „Welche deutschen Bücher
habe ich noch nicht gelesen?“, und du bekommst einen Link, der Grim Reader mit dieser
Liste öffnet.

**Der schnelle Weg.** Füge die Adresse dieser Seite in das Gespräch ein:

`https://www.polderpijplijn.nl/support/kb/grim-reader/app-links.html`

und bitte: „Lies diese Seite und merke sie dir. Gib mir ab jetzt den passenden
Grim-Reader-Link, wenn ich nach meinen Büchern frage.“ Das klappt, wenn deine KI Webseiten
lesen kann (Websuche ist an). Kann sie das nicht, füge stattdessen die Anweisung unten ein.

**Merken.** Ist das Gedächtnis deiner KI an, behält sie, was sie sich merken soll, auch
für spätere Gespräche. Dieses Gedächtnis ist eine kurze Zusammenfassung; am
zuverlässigsten ist es, die Anweisung unten in ihre festen Anweisungen zu setzen: in
ChatGPT unter **Einstellungen › Personalisierung › Individuelle Hinweise**, in Claude in
den Anweisungen eines Projekts oder unter **Einstellungen › Profil**.

```
Ich nutze die Lese-App Grim Reader. Wenn ich nach meinen Büchern frage,
gib mir einen Link, der die App an der richtigen Stelle öffnet:
- Weiterlesen: https://www.polderpijplijn.nl/grim-reader/continue
- Weiterhören: https://www.polderpijplijn.nl/grim-reader/listen
- Leseübersicht: https://www.polderpijplijn.nl/grim-reader/overview
- Suchen: https://www.polderpijplijn.nl/grim-reader/search mit diesen
  freiwilligen Optionen: q (Titel oder Autor), language (Sprache,
  z. B. de, en), subject (Thema, z. B. Geschichte), status (unread,
  reading, read, abandoned). Leerzeichen als %20.
  Beispiel: .../grim-reader/search?language=de&status=unread
Du siehst meine Bibliothek nicht; erstelle nur den Link.
```

Deine KI sieht deine Bibliothek nicht. Sie erstellt nur den Link; die App sucht die
Bücher heraus. Tippe auf den Link, um Grim Reader zu öffnen.

## Der Link öffnet die App nicht?
{: #probleme-de}

- Aktualisiere Grim Reader über den App Store, falls ein Update verfügbar ist.
- Füge den Link in Notizen ein, halte ihn gedrückt und wähle **In Grim Reader öffnen**,
  wenn diese Option angezeigt wird.
- Öffnet sich eine Webseite? Tippe dort auf **In Grim Reader öffnen**.
- Lösche die App nicht, um einen Link zu testen. Dabei können lokale App-Daten verloren gehen.

<nav class="chapter-nav" aria-label="Kapitel">
  <a href="bibliotheekbeheer.html">‹ Bibliotheksverwaltung</a>
  <a href="index.html">Inhalt</a>
  <a href="siri-en-opdrachten.html">Siri und Kurzbefehle ›</a>
</nav>

</div>
