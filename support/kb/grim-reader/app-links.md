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

| Optie | Waarde | Voorbeelden |
| --- | --- | --- |
| `q` | Zoekterm op titel en schrijver | `q=Tolkien`, `q=De%20Storm` |
| `taal` | Taalcode of naam van de taal | `taal=nl`, `taal=en`, `taal=dutch`, `taal=en-GB` |
| `onderwerp` | Naam van een onderwerp in je bibliotheek | `onderwerp=geschiedenis`, `onderwerp=Science%20Fiction` |
| `status` | `ongelezen`, `bezig`, `gelezen` of `gestopt` | `status=gelezen` |

Goed om te weten:

- **Spaties** schrijf je als `%20` of `+`. Een echte plus schrijf je als `%2B`.
- **Hoofdletters, accenten en dubbele spaties** tellen bij `onderwerp` niet mee.
- Bij `status` begrijpt de app ook `nietBegonnen`, `uitgelezen` en `afgebroken`.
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
| Nederlandse boeken die je nog niet las | `https://www.polderpijplijn.nl/grim-reader/search?taal=nl&status=ongelezen` |
| Geschiedenisboeken die je uitlas | `https://www.polderpijplijn.nl/grim-reader/search?onderwerp=geschiedenis&status=gelezen` |
| Engelse fantasy van Tolkien | `https://www.polderpijplijn.nl/grim-reader/search?taal=en&onderwerp=fantasy&q=Tolkien` |

## Leer het aan ChatGPT of Claude
{: #ai-nl}

Je AI kan deze links voor je maken. Dan vraag je bijvoorbeeld "welke Nederlandse boeken
heb ik nog niet gelezen?" en krijg je een link die Grim Reader op die lijst opent.

**De snelle manier.** Plak het adres van deze pagina in het gesprek:

`https://www.polderpijplijn.nl/support/kb/grim-reader/app-links.html`

en vraag: "Lees deze pagina en geef me voortaan Grim Reader-links als ik naar mijn boeken
vraag." Dat werkt als je AI webpagina's kan lezen (zoeken op het web staat aan). Kan hij
dat niet, plak dan de opdracht hieronder.

**Altijd onthouden.** Een geplakte pagina geldt alleen voor dat ene gesprek. Wil je dat je
AI het blijvend weet, zet de opdracht hieronder dan in de vaste instructies: in ChatGPT bij
**Instellingen › Personalisatie › Aangepaste instructies**, in Claude in de instructies van
een project of bij **Instellingen › Profiel**.

```
Ik gebruik de leesapp Grim Reader. Als ik naar mijn boeken vraag, geef
me dan een link die de app op de juiste plek opent:
- Verder lezen: https://www.polderpijplijn.nl/grim-reader/continue
- Verder luisteren: https://www.polderpijplijn.nl/grim-reader/listen
- Leesoverzicht: https://www.polderpijplijn.nl/grim-reader/overview
- Zoeken: https://www.polderpijplijn.nl/grim-reader/search met deze
  optionele opties: q (titel of schrijver), taal (bv. nl, en),
  onderwerp (bv. geschiedenis), status (ongelezen, bezig, gelezen,
  gestopt). Spaties als %20.
  Voorbeeld: .../grim-reader/search?taal=nl&status=ongelezen
Je ziet mijn bibliotheek niet; maak alleen de link.
```

Je AI ziet je bibliotheek niet. Hij maakt alleen de link; de app zoekt de boeken erbij.
Tik op de link om Grim Reader te openen.

## Opent de link de app niet?
{: #problemen-nl}

- iOS leert de links kennen bij het installeren of bijwerken van de app. Werkt een
  link nog niet, werk de app dan bij of installeer hem opnieuw.
- Sommige apps openen een link in hun eigen browser. Je komt dan op een pagina van
  polderpijplijn.nl met de knop **Open in Grim Reader**. Tik daarop.
- Houd je een link lang ingedrukt, dan kun je kiezen voor **Open in Grim Reader**.

<nav class="chapter-nav" aria-label="Hoofdstukken">
  <a href="bibliotheekbeheer.html">‹ Bibliotheekbeheer</a>
  <a href="index.html">Inhoud</a>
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

The option names and status values are Dutch, whatever language your app is in.

| Option | Value | Examples |
| --- | --- | --- |
| `q` | Search term for title and author | `q=Tolkien`, `q=The%20Storm` |
| `taal` (language) | Language code or language name | `taal=en`, `taal=nl`, `taal=english`, `taal=en-GB` |
| `onderwerp` (subject) | Name of a subject in your library | `onderwerp=history`, `onderwerp=Science%20Fiction` |
| `status` | `ongelezen` (unread), `bezig` (reading), `gelezen` (read) or `gestopt` (stopped) | `status=gelezen` |

Good to know:

- Write **spaces** as `%20` or `+`. Write a real plus as `%2B`.
- **Capitals, accents and double spaces** don't count for `onderwerp`.
- For `status` the app also understands `nietBegonnen`, `uitgelezen` and
  `afgebroken`.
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
| English books you haven't read yet | `https://www.polderpijplijn.nl/grim-reader/search?taal=en&status=ongelezen` |
| History books you finished | `https://www.polderpijplijn.nl/grim-reader/search?onderwerp=history&status=gelezen` |
| English fantasy by Tolkien | `https://www.polderpijplijn.nl/grim-reader/search?taal=en&onderwerp=fantasy&q=Tolkien` |

## Teach it to ChatGPT or Claude
{: #ai-en}

Your AI can make these links for you. Ask, for example, "which English books haven't I
read yet?" and you get a link that opens Grim Reader on that list.

**The quick way.** Paste the address of this page into the conversation:

`https://www.polderpijplijn.nl/support/kb/grim-reader/app-links.html`

and ask: "Read this page and give me Grim Reader links whenever I ask about my books."
That works if your AI can read web pages (web search is on). If it can't, paste the
instructions below instead.

**Remember it for good.** A pasted page only counts for that one conversation. To make
your AI remember it, put the instructions below in its standing instructions: in ChatGPT
under **Settings › Personalization › Custom instructions**, in Claude in a project's
instructions or under **Settings › Profile**.

```
I use the reading app Grim Reader. When I ask about my books, give me
a link that opens the app in the right place:
- Continue reading: https://www.polderpijplijn.nl/grim-reader/continue
- Continue listening: https://www.polderpijplijn.nl/grim-reader/listen
- Reading overview: https://www.polderpijplijn.nl/grim-reader/overview
- Search: https://www.polderpijplijn.nl/grim-reader/search with these
  optional options (names are Dutch): q (title or author), taal
  (language, e.g. en, nl), onderwerp (subject, e.g. history), status
  (ongelezen = unread, bezig = reading, gelezen = read, gestopt =
  stopped). Spaces as %20.
  Example: .../grim-reader/search?taal=en&status=ongelezen
You can't see my library; just make the link.
```

Your AI can't see your library. It only makes the link; the app finds the books. Tap the
link to open Grim Reader.

## The link doesn't open the app?
{: #problems-en}

- iOS learns the links when the app is installed or updated. If a link doesn't work
  yet, update the app or reinstall it.
- Some apps open links in their own browser. You then land on a polderpijplijn.nl
  page with an **Open in Grim Reader** button. Tap it.
- Touch and hold a link to choose **Open in Grim Reader**.

<nav class="chapter-nav" aria-label="Chapters">
  <a href="bibliotheekbeheer.html">‹ Library management</a>
  <a href="index.html">Contents</a>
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

Die Namen der Optionen und die Statuswerte sind niederländisch, egal in welcher
Sprache deine App läuft.

| Option | Wert | Beispiele |
| --- | --- | --- |
| `q` | Suchbegriff für Titel und Autor | `q=Kafka`, `q=Der%20Sturm` |
| `taal` (Sprache) | Sprachcode oder Name der Sprache | `taal=de`, `taal=en`, `taal=german`, `taal=de-AT` |
| `onderwerp` (Thema) | Name eines Themas in deiner Bibliothek | `onderwerp=Geschichte`, `onderwerp=Science%20Fiction` |
| `status` | `ongelezen` (ungelesen), `bezig` (am Lesen), `gelezen` (gelesen) oder `gestopt` (abgebrochen) | `status=gelezen` |

Gut zu wissen:

- **Leerzeichen** schreibst du als `%20` oder `+`. Ein echtes Plus schreibst du als
  `%2B`.
- **Groß- und Kleinschreibung, Akzente und doppelte Leerzeichen** zählen bei
  `onderwerp` nicht.
- Bei `status` versteht die App auch `nietBegonnen`, `uitgelezen` und `afgebroken`.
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
| Deutsche Bücher, die du noch nicht gelesen hast | `https://www.polderpijplijn.nl/grim-reader/search?taal=de&status=ongelezen` |
| Geschichtsbücher, die du ausgelesen hast | `https://www.polderpijplijn.nl/grim-reader/search?onderwerp=Geschichte&status=gelezen` |
| Englische Fantasy von Tolkien | `https://www.polderpijplijn.nl/grim-reader/search?taal=en&onderwerp=fantasy&q=Tolkien` |

## ChatGPT oder Claude beibringen
{: #ki-de}

Deine KI kann diese Links für dich erstellen. Frag zum Beispiel „Welche deutschen Bücher
habe ich noch nicht gelesen?“, und du bekommst einen Link, der Grim Reader mit dieser
Liste öffnet.

**Der schnelle Weg.** Füge die Adresse dieser Seite in das Gespräch ein:

`https://www.polderpijplijn.nl/support/kb/grim-reader/app-links.html`

und bitte: „Lies diese Seite und gib mir ab jetzt Grim-Reader-Links, wenn ich nach meinen
Büchern frage.“ Das klappt, wenn deine KI Webseiten lesen kann (Websuche ist an). Kann
sie das nicht, füge stattdessen die Anweisung unten ein.

**Dauerhaft merken.** Eine eingefügte Seite gilt nur für dieses eine Gespräch. Soll deine
KI es sich dauerhaft merken, setze die Anweisung unten in ihre festen Anweisungen: in
ChatGPT unter **Einstellungen › Personalisierung › Individuelle Hinweise**, in Claude in
den Anweisungen eines Projekts oder unter **Einstellungen › Profil**.

```
Ich nutze die Lese-App Grim Reader. Wenn ich nach meinen Büchern frage,
gib mir einen Link, der die App an der richtigen Stelle öffnet:
- Weiterlesen: https://www.polderpijplijn.nl/grim-reader/continue
- Weiterhören: https://www.polderpijplijn.nl/grim-reader/listen
- Leseübersicht: https://www.polderpijplijn.nl/grim-reader/overview
- Suchen: https://www.polderpijplijn.nl/grim-reader/search mit diesen
  freiwilligen Optionen (Namen sind niederländisch): q (Titel oder
  Autor), taal (Sprache, z. B. de, en), onderwerp (Thema, z. B.
  Geschichte), status (ongelezen = ungelesen, bezig = am Lesen,
  gelezen = gelesen, gestopt = abgebrochen). Leerzeichen als %20.
  Beispiel: .../grim-reader/search?taal=de&status=ongelezen
Du siehst meine Bibliothek nicht; erstelle nur den Link.
```

Deine KI sieht deine Bibliothek nicht. Sie erstellt nur den Link; die App sucht die
Bücher heraus. Tippe auf den Link, um Grim Reader zu öffnen.

## Der Link öffnet die App nicht?
{: #probleme-de}

- iOS lernt die Links bei der Installation oder Aktualisierung der App kennen.
  Funktioniert ein Link noch nicht, aktualisiere die App oder installiere sie neu.
- Manche Apps öffnen Links in ihrem eigenen Browser. Du landest dann auf einer Seite
  von polderpijplijn.nl mit der Schaltfläche **In Grim Reader öffnen**. Tippe darauf.
- Halte einen Link gedrückt, um **In Grim Reader öffnen** zu wählen.

<nav class="chapter-nav" aria-label="Kapitel">
  <a href="bibliotheekbeheer.html">‹ Bibliotheksverwaltung</a>
  <a href="index.html">Inhalt</a>
</nav>

</div>
