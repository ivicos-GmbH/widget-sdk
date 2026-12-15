# @ivicos-gmbh/widget-sdk

*[Deutsch](#deutsch) | [English](#english)*

---

## Deutsche Anleitung

**Warum ein Widget für den ivCAMPUS bereitstellen?**
Der ivCAMPUS ist der Ort an dem Menschen sinnvollerweise zusammenarbeiten. Manche vergleichen den ivCAMPUS mit MS Teams andere sprechen vom logischen Evolutionären nächsten Schritt nach Slack. Wie auch immer man ihn einordnet. Für Verwaltungen ist er der souveräne Arbeitsplatz der Zukunft mit Blick auf alles was Wichtig ist: Die Kollegen, was im Büro los ist und den Status wichtiger Werkzeuge, angefangen bei Email, Kalender und Aufgaben bis hin zu den wichtigsten Informationen deiner Anwendung, die den Nutzer entweder bereits in einem 350x350px-Widget wichtig Information zu liefern oder aufgrund der dort angezeigten Inhalte veranlasst, in deine Applikation zu wechseln, um seine Arbeit zu erledigen. Gemeinsam helfen wir Nutzern gemeinsam einen produktiven Arbeitstag miteinander zu gestalten. 

**Was ist ein Widget?**
SDK zum Erstellen von Widgets, die sich in [ivCampus](https://ivicos-campus.app) einbetten lassen — innerhalb
eines Raums oder des persönlichen Dashboards. Ein Widget ist eine beliebige Seite, die du unter deiner eigenen
HTTPS-URL hostest; ivCampus bettet sie in ein sandboxed `<iframe>` ein, und dieses SDK übernimmt Handshake,
Kontext und den Nachrichtentransport zwischen deiner Seite und dem Host. Die Größe bestimmt der Host.

Dieses Dokument ist der Leitfaden für externe Entwickler:innen: Was ein Widget kann und nicht kann,
wie du eines baust und wie du es auf einer echten ivCampus-Organisation live bekommst.

### Ein wichtiger Tipp vorab

Diese Anleitung ist ausführlich, doch Coding-KI kann sie schnell lesen, verstehen und rasch einen Proof of Concept bauen. So kannst du erst einmal ausprobieren, wie dein Widget im ivCAMPUS Nutzen stiften kann, ohne gleich selbst aktiv zu werden. Gib der KI den Link dieser Seite, sag ihr, welche Funktion dein Widget erfüllen soll (z.B. alle dir zugewiesenen Aufgaben anzeigen und auf der Widget-Rückseite z.B. die Sortierung nach Priorität oder Erstellungsdatum verändern) und bitte die KI dir alle für die Einreichung des Widgets erforderlichen Daten mit einem Copy-Button aufzulisten. So ist dein Aufwand minimal (Erfahrungsgemäß 5 Minuten — 2 für den Prompt und 3 für das Einreichen und Ausprobieren).

### Status — Bitte dies zuerst lesen

Dies ist eine frühe Phase des Widget-Systems, mit echten Einschränkungen. Konkret:

- Widgets sind **nur zur Anzeige gedacht**. Sie erhalten einen schreibgeschützten Anzeigekontext (Theme,
  Sprache, Campus/Bereich, den Raum inklusive Name und Typ, den Anzeigenamen der betrachtenden Person, Avatar
  und groben Präsenzstatus) — und sonst nichts. Es gibt keine Daten-API, kein Token und keine Scopes: Alles,
  was ein Widget über ivCampus weiß, steht im Kontext. Widgets können auch nichts zurück an ivCampus schreiben.
  Nichts davon erfordert eine Berechtigung, einen Scope oder eine Zustimmungsabfrage: Jedes
  freigegebene Widget erhält exakt dieselben Felder. Wie du sie ausliest, zeigt
  [Den Kontext nutzen](#den-kontext-nutzen).
- Es gibt **kein Self-Service-Publishing**. Du testest dein Widget in einer Test-Organisation, die
  ivicos betreibt; jedes Widget durchläuft eine manuelle Prüfung, bevor es jemand außerhalb davon
  nutzen kann (siehe [Dein Widget einreichen](#dein-widget-einreichen) weiter unten).
- **Eine Freigabe ist nicht endgültig.** Ein freigegebenes Widget kann nachträglich gesperrt werden;
  es wird dann überall dort nicht mehr gerendert, wo es aktiviert war. Behandle das Verschwinden als
  normalen Zustand, nicht als Absturz. Auf diese Weise können wir dem Nutzer ein störungsfreies Erlebnis bieten, auch, wenn mal an einer Stelle etwas nicht funktioniert.
- Das SDK wird über **GitHub Packages** veröffentlicht, nicht über die öffentliche npm-Registry — siehe
  [Installation](#installation).

Nichts davon ist ein Bug, den man umgehen sollte; entwickle bitte einfach gegen das, was tatsächlich vorhanden ist. Du wirst sehen, dass das sinnvoll ist und für die Nutzer passend.

### Installation

Veröffentlicht über [GitHub Packages](https://github.com/features/packages) (npm-kompatibel), nicht über
`registry.npmjs.org`. Das bedeutet, dass jede:r Konsument:in — ob öffentliches Repo oder nicht — ein
persönliches GitHub-Zugriffstoken benötigt, nicht nur einen Paketnamen; es gibt kein anonymes `npm install`
für die npm-Registry von GitHub Packages, selbst bei öffentlichen Paketen.

1. Konfiguriere die Registry für deinen Paketmanager. Erzeuge zuerst ein klassisches GitHub Personal Access
   Token mit dem Scope `read:packages`. Trenne Registry-Mapping (ohne Geheimnisse, darf committed werden)
   und Auth-Token (nie in eine projektbezogene Datei committen — nur `~/.npmrc`/`~/.yarnrc.yml` oder
   Umgebungsvariablen-Ersetzung).

   **npm / pnpm** — Registry-Mapping in die projektbezogene `.npmrc` (sicher zu committen):

   ```
   @ivicos-gmbh:registry=https://npm.pkg.github.com
   ```

   Auth-Token nur in `~/.npmrc` (nicht committen):

   ```
   //npm.pkg.github.com/:_authToken=<dein-token>
   ```

   Für CI darfst du in der projektbezogenen `.npmrc` eine Ersetzung verwenden
   (`//npm.pkg.github.com/:_authToken=${NPM_TOKEN}`) — die Datei darf committed werden, das Token
   selbst muss aus der Umgebung kommen.

   **Yarn Classic (v1)** — gleiches Registry-Mapping in der projektbezogenen `.npmrc`. Auth und
   `always-auth=true` gehören in `~/.npmrc`. Ohne `always-auth` sendet Yarn den Auth-Header beim
   Herunterladen des Tarballs nicht mit, und du bekommst einen kryptischen "invalid tar file"-Fehler
   statt eines klaren Auth-Fehlers:

   ```
   //npm.pkg.github.com/:_authToken=<dein-token>
   always-auth=true
   ```

   **Yarn Berry (v2+)** — `.npmrc` wird komplett ignoriert. Scope/Registry in die projektbezogene
   `.yarnrc.yml` (sicher zu committen); Token in `~/.yarnrc.yml` oder per Env-Ersetzung:

   Projekt-`.yarnrc.yml`:

   ```yaml
   npmScopes:
     ivicos-gmbh:
       npmRegistryServer: 'https://npm.pkg.github.com'
       npmAlwaysAuth: true
   ```

   `~/.yarnrc.yml` (nicht committen):

   ```yaml
   npmScopes:
     ivicos-gmbh:
       npmAuthToken: '<dein-token>'
   ```

   Oder im Projekt mit Env: `npmAuthToken: '${NPM_AUTH_TOKEN}'`.

2. Installiere ganz normal:

   ```json
   "@ivicos-gmbh/widget-sdk": "^0.2.0"
   ```

   Echte Semver-Bereiche funktionieren hier — das ist eine echte Registry, kein reiner Git-SHA-Pin.

**Alternative: gepinnte Git-Abhängigkeit.** Falls du kein GitHub-Packages-Token einrichten willst, kannst du
dieses Repo weiterhin direkt über Git konsumieren, gepinnt auf einen Tag oder Commit-SHA:

```json
"@ivicos-gmbh/widget-sdk": "git+ssh://git@github.com/ivicos-GmbH/widget-sdk.git#<tag-oder-sha>"
```

Der kompilierte `lib/`-Output ist in diesem Repo committet (wird nicht bei der Installation gebaut), gerade
damit das unter npm, yarn und pnpm unabhängig von der Installationsmethode identisch funktioniert — pnpm
blockiert insbesondere Lifecycle-Skripte von Abhängigkeiten (`prepare`/`postinstall`) standardmäßig als Schutz
vor Supply-Chain-Angriffen, was sonst stillschweigend einen Build-bei-Installation-Schritt überspringen und dich
mit einem "module not found"-Fehler zurücklassen würde, der auf den ersten Blick nichts mit pnpm zu tun hat. Hier
gibt es nichts zu bauen; die Dateien sind bereits vorhanden.

### Schnellstart

Lauffähige Beispiele liegen in [`examples/`](examples) — darunter ein komplettes Widget in einer
einzigen HTML-Datei ohne Build-Schritt.

```ts
import { WidgetSDK } from '@ivicos-gmbh/widget-sdk';

const sdk = new WidgetSDK();

// widgetId MUSS exakt der ID entsprechen, unter der du dieses Widget registrierst (siehe unten) - eine
// Abweichung hier ist der häufigste Grund, warum ein Widget stillschweigend nie gerendert wird.
const context = await sdk.init({ widgetId: 'my-widget' });

document.body.textContent = `Hallo, ${context.displayName}`;

sdk.onContextChange((context) => {
    // Theme, Sprache oder Raum haben sich geändert (z. B. hat die Person den Raum gewechselt)
});

sdk.onVisibilityChange((visible) => {
    if (!visible) {
        // Polling/Animation pausieren - das Widget-Panel ist im Hintergrund, nicht geschlossen
    }
});

// Die Größe bestimmt der Host: Dein Widget bekommt einen Bereich fester Größe, in dem deine
// eigene Seite ganz normal scrollt. Dafür musst du nichts aufrufen - siehe "Zur Größe deines
// Widgets" weiter unten.
```

`sdk.init()` löst sich auf, sobald der Host den Handshake abgeschlossen **und** den ersten Kontext gesendet hat
— du musst nicht separat auf beides warten. Antwortet der Host nie (falsche `widgetId`, Seite nicht tatsächlich
als registriertes Widget eingebettet usw.), lehnt `init()` nach 10 Sekunden mit einer aussagekräftigen
Fehlermeldung ab, statt endlos zu hängen.

### Das `WidgetContext`-Objekt

Alles, was du bekommst, vollständig:

```ts
interface WidgetContext {
    theme: 'light' | 'dark';
    locale: string;        // z. B. "en", "de"
    campusId: string;
    areaId?: string;       // vorhanden, wenn in einem bestimmten Bereich eingebettet
    displayName: string;   // Anzeigename der betrachtenden Person
    avatar?: string;       // optionale Avatar-Bild-URL der betrachtenden Person
    status?: string;       // Präsenz: 'available' | 'away' | 'busy' | 'out-of-office' | 'on-the-phone'
    room?: {               // der Raum, in dem die betrachtende Person gerade ist
        id: string;
        name: string;
        type: 'personal' | 'common';  // ein persönlicher Raum (der eigene oder der einer Kollegin oder eines Kollegen) oder ein gemeinsamer Raum
    };
}
```

Das ist die gesamte Oberfläche. Keine User-ID, keine E-Mail, kein Auth-Token, kein Bearer-Credential
irgendeiner Art, kein Zugriff auf irgendeine ivCampus-API. Braucht dein Widget ein Backend, ist es **dein
eigenes Backend** — die Widget-Seite spricht mit welchem Server auch immer du kontrollierst, mit welchem
Auth-Modell auch immer du dafür baust; ivCampus ist an dieser Stelle nicht involviert.

`status` (und `avatar`) werden genauso aktualisiert wie der Rest des Kontexts — über `onContextChange`-Pushes
und `getContext()`/den aufgelösten Wert von `init()` — es gibt keine separate Presence-API.

`room` ist genau dann abwesend, wenn der Host noch keinen Raum kennt. Jede Platzierung liegt in einem Raum —
entweder in einem persönlichen Raum, dem eigenen oder dem einer Kollegin oder eines Kollegen (`type: 'personal'`),
oder in einem gemeinsamen Raum (`type: 'common'`). Wechselt die Person den Raum, kommt der neue `room`-Wert über `onContextChange`; ein
gesonderter Abruf ist nicht nötig und auch nicht möglich.

### Den Kontext nutzen

Alles Folgende erfordert **keine Berechtigung, keine Zustimmungsabfrage und keinen Scope**. Es gibt
nichts zu beantragen und keine API aufzurufen: Der Host pusht diese Felder an jedes freigegebene
Widget, für alle identisch, und `init()` reicht sie dir durch. Was nicht am `WidgetContext` steht,
kann kein Widget bekommen.

**Die betrachtende Person.**

```ts
const context = await sdk.init({ widgetId: 'my-widget' });

context.displayName;  // "Jane Doe" - kann leer sein, solange der Host ihn noch auflöst
context.avatar;       // "https://.../avatar.png", oder undefined, wenn kein Bild gesetzt ist
context.status;       // 'available' | 'away' | 'busy' | 'out-of-office' | 'on-the-phone', oder undefined
```

**Es gibt keine User-ID.** `displayName` ist eine Beschriftung, kein Identifier: nicht eindeutig,
nicht stabil, und zwei Personen im selben Raum können denselben tragen. Nutze ihn niemals als
Schlüssel für Speicherung, Analytics oder irgendetwas, das eine Person über Sessions hinweg
wiedererkennen muss. Braucht dein Widget eine belastbare Identität, muss es diese selbst gegenüber
deinem eigenen Backend herstellen — ivCampus liefert keine.

**Der Raum.**

```ts
if (!context.room) {
    // Der Host hat noch keinen Raum im Zugriff. Selten - zeige einen neutralen Zustand statt abzustürzen.
    return;
}

context.room.id;    // stabiler Identifier dieses Raums, für alle darin gleich - nur als Key für gemeinsame Raumdaten
context.room.name;  // Anzeigename, z. B. "Team Standup". Fällt vor dem Laden auf die id zurück.
context.room.type;  // 'personal' | 'common'
```

`room.id` *ist* stabil — ein raumbezogenes Widget (Notizzettel, Umfrage, Warteschlange) kann seine
eigene Backend-Speicherung darauf schlüsseln. `room.type` sagt dir, in welcher Art von Raum die
Person ist: `'personal'` ist der persönliche Raum von jemandem, in dem auch andere sein können, und
`'common'` ein gemeinsamer Raum. Wessen persönlicher Raum es ist, kann ein Widget nicht erkennen: Der
Kontext enthält keine User-ID. Auf dem persönlichen Dashboard ist `room` der Raum, in dem die Person
gerade ist: ihr eigener, der persönliche Raum einer Kollegin oder eines Kollegen (`'personal'`) oder
ein gemeinsamer Raum (`'common'`). Es ist nicht unbedingt ihr eigener. Das gilt für jede Platzierung:
`room.id` ist für alle im Raum gleich, speichere darunter also nie Daten, die nur einer Person gehören,
sonst sehen andere sie im selben Raum. Zeige allen im Raum dieselben Inhalte; `room.type` kann die
Darstellung ändern, ist aber kein Grund, private Inhalte zu zeigen:

```ts
if (context.room) {
    // 'personal' ist der persönliche Raum von jemandem, nicht unbedingt der eigene: Alle hier sehen das.
    const label = context.room.type === 'personal' ? 'Persönlicher Raum' : 'Gemeinsamer Raum';
    render(label, sharedAgenda(context.room.id));
}
```

**Auf Änderungen reagieren.** Der gesamte Kontext wird erneut gepusht, sobald sich irgendein Teil
davon ändert — am häufigsten, weil die Person in einen anderen Raum gewechselt ist. Es gibt keinen
Aufruf zum Neuladen; abonniere stattdessen und behandle den Callback als einzige Quelle der Wahrheit:

```ts
let currentRoomId: string | undefined = context.room?.id;

const unsubscribe = sdk.onContextChange((next) => {
    if (next.room?.id !== currentRoomId) {
        currentRoomId = next.room?.id;
        loadDataFor(currentRoomId);   // Raumwechsel - neu laden
    }
});
```

Jede `on*`-Methode gibt eine Unsubscribe-Funktion zurück; rufe sie auf, wenn deine View verschwindet.

**Zwei Einschränkungen, die du kennen solltest, bevor du darauf aufbaust:**

- `theme` ist als `'light' | 'dark'` typisiert, der Host sendet aktuell aber immer `'light'` —
  ivCampus hat noch keinen Dark Mode. Lies das Feld trotzdem aus, statt hart zu kodieren, damit dein
  Widget mitzieht, sobald sich das ändert; der Dark-Pfad lässt sich heute allerdings nicht testen.
- `campusId` und `areaId` identifizieren die Organisation und den Bereich, in dem das Widget
  eingebettet ist. Es sind opake Strings, brauchbar als Scoping-Schlüssel für deine eigene
  Speicherung — mehr nicht; es gibt keine ivCampus-API, an die du sie übergeben könntest.

### API-Referenz

`new WidgetSDK()` — einmal pro Seite konstruieren. Alles Folgende ist eine Methode auf dieser Instanz.

| Methode | Rückgabe | Hinweise |
|---|---|---|
| `init(options)` | `Promise<WidgetContext>` | Meldet das Widget an und löst mit dem ersten Kontext auf. Muss vor allem anderen aufgerufen werden. Lehnt ab, wenn der Host den Handshake nicht innerhalb von 10 s abschließt oder danach nicht innerhalb von weiteren 10 s den ersten Kontext sendet. Ein zweiter Aufruf wirft. |
| `init({ backFace: true })` | | Teilt dem Host mit, dass dieses Widget zusätzlich eine Rückseite unter `<deine iframe-URL>/backside` bereitstellt, damit er die Umdrehen-Schaltfläche anbietet. |
| `init({ displayModes })` | | Kündigt die Anzeigemodi an, die dieses Widget darstellen kann, damit der Host die Vergrößern-Schaltfläche anbietet (siehe [Anzeigemodi](#anzeigemodi)). |
| `getContext()` | `WidgetContext \| null` | Der zuletzt empfangene Kontext. `null`, bis `init()` sich auflöst — nimm bevorzugt den Wert aus `init()`. |
| `onContextChange(fn)` | `() => void` | Ruft `fn(context)` bei jedem Kontext-Push. Gibt eine Unsubscribe-Funktion zurück. |
| `onVisibilityChange(fn)` | `() => void` | Ruft `fn(visible)`, wenn das Widget-Panel in den Hintergrund gerät oder wieder erscheint. Hintergrund heißt **nicht** geschlossen — Polling und Animation pausieren, nicht abbauen. Gibt eine Unsubscribe-Funktion zurück. |
| `onSessionEnding(fn)` | `() => void` | Ruft `fn()` kurz bevor das Widget abgebaut wird. Die letzte Gelegenheit, ungesicherten Zustand zu schreiben. Gibt eine Unsubscribe-Funktion zurück. |
| `openUrl(url)` | `Promise<OpenUrlStatus>` | Bittet den Host, `url` in einem neuen Tab zu öffnen — dein Widget selbst darf das nicht (siehe [Links aus deinem Widget öffnen](#links-aus-deinem-widget-öffnen)). Löst mit `'opened'`, `'blocked'` oder `'denied'` auf; eine Ablehnung ist eine Antwort, keine Exception. Wirft nur bei Fehlgebrauch: Aufruf, bevor `init()` sich aufgelöst hat (vor dem Handshake kennt das SDK die Origin des Hosts noch nicht), oder eine leere URL. Antwortet der Host gar nicht (ein älterer Host kennt die Nachricht nicht), löst der Aufruf nach 5 s mit `'denied'` auf. |
| `supportsDisplayModes()` | `boolean` | Ob **dieser Platz** mehr als einen Anzeigemodus anbietet. Kommt aus dem Kontext des Hosts, nicht aus dem, was du angekündigt hast. |
| `getDisplayMode()` | `DisplayMode` | Der Anzeigemodus, den der Host zuletzt bestätigt hat. `'default'`, bis er etwas anderes sagt. |
| `requestDisplayMode(mode)` | `void` | Bittet den Host um einen Anzeigemodus. Gibt bewusst nichts zurück: Die Antwort kommt bei `onDisplayModeChange` an, und der Host darf den Modus auch von sich aus ändern. Wirft nur, wenn er aufgerufen wird, bevor `init()` sich aufgelöst hat. |
| `onDisplayModeChange(fn)` | `() => void` | Ruft `fn(mode)` bei jedem Modus, den der Host bestätigt — auch bei solchen, um die niemand gebeten hat, und bei Ablehnungen, die als der Modus ankommen, den du schon hattest. Gibt eine Unsubscribe-Funktion zurück. |
| `reportResize(height)` | `void` | Ohne Wirkung auf das Layout: Der Host bestimmt die Größe selbst — siehe unten. Die Nachricht bleibt Teil des Protokolls und wird weiterhin gesendet, vom Host aber ignoriert. Nur noch aus Kompatibilitätsgründen vorhanden. |
| `destroy()` | `void` | Entfernt den Message-Listener, trennt den ResizeObserver und verwirft alle Listener. Aufrufen, wenn deine Seite das Widget ohne vollen Reload abbaut (etwa bei einem SPA-Routenwechsel). |

Ebenfalls aus dem Paket exportiert: `SDK_VERSION` (die Protokollversion dieses Builds) sowie die
Typen `WidgetContext`, `InitOptions`, `OpenUrlStatus` und `DisplayMode`.

**Zur Größe deines Widgets.** Die bestimmt der Host, nicht du. Dein Widget wird in einen Bereich
fester Größe eingebettet, und ist dein Inhalt höher, scrollt deine eigene Seite darin — genau wie in
jedem anderen eingebetteten iframe. Du musst dafür nichts tun und nichts melden.

Wie groß dieser Bereich ist, hängt vom Platz ab, an dem dein Widget läuft: auf dem Dashboard
aktuell rund 350×294 CSS-Pixel, im Raum die Größe des Anhang-Bereichs, die mit dem Fenster
variiert. Daraus folgen drei Dinge:

- **Gestalte responsiv.** Nimm die genannten Zahlen als heutigen Stand, nicht als Zusage.
- **Schalte dein eigenes Scrollen nicht ab.** `body { overflow: hidden }` ohne eigenen scrollbaren
  Bereich macht Inhalt unerreichbar, der sonst einfach scrollen würde.
- **`height: 100%` und `100vh` funktionieren** wie erwartet — dein Widget hat einen echten Viewport.

`init()` startet weiterhin einen `ResizeObserver` auf `document.body` und meldet die Höhe; der Host
verwendet sie nur nicht mehr fürs Layout. Frühere SDK-Versionen wurden gegen einen Host geschrieben,
der den iframe auf die gemeldete Höhe wachsen ließ — das ist nicht mehr der Fall.

**Ein fehlgeschlagenes `init()` behandeln.** `init()` lehnt ab, statt endlos zu hängen — fange das ab:

```ts
try {
    const context = await sdk.init({ widgetId: 'my-widget' });
    render(context);
} catch (err) {
    // Fast immer eine abweichende widgetId, oder die Seite wurde direkt statt eingebettet geöffnet.
    document.body.textContent = 'Diese Seite läuft als ivCampus-Widget.';
}
```

### Die Rückseite

Eine Widget-Karte im Dashboard lässt sich umdrehen. Vorne steht dein Widget. Hinten erklärst du es
— was es tut, wie man es benutzt, was deine Filter bedeuten, Links zu deiner eigenen
Dokumentation.

Liefere sie unter `/backside` aus, relativ zu der URL, die du registriert hast:

```
registrierte iframe-URL   https://example.com/my-widget
deine Rückseite           https://example.com/my-widget/backside
```

Und teile dem Host von der **Vorderseite** aus mit, dass es sie gibt:

```ts
const sdk = new WidgetSDK();
const context = await sdk.init({ widgetId: 'my-widget', backFace: true });
```

Ohne `backFace: true` erscheint nie eine Umdrehen-Schaltfläche — ein bestehendes Widget bleibt
also unberührt, bis es sich aktiv dafür entscheidet. Setzt du die Option, lieferst aber kein
`/backside` aus, sehen deine Nutzer auf der Rückseite deine 404-Seite; der Host kann das nicht
erkennen.

**Die Rückseite braucht dieses SDK nicht.** Eine statische HTML-Datei genügt. Willst du dort
ebenfalls Theme, Sprache oder den Namen der betrachtenden Person, rufe auch dort `init()` auf —
sie erhält denselben Kontext wie die Vorderseite.

**Die Anmeldung gehört nicht auf die Rückseite.** Lässt sich dein Widget ohne Konto nicht nutzen,
zeige deine Anmeldung auf der **Vorderseite** — das ist das Erste, was man sieht, und nach der
Anmeldung wird daraus dein Widget. Du darfst auch die Rückseite einer Anmeldung vorbehalten, es
ist deine Seite. Mach sie aber nie zum einzigen Weg hinein: Niemand hat einen Grund, dort zu
suchen.

**Was auf die Rückseite gehört:** Hinweise zur Nutzung, was dein Widget tut, Links zu deiner
Dokumentation oder deinem Support, optional eine Abmelden-Schaltfläche oder Einstellungen deines
Widgets.

**Was nicht:** deine eigentlichen Inhalte, alles, was man zum *Benutzen* des Widgets braucht, und
alles, was voraussetzt, gerade sichtbar zu sein. Der Host schickt beim Umdrehen an jede Seite ein
`visibility-change` — pausiere also dein Polling, wenn du weggedreht bist.

**Größe:** In einer Dashboard-Karte stehen der Rückseite etwa **294px** Höhe zur Verfügung (eine
350×350-Karte abzüglich ihrer 56px hohen Kopfzeile). Das reicht für einen Hinweistext und ein,
zwei Links. Für ein mehrstufiges Formular reicht es nicht.

### Zustand zwischen deinen beiden Seiten teilen

Deine Vorder- und Rückseite sind zwei getrennte Dokumente in zwei getrennten iframes — nicht zwei
Ansichten eines laufenden Skripts. Nichts im Arbeitsspeicher überträgt sich zwischen ihnen; nur
was diese Grenze tatsächlich überquert, tut das.

Brauchst du einen Zustand, auf den sich beide Seiten einigen — meistens „ist dieser Nutzer
angemeldet" — ist Speicher auf deiner eigenen Origin der Weg dorthin: deine Rückseite liegt
konstruktionsbedingt unter `/backside` auf derselben Origin wie deine Vorderseite, also ist
`localStorage` (oder ein Cookie), das eine Seite schreibt, für die andere sichtbar.

Zwei Dinge stolpern hier häufig:

**Einmaliges Lesen beim Laden reicht nicht.** Die Rückseite bleibt nach dem ersten Umdrehen
gemountet — sie wird nicht bei jedem Umdrehen neu erzeugt. Meldet sich der Nutzer also auf einer
Seite ab, während die andere noch offen ist, bemerkt diese es nicht, solange sie nicht zuhört.
Gleichen-Ursprungs-Geschwisterdokumente erhalten ein natives `storage`-Ereignis, sobald eines von
ihnen `localStorage` ändert — höre darauf, um live zu reagieren:

```ts
window.addEventListener('storage', (event) => {
    if (event.key === 'my-widget-signed-in') {
        // reagiere auf die Änderung der ANDEREN Seite - eigene Schreibvorgänge lösen dieses
        // Ereignis bei dir selbst nicht aus
    }
});
```

**Dein Widget ist auf einer fremden Seite eingebettet, sein Speicher kann also partitioniert oder
blockiert sein.** Browser schränken Speicher für ein iframe, dessen Top-Level-Seite eine andere
Site ist als die Origin des iframes, zunehmend ein — das trifft auf jedes Widget hier zu. Verhält
sich `localStorage` nicht wie erwartet, ist die standardbasierte Lösung die [Storage Access
API](https://developer.mozilla.org/en-US/docs/Web/API/Storage_Access_API):
`document.requestStorageAccess()`, aufgerufen aus einer echten Nutzerinteraktion (ein Klick, ein
Formular-Submit) — das iframe des Hosts trägt bereits das dafür nötige
`allow-storage-access-by-user-activation`-Sandbox-Token.

Nichts davon läuft über den Host. Der Host sieht, speichert oder leitet niemals etwas über den
Anmeldestatus deines Widgets weiter — er gibt dir nur das Umdrehen und die
`visibility-change`-Nachricht.

### Links aus deinem Widget öffnen

Ein `<a target="_blank">` oder ein `window.open()` aus deinem Widget heraus funktioniert nicht. Der
Host rendert jedes Widget in einem Sandbox-Iframe ohne das Token `allow-popups`, also lehnt der
Browser beides ab — ohne Fehler in deinem Code, nur mit dieser Meldung in der Konsole:

```
Blocked opening 'https://…/work_packages/2001' in a new window because the
request was made in a sandboxed frame whose 'allow-popups' permission is not set.
```

Das bleibt so. Stattdessen bittest du den Host, den Link zu öffnen — er ist nicht sandboxed und
öffnet ihn für dich:

```ts
button.addEventListener('click', async () => {
    const status = await sdk.openUrl(`https://dein-openproject.example.com/work_packages/${id}`);

    if (status === 'blocked') {
        // Der Popup-Blocker war es. Biete einen Link an, den die Person selbst klicken kann.
        showManualLink(id);
    }
    if (status === 'denied') {
        // Deine Konfiguration, nicht der Fehler der Nutzerin. In die Konsole, nicht ins UI.
        console.error('[mein-widget] Host hat das Öffnen der URL abgelehnt');
    }
});
```

`openUrl()` löst immer auf — mit einem von drei Status:

| `status` | Bedeutung | Was dein Widget tun sollte |
|---|---|---|
| `opened` | Der Host hat das Fenster geöffnet. | Nichts. |
| `denied` | Die Host-Policy hat abgelehnt: Origin nicht deklariert, nicht `https:`, oder keine Nutzerinteraktion aktiv. | Ein **Entwicklerfehler**. In die Konsole loggen. Zeig der Person keine erschreckende Meldung — sie hat nichts falsch gemacht. |
| `blocked` | Die Policy war einverstanden, der Popup-Blocker des Browsers nicht. | Zeig eine manuelle Schaltfläche („In OpenProject öffnen"), die die Person selbst klicken kann. |

Drei Dinge musst du dafür einhalten:

**Deklariere die Origin in deinem Manifest.** Nur Origins aus dem Feld `allowedOrigins` deiner
Einreichung dürfen geöffnet werden — siehe [Dein Widget einreichen](#dein-widget-einreichen). Die
eigene Origin deines Widgets ist immer erlaubt und muss nicht deklariert werden: Sie ist ohnehin
schon in deinem Frame geladen. Alles andere ergibt `denied`.

Musst du auf viele Subdomains deiner eigenen Domain verlinken (etwa eine Adresse pro Kunde), trage
deine Domain im Einreichungsformular im Feld „Alle Subdomains deiner Domain" ein; sie wird als
Platzhalter `https://*.example.com` in `allowedOrigins` gespeichert. Er deckt jede Subdomain von `example.com` in
jeder Tiefe ab (`kunde-a.example.com`, `a.b.example.com`), aber nicht `example.com` selbst — die
trägst du bei Bedarf als eigene Zeile ein. Pro Widget ist ein Platzhalter erlaubt, neben beliebigen
exakten Origins. Endungen, unter denen jeder registrieren oder hosten kann (`*.de`, `*.co.uk`,
`*.vercel.app`, `*.github.io`), werden abgelehnt.

**Rufe `openUrl()` aus einem Klick-Handler auf.** Der Host öffnet nur, solange eine echte
Nutzerinteraktion wirkt, und die ist nach wenigen Sekunden vorbei. Aus einem `setTimeout`, einem
`useEffect` oder dem Callback eines Daten-Ladevorgangs bekommst du zuverlässig `denied`. Das ist
Absicht: Es macht Popup-Spam physikalisch unmöglich, ohne dass irgendwo Zähler oder Limits
gepflegt werden müssten.

**Warte auf `init()`.** Vor dem Handshake kennt das SDK die Origin des Hosts noch nicht und würde
die URL an `'*'` senden — deshalb wirft `openUrl()` dort, statt sie ungezielt hinauszuschicken. In
der Praxis ist das kein Thema: Du wartest ohnehin auf `init()`, bevor du irgendetwas renderst, das
sich klicken lässt.

### Anzeigemodi

Eine Dashboard-Karte gibt einem Widget rund 350×294 Pixel. Für eine Liste — Arbeitspakete,
Tickets, Termine — ist das ein Vorgeschmack, keine Übersicht. Ein Widget kann ankündigen, dass es
auch ein vergrößertes Layout darstellt; der Host bietet der Nutzerin dann eine Schaltfläche zum
Umschalten an:

```js
const sdk = new WidgetSDK();
await sdk.init({ widgetId: 'my-widget', displayModes: ['default', 'expanded'] });

sdk.onDisplayModeChange((mode) => {
    // Wenn das hier läuft, hat der Host den iframe bereits neu dimensioniert.
    document.documentElement.dataset.displayMode = mode;
});
```

**Die Schaltfläche zeichnet der Host, nicht du.** `displayModes` anzukündigen ist das gesamte
Opt-in; eine eigene Schaltfläche bedeutet, dass die Nutzerin zwei sieht.

**Nimm lieber CSS als JavaScript.** Der Host ändert die Größe deines iframes, eine Media Query
erledigt die Arbeit also ganz ohne Nachrichten — und dieselbe Regel sorgt zugleich dafür, dass dein
Widget einen großen Platz im Raum gut nutzt, an dem gar kein Anzeigemodus beteiligt ist:

```css
@media (min-width: 620px) { .list { display: grid; grid-template-columns: 1fr 1fr; } }
```

Kündige `'expanded'` nur an, wenn sich dein Layout tatsächlich ändert. Ein Widget, das bei beiden
Größen gleich aussieht, bekommt eine Schaltfläche, die scheinbar nichts tut.

| Methode | Rückgabe | Bedeutung |
| --- | --- | --- |
| `init({ displayModes })` | — | Kündigt die Modi an, die dieses Widget darstellen kann. |
| `supportsDisplayModes()` | `boolean` | Bietet **dieser Platz** mehr als einen Modus an? |
| `getDisplayMode()` | `DisplayMode` | Der Modus, den der Host zuletzt bestätigt hat. |
| `requestDisplayMode(mode)` | `void` | Eine Bitte, keine Zusage. |
| `onDisplayModeChange(fn)` | `() => void` | Feuert bei jeder Bestätigung; gibt eine Unsubscribe-Funktion zurück. |

`supportsDisplayModes()` fragt nach dem Platz, nicht nach deinem Widget: Ein Platz im Raum ist
bereits groß und bietet nichts zum Umschalten. `requestDisplayMode()` gibt es, um zu vergrößern,
wenn die Nutzerin etwas in deinem Widget angeklickt hat — der Host entscheidet weiterhin, darf
ablehnen und darf dich jederzeit wieder verkleinern. Genau deshalb sollte nur
`onDisplayModeChange` dein Layout ändern.

**Ruf es aus einem Klick-Handler auf.** Der Host nimmt eine Anfrage nach einem Anzeigemodus nur im
Moment direkt nach einer echten Nutzeraktion an, dieselbe Regel wie bei
[`openUrl()`](#links-aus-deinem-widget-öffnen). Eine Anfrage aus einem Timer, einem Load-Handler oder
einem Promise, das lange nach dem Klick auflöst, wird ignoriert, und `onDisplayModeChange` feuert
mit dem unveränderten Modus.

### Hosting-Anforderungen

Jede HTTPS-URL, die du kontrollierst, funktioniert, mit drei harten Anforderungen:

1. **HTTPS, keine Ausnahmen.** Reine `http://`-URLs werden bei der Registrierung abgelehnt.
2. **Deine Seite muss das Einbetten in einen Frame erlauben.** Sendet dein Host eine restriktive
   `Content-Security-Policy: frame-ancestors`- oder `X-Frame-Options`-Header, verweigert der Browser
   stillschweigend das Rendern deines Widgets innerhalb von ivCampus — es wird kein Fehler angezeigt, es
   erscheint einfach nicht. Prüfe vor der Registrierung deine eigenen Response-Header:
   ```bash
   curl -sI https://deine-widget-url.example.com/ | grep -i "x-frame-options\|content-security-policy"
   ```
   Ist eine der beiden vorhanden und restriktiv, musst du sie für das Einbetten lockern. Die meisten
   einfachen statischen Hoster (GitHub Pages, Vercel, Netlify, S3, dein eigenes nginx ohne
   Zusatzkonfiguration) setzen diese standardmäßig nicht und funktionieren out of the box.
3. **Deine Origin wird bei der Freigabe festgeschrieben.** Die Origin, die du registrierst, wird
   beim Build von ivCampus in dessen eigenen `Content-Security-Policy: frame-src`-Header
   kompiliert. Eine Origin, die dort nicht steht, wird nicht gerendert — unabhängig davon, was in
   der Registry steht. Dein Widget später auf eine *andere* Origin umzuziehen, erfordert deshalb
   einen neuen ivCampus-Build und nicht nur eine Änderung am Manifest: Behandle deine Origin als
   langlebig und stimme jede Änderung mit [support@ivicos.eu](mailto:support@ivicos.eu) ab. Den
   Pfad innerhalb derselben Origin zu ändern, ist dagegen kostenlos.

Kein bestimmter Hosting-Anbieter ist erforderlich oder bevorzugt — nimm, was du bereits nutzt.
Eingebettet zu sein ändert außerdem, was deine Seite speichern und wie sie sich authentifizieren
kann — siehe [Cross-Origin-Einschränkungen](#cross-origin-einschränkungen).

### Cross-Origin-Einschränkungen

Dein Widget wird von deiner Origin ausgeliefert und in eine Seite eingebettet, die von der Origin
von ivCampus kommt — beide sind also immer cross-origin. **Das ist keine CORS-Frage.** Ob ein
Dokument in ein Iframe geladen werden darf, regeln die Framing-Regeln oben —
`frame-ancestors`/`X-Frame-Options` auf deiner Seite, `frame-src` auf der von ivCampus. Ein
`Access-Control-Allow-Origin`-Header auf deiner Widget-URL wird weder benötigt noch überhaupt
ausgewertet. (CORS gilt sehr wohl für `fetch()`-Aufrufe, die dein Widget an *dein eigenes* Backend
richtet, falls dieses auf einer anderen Origin liegt als die Widget-Seite. Das ist eine Sache
zwischen dir und deinem Server; ivCampus ist daran nicht beteiligt.)

Was Cross-Origin tatsächlich ändert, sind Speicherung und Authentifizierung.

**Deine Cookies sind Third-Party-Cookies.** Safari blockiert Cross-Site-Cookies vollständig; Firefox
und Chrome partitionieren sie nach Top-Level-Site. Ein Session-Cookie, das dein Backend setzt,
funktioniert einwandfrei, wenn du die URL deines Widgets direkt öffnest — und dann stillschweigend
nicht mehr, sobald dieselbe Seite innerhalb von ivCampus läuft. Das ist die häufigste Art, wie ein
Widget, das „in der Entwicklung lief“, im eingebetteten Zustand scheitert. Jedes Cookie, auf das du
angewiesen bist, muss mindestens `SameSite=None; Secure` sein — und selbst dann solltest du nicht
darauf zählen, dass Safari es mitsendet.

**`localStorage`, `sessionStorage` und IndexedDB sind partitioniert**, geschlüsselt nach
Top-Level-Site. Dein Widget bekommt durchaus echten Speicher — der Host gewährt `allow-same-origin`,
deine Seite behält also ihre eigene Origin statt einer opaken — aber es ist ein *separater Bucket*
als der, den dieselbe Seite nutzt, wenn jemand deine Website direkt besucht. Zustand wird nicht
übernommen, und dauerhaft ist er auch nicht.

**Die Storage Access API schränkt das ein, hebt es aber nicht auf.** Das Iframe des Hosts trägt das
`allow-storage-access-by-user-activation`-Sandbox-Token, `document.requestStorageAccess()` steht
Widgets also zur Verfügung — aber nur aus einer echten Nutzerinteraktion heraus (ein Klick, ein
Formular-Submit), und nur in Browsern, die die API überhaupt implementieren. Entwirf standardmäßig
für partitionierten Speicher; behandle eine gewährte Anfrage als etwas, das du dir nach einem Klick
zurückholst, nicht als etwas, das schon beim ersten gerenderten Frame deines Widgets vorhanden ist.
Das konkrete Muster dafür steht oben unter [Zustand zwischen deinen beiden Seiten
teilen](#zustand-zwischen-deinen-beiden-seiten-teilen).

**Ein interaktiver Login im Widget ist bewusst schwierig.** `allow-popups` wird nicht gewährt,
`window.open` ist also blockiert; `allow-top-navigation` ebenso wenig, du kannst die übergeordnete
Seite also nicht umleiten. Bleibt die Umleitung *innerhalb deines eigenen Iframes* — die
funktioniert, aber die meisten Identity-Provider (darunter Google und Microsoft) verweigern das
Framing grundsätzlich, sodass ein klassischer OAuth-Redirect zu ihnen schlicht nicht rendert.
[`openUrl()`](#links-aus-deinem-widget-öffnen) hilft hier nicht: Der Host öffnet mit `noopener`, das
geöffnete Fenster kann dir also nichts zurückmelden. Es ist ein Weg nach draußen, kein OAuth-Popup.

**Was du stattdessen tun solltest.** Bevorzuge ein Auth-Modell, das ohne interaktiven Login im Frame
auskommt: Halte Zugangsdaten für die Lebensdauer des Widgets im Speicher und stelle sie bei jedem
Laden neu her; behandle jedes Laden als Kaltstart. Denk daran, dass ivCampus dir keine
Nutzeridentität liefert, auf der du aufbauen könntest ([Den Kontext nutzen](#den-kontext-nutzen)) —
brauchst du eine belastbare, muss dein eigenes Backend dieses Problem außerhalb des Widgets lösen.

### Das Protokoll, falls du dieses SDK nicht verwendest

Manche Widgets sind einfach genug, dass man keinen Build-Schritt haben möchte. Du kannst dasselbe Protokoll
auch von Hand in reinem `<script>` implementieren — dieses SDK ist ein dünner Komfort-Wrapper, keine Black
Box. Die vollständigen Message-Formen:

**Beim Laden senden:**
```js
window.parent.postMessage(
    { source: 'ivicos-widget-sdk', type: 'ready', widgetId: 'my-widget', sdkVersion: 2, hasBackFace: true },  // oder SDK_VERSION importieren
    '*' // hier unvermeidbar - du kennst die Origin des Hosts noch nicht, und diese Nachricht enthält keine Geheimnisse
);
```

Das Feld `hasBackFace` ist optional und wird weggelassen, wenn das Widget keine Rückseite bereitstellt. Setzt du es auf `true`, lädt der Host die Rückseite von `<iframeUrl>/backside` — dabei bleiben Query-String und Hash erhalten.

**Auf die Antwort des Hosts warten und dessen Origin ab der ersten akzeptierten Nachricht fixieren:**
```js
let hostOrigin = null;
window.addEventListener('message', (event) => {
    if (event.source !== window.parent) return;
    const msg = event.data;
    if (!msg || msg.source !== 'ivicos-widget-host') return;

    if (hostOrigin === null) {
        hostOrigin = event.origin; // fixieren
    } else if (event.origin !== hostOrigin) {
        return; // alles von einer anderen Origin danach ablehnen, selbst wenn event.source noch passt
    }

    if (msg.type === 'handshake') {
        window.parent.postMessage({ source: 'ivicos-widget-sdk', type: 'handshake-ack', nonce: msg.nonce }, hostOrigin);
    }
    if (msg.type === 'context') {
        // msg.context ist das oben beschriebene WidgetContext-Objekt
    }
    if (msg.type === 'visibility-change') {
        // msg.visible: boolean
    }
    if (msg.type === 'session-ending') {
        // die Session des Widgets endet; aufräumen und auf die Zerstörung vorbereiten
    }
    if (msg.type === 'open-url-result') {
        // msg.requestId: die id, die du gesendet hast; msg.status: 'opened' | 'blocked' | 'denied'
    }
});
```

**Um eine externe URL zu öffnen, bitte den Host darum** (siehe [Links aus deinem Widget
öffnen](#links-aus-deinem-widget-öffnen) für das Warum und die Statuswerte). Erzeuge pro Anfrage
eine eigene `requestId`, damit du mehrere offene Anfragen auseinanderhalten kannst, und sende aus
einem echten Klick-Handler heraus:

```js
const requestId = crypto.randomUUID(); // Fallback, falls nicht verfügbar: `${Date.now()}-${Math.random().toString(36).slice(2)}`
window.parent.postMessage({ source: 'ivicos-widget-sdk', type: 'open-url', requestId, url: 'https://example.com/a' }, hostOrigin);
// Die Antwort kommt als 'open-url-result' mit derselben requestId zurück. Antwortet sie nie, ist
// der Host älter als diese Nachricht - behandle das nach ein paar Sekunden wie 'denied'.
```

Beide Nachrichten sind rein additiv: `SDK_VERSION` bleibt **2**. Ein Host, der `open-url` nicht
kennt, ignoriert es genau so still, wie er `resize` schon ignoriert.

**Um die Größe musst du dich nicht kümmern.** Der Host gibt deiner Seite einen Bereich fester Größe,
in dem sie ganz normal scrollt. Die `resize`-Nachricht gehört weiterhin zum Protokoll und wird
angenommen, aber ignoriert — senden musst du sie nicht:
```js
// Optional, ohne Wirkung auf das Layout:
window.parent.postMessage({ source: 'ivicos-widget-sdk', type: 'resize', height: document.body.scrollHeight }, hostOrigin);
```

Das Fixieren der Origin ist nicht optional — wird dieser Schritt übersprungen (z. B. indem jede Nachricht
akzeptiert wird, bei der `event.source === window.parent`), könnte jeder Code, den die Host-Seite später von
einer anderen Origin lädt, sich als der Host ausgeben. Genau das übernimmt das SDK automatisch für dich.

### Dein Widget einreichen

Du reichst ein Widget **einmal** ein, in der Testumgebung von ivCampus, in einer **Test-Organisation**,
die ivicos betreibt. Dort testest du es, dort gibt eine prüfende Person von ivicos es frei, und ivicos
bringt das freigegebene Widget anschließend in die Produktion. In die Produktion reichst du nie selbst ein.

1. **Zugang zur Test-Organisation.** Schreib an [support@ivicos.eu](mailto:support@ivicos.eu);
   ivicos macht dich zum Manager der Test-Organisation. Dort eingereichte Widgets sind für diese
   Organisation automatisch freigegeben, du kannst deines also sofort ausprobieren.

2. **Einreichen.** Öffne in der Test-Organisation **CAMPUS Konfiguration → Integrationen →
   Zusätzliche Widgets**, klick oben auf der Leiste **Deine Einreichungen** auf **Widget einreichen**
   und füll aus:

   | Feld | Einschränkung |
   |---|---|
   | Name | Freitext; wird als Name des Widgets in der Übersicht der Integrationen angezeigt |
   | Widget-ID | nur Kleinbuchstaben/Ziffern/Bindestriche, eindeutig über die gesamte Registry, und **nach der Einreichung unveränderlich** |
   | Widget-URL | deine HTTPS-Iframe-URL |
   | Version | muss wie `X.Y.Z` aussehen (z. B. `1.0.0`) |
   | Icon-URL | erforderlich; öffentlich erreichbare HTTPS-URL zu deinem Icon |
   | Beschreibung | Freitext, darf leer bleiben; erklärt, was das Widget tut, und erscheint im Info-Callout neben dem Namen in den Integrations-Einstellungen |
   | Placement | Raum, Persönliches Dashboard oder beides — mindestens eines ist erforderlich |
   | Webseite | optional; HTTPS-Link auf eine Seite, die erklärt, was dein Widget tut — siehe unten |
   | E-Mail für Prüfungs-Updates | optional; die E-Mails zu jeder Prüfungsentscheidung gehen dann an diese Adresse statt an die deines Kontos — siehe Schritt 4 |
   | Seiten, zu denen dieses Widget Nutzer weiterleiten darf (`allowedOrigins`) | optional; bis zu 10 reine `https:`-Origins (Schema, Host, optional Port — kein Pfad, keine Query, hier keine Wildcards: dafür ist das Feld darunter), die dein Widget über [`openUrl()`](#links-aus-deinem-widget-öffnen) öffnen darf |
   | Alle Subdomains deiner Domain | optional; eine Domain wie `example.com`; dein Widget darf dann jede Seite unter `https://*.example.com` öffnen. Gespeichert als `https://*.example.com` in `allowedOrigins`, zählt als einer der 10 Einträge |

   Die optionalen Felder stehen zusammen in einem eigenen Abschnitt unter den Pflichtfeldern. Der
   Abschnitt ist offen, wenn das Formular aufgeht, und du kannst ihn zuklappen.

   **Zur Webseite.** Bevor ein Manager dein Widget für seine gesamte Organisation aktiviert, will er
   wissen, was er da einschaltet. Genau dafür ist dieses Feld da: Gibst du eine Webseite an, wird der
   Name deines Widgets in der Übersicht der Integrationen zu einem Link auf diese Seite — dieselbe
   Stelle, an der auch Zammad auf seine eigene Seite verweist. Lässt du das Feld leer, bleibt der Name
   einfacher Text; es geht nichts kaputt, du verschenkst nur die Gelegenheit, dich zu erklären.

   Verweise dabei **nicht** auf deine Widget-URL. Diese Seite als eigenständige Seite zu öffnen ist die
   einzige Ansicht deines Widgets, die garantiert nicht funktioniert: `WidgetSDK.init()` bricht sofort
   ab, wenn `window.parent === window` ist, es gibt also weder Handshake noch Kontext. Der Manager sähe
   einen Ladezustand oder eine leere Karte. Eine kurze Seite, die in zwei Sätzen erklärt, was dein
   Widget tut, ist mehr wert als jede Demo, die nicht läuft.

3. **Testen.** Dein Widget hat jetzt den Status **Im Test (nur diese Organisation)**. Ein Manager der
   Test-Organisation aktiviert es in derselben Liste, und es wird für die Mitglieder dieser
   Organisation gerendert und nirgends sonst. Ändere es mit **Bearbeiten** so oft du willst; es
   bleibt im Test.

   **Deine Einreichungen** zeigt nur die Widgets, die du selbst eingereicht hast. Mit **Alle …
   ansehen** auf der Leiste öffnest du sie in einem Seitenbereich. Dort hat dein Widget im Test
   **Widget-Vorschau**, die es öffnet, ohne es in einem Bereich einzuschalten, und zwei Symbole:
   **Bearbeiten** (Stift) und **Löschen** (Papierkorb), das es aus der Test-Organisation und der
   Registry entfernt. Du kannst es danach mit derselben Widget-ID erneut einreichen. Zur Prüfung
   einreichen und löschen kannst nur du als die Person, die das Widget angelegt hat. Der Owner der
   Organisation kann es auch bearbeiten, mit dem Stift in der Liste der zusätzlichen Widgets;
   andere Manager nicht.

4. **Zur Prüfung einreichen.** Wenn es funktioniert, klick im Seitenbereich **Deine Einreichungen**
   auf seiner Karte auf **Zur Prüfung einreichen**. Es wechselt auf **In Prüfung** und wird nirgends
   gerendert, bis eine prüfende Person entscheidet:

   | Entscheidung | Ergebnis |
   |---|---|
   | Freigeben | **Freigegeben**: jede Organisation kann es aktivieren, in den registrierten Placements |
   | Ablehnen | zurück auf **Im Test (nur diese Organisation)**; korrigiere es und reiche es erneut zur Prüfung ein |

   Eine prüfende Person probiert dein Widget in einer Vorschau mit Platzhalterdaten aus („Preview
   user“, „Preview room“) statt mit den Daten echter Nutzer:innen. Es muss also auch mit diesen Werten
   funktionieren und gut aussehen.

   Die Prüfung erfolgt manuell. Du bekommst zu jeder Entscheidung eine E-Mail, bei Ablehnen und Sperren
   mit der Begründung der prüfenden Person im Wortlaut. Die E-Mails gehen an die Adresse deines Kontos.
   Wenn du beim Einreichen oder unter **Bearbeiten** das Feld **E-Mail für Prüfungs-Updates (optional)** ausfüllst,
   gehen sie stattdessen an diese; nur du siehst sie. Die E-Mails gehen immer an die Person, die das
   Widget angelegt hat. Dieselbe Adresse gilt auch, wenn ivicos das Widget in
   die Produktion bringt: Du bekommst dann eine weitere E-Mail. Die Freigabe in der Testumgebung sagt,
   dass das Widget für Kund:innen noch nicht live ist; erst diese zweite E-Mail sagt, dass es live ist.
   Du kannst die Adresse ändern, ohne dass das Widget zurück in den Test geht. Bleibt eine E-Mail aus, schau unter **Deine
   Einreichungen** nach, oder frag bei [support@ivicos.eu](mailto:support@ivicos.eu) nach.

5. **Produktion.** ivicos exportiert das freigegebene Widget aus der Testumgebung und importiert es in
   die Produktion. Du reichst es nicht ein zweites Mal ein.

6. **Ein freigegebenes Widget ändern.** Bearbeite es in der Test-Organisation. Beim Speichern geht es
   zurück auf **Im Test (nur diese Organisation)** und wird für alle anderen Organisationen erst nach
   einer erneuten Freigabe wieder gerendert: Plane Änderungen an einem Live-Widget also ein. Reiche es
   erneut zur Prüfung ein; nach der Freigabe importiert ivicos die neue Version in die Produktion, wo
   bis dahin die alte läuft. Die Widget-ID lässt sich nicht ändern: Eine andere ID ist ein anderes Widget.

Die Status, die du unter **Deine Einreichungen** und in der Liste der zusätzlichen Widgets siehst. Der
Seitenbereich gruppiert sie: ein Widget im Test unter **Braucht deine Aufmerksamkeit**, eines in
Prüfung unter **In Prüfung**, freigegebene und gesperrte unter **Entschieden**.

| Status | Bedeutung |
|---|---|
| Im Test (nur diese Organisation) | nur innerhalb der Test-Organisation nutzbar |
| In Prüfung | wartet auf eine prüfende Person; wird nirgends gerendert |
| Freigegeben | in der Testumgebung freigegeben, dort kann jede Organisation es aktivieren; live für Kund:innen, sobald ivicos es in die Produktion importiert |
| Gesperrt | von einer prüfenden Person zurückgezogen; wird nirgends gerendert, bis es wiederhergestellt ist |

Ein gesperrtes Widget wird überall dort nicht mehr gerendert, wo es aktiviert war (siehe
[Status — Bitte dies zuerst lesen](#status--bitte-dies-zuerst-lesen)).

**`allowedOrigins` wird von einem Menschen geprüft.** Das Feld ist keine Formalie: Mit der Freigabe
deines Widgets wird zugleich freigegeben, dass es Nutzer:innen an genau diese Origins schicken darf.
Jede Änderung an den Feldern des Widgets nach der Freigabe geht erneut durch die Prüfung. Nimm also lieber gleich alle Origins
auf, die du brauchst, statt sie später einzeln nachzureichen. Ein Platzhalter wird besonders genau
geprüft: Er muss auf einer Domain stehen, die dir gehört.

**Die eine Sache, die exakt stimmen muss: deine registrierte Widget-ID und die `widgetId`, mit der sich deine
Seite selbst ankündigt (in `sdk.init({ widgetId: '...' })`, oder der rohen `ready`-Nachricht, falls du das SDK
nicht verwendest), müssen Zeichen für Zeichen übereinstimmen.** Stimmen sie nicht überein, lädt das
Widget nicht: es läuft nach 10 Sekunden in einen Timeout mit einer generischen "this widget did not
respond"-Meldung. Das ist die häufigste Art, wie ein korrekt gebautes Widget kaputt erscheint — prüf
zuerst diese beiden Werte.

### Lokale Entwicklung

Der schnellste Start ist [`examples/hello-widget`](examples/hello-widget) — ein vollständiges
Widget in einer einzigen HTML-Datei, ohne Build-Schritt und ohne Abhängigkeiten. Hoste es,
registriere es, und du siehst die ganze Schleife laufen. `examples/sdk-widget` zeigt dasselbe
über dieses SDK. Details in [examples/README.md](examples/README.md).

Teste dein Widget gegen einen echten Host, bevor du es einreichst, statt blind zu debuggen:

1. Baue und hoste dein Widget dort, wo es letztendlich deployed werden soll (oder unter jeder beliebigen
   Wegwerf-HTTPS-URL — sie muss noch nicht der finale Ort sein).
2. Reiche es in der Test-Organisation ein, wie unter [Dein Widget einreichen](#dein-widget-einreichen)
   beschrieben. Dort wird es sofort gerendert.
3. Beobachte die eigene `onContextChange`-/Konsolenausgabe deines Widgets sowie die Network- und
   Console-Tabs der Browser-Devtools auf Handshake- oder Origin-Fehler.

### Sicherheitsmodell

- Läuft innerhalb eines `sandbox="allow-scripts allow-forms allow-same-origin
  allow-storage-access-by-user-activation"`-Iframes, den der Host kontrolliert. Das letzte Token
  erlaubt lediglich, dass dein Widget `document.requestStorageAccess()` aus einer echten
  Nutzerinteraktion heraus aufrufen darf (siehe [Zustand zwischen deinen beiden Seiten
  teilen](#zustand-zwischen-deinen-beiden-seiten-teilen)) — es gewährt sonst nichts zusätzlich.
  Insbesondere weiterhin **nicht** gewährt: Popups (`window.open` wird blockiert), Top-Level-Navigation
  der übergeordneten Seite und kein Zugriff auf ivCampus-Cookies/localStorage/DOM außerhalb deines eigenen
  Iframes.
- **Externe Links öffnet der Host, nicht dein Widget.** Das ist Absicht: Dein Widget erhält nie das
  Recht, Fenster zu öffnen — es darf nur darum bitten ([`openUrl()`](#links-aus-deinem-widget-öffnen)),
  und der Host prüft die Origin gegen dein `allowedOrigins` und öffnet nur während einer echten
  Nutzerinteraktion. Der Host löscht `window.opener`, bevor die Seite lädt, die Zielseite bekommt
  also keinerlei Handle zurück auf den Campus. Sie kann die Campus-Origin als Referrer sehen, aber
  nicht den Pfad.
- Erhält niemals die echten ivCampus-Zugangsdaten der Endnutzerin/des Endnutzers, in keiner Form.
- Alle Nachrichten werden gegen `event.source === window.parent` und, nach der ersten akzeptierten
  Nachricht, gegen eine fixierte erwartete Origin validiert — siehe
  [den Protokoll-Abschnitt](#das-protokoll-falls-du-dieses-sdk-nicht-verwendest) oben oder `src/sdk.ts` für
  die genaue Implementierung.

**Ein Sicherheitsproblem gefunden?** Bitte melde es vertraulich — [SECURITY.md](SECURITY.md)
beschreibt, was im Geltungsbereich liegt und wohin du schreibst. Bitte kein öffentliches Issue für
Sicherheitsfehler.

### Build (für Beiträge zum SDK selbst)

```bash
yarn install
yarn build   # tsc -> lib/ (echter ESM-Output - siehe Git-Historie, falls das je auf CJS zurückfällt)
yarn test    # type-checkt + lintet src/ und test/, führt dann die Vitest-Suite aus
```

`lib/` ist committet (siehe [Installation](#installation) für den Grund), was bedeutet, dass es sich **nicht**
automatisch neu erzeugt — änderst du etwas in `src/`, musst du `yarn build` ausführen und die resultierenden
Änderungen in `lib/` im selben Commit committen. Nichts schlägt laut fehl, wenn du es vergisst;
Konsument:innen bekommen einfach stillschweigend weiterhin den alten kompilierten Output. CI erzwingt dies bei
jedem Push/PR, indem ein frischer Build gegen das Committete verglichen wird.

---

## English

**Why Provide a Widget for ivCAMPUS?**
ivCAMPUS is the place where people collaborate effectively. Some compare ivCAMPUS to Microsoft Teams; others call it the logical, evolutionary next step beyond Slack. However you choose to categorize it, for administrative departments, it is the ultimate workplace of the future, offering a view of everything that matters: Colleagues, what’s happening in the office, and the status of key tools—from email, calendars, and tasks all the way to the most important information from your application—which either provides users with essential information right within a 350x350px widget or, based on the content displayed there, prompts them to switch to your application to get their work done. Together, we help users shape a productive workday. 

**What is a widget?**
SDK for building widgets that embed into [ivCampus](https://ivicos-campus.app) — inside a Room
or the Personal Dashboard. A widget is any page you host at your own HTTPS URL; ivCampus embeds
it in a sandboxed `<iframe>` and this SDK handles the handshake, context, and message transport
between your page and the host. The host decides the size.

This document is the complete guide for external developers: what a widget can and can't do,
how to build one, and how to get it live on a real ivCampus org.

### An important tip before you begin

This guide is detailed, but Coding-AI can read and understand it quickly and build a proof of concept in no time. This way, you can first test how your widget can be useful in ivCAMPUS without having to take action yourself right away. Give the AI the link to this page, tell it what function your widget should perform (e.g., display all tasks assigned to you and, on the widget’s back page, allow sorting by priority or creation date), and ask the AI to list all the data required to submit the widget using a “Copy” button. This way, your effort is minimal (based on experience, 5 minutes — 2 for the prompt and 3 for submitting and testing).

### Status — please read this first

This is an early phase of the widget system, with real constraints. Concretely:

- Widgets are **display-only**. They receive read-only display context (theme, locale, campus/area,
  the room they're in including its name and type, the viewer's display name, avatar, and coarse
  presence status) — and nothing else. There is no data API, no token and no scopes: everything a
  widget knows about ivCampus is in the context. Widgets also cannot write anything back to ivCampus.
  None of it requires a permission, a scope or a consent prompt: every approved widget receives
  exactly the same fields. See [Using the context](#using-the-context) for how to read them.
- There is **no self-serve publishing**. You test your widget in a testing organisation run by
  ivicos; every widget goes through manual review before anyone outside it can use it (see
  [Submitting your widget](#submitting-your-widget) below).
- **Approval is not permanent.** An approved widget can be suspended afterwards, which stops it
  rendering everywhere it was enabled. Treat disappearing as a normal state, not a crash.
- The SDK is published to **GitHub Packages**, not the public npm registry — see
  [Install](#install).

None of this is a bug that should be worked around; please just develop based on what's actually there. 
You'll see that it makes sense and works well for users.

### Install

Published to [GitHub Packages](https://github.com/features/packages) (npm-compatible), not
`registry.npmjs.org`. This means every consumer — public repo or not — needs a GitHub personal
access token, not just a package name; there's no anonymous `npm install` for GitHub Packages'
npm registry, even for public packages.

1. Configure the registry for your package manager. Generate a classic GitHub personal access
   token with the `read:packages` scope first. Keep the registry mapping (no secrets — safe to
   commit) separate from the auth token (never commit to a project-level file — use `~/.npmrc`/
   `~/.yarnrc.yml`, or an environment variable substitution).

   **npm / pnpm** — registry mapping in the project's `.npmrc` (safe to commit):

   ```
   @ivicos-gmbh:registry=https://npm.pkg.github.com
   ```

   Auth token only in `~/.npmrc` (do not commit):

   ```
   //npm.pkg.github.com/:_authToken=<your-token>
   ```

   For CI you may use a substitution in the project `.npmrc`
   (`//npm.pkg.github.com/:_authToken=${NPM_TOKEN}`) — the file may be committed, but the token
   itself must come from the environment.

   **Yarn Classic (v1)** — same registry mapping in the project `.npmrc`. Put auth and
   `always-auth=true` in `~/.npmrc`. Without `always-auth`, Yarn won't send the auth header when
   downloading the tarball, and you'll get a cryptic "invalid tar file" error instead of a clear
   auth failure:

   ```
   //npm.pkg.github.com/:_authToken=<your-token>
   always-auth=true
   ```

   **Yarn Berry (v2+)** — `.npmrc` is ignored entirely. Put scope/registry in the project's
   `.yarnrc.yml` (safe to commit); put the token in `~/.yarnrc.yml` or via env substitution:

   Project `.yarnrc.yml`:

   ```yaml
   npmScopes:
     ivicos-gmbh:
       npmRegistryServer: 'https://npm.pkg.github.com'
       npmAlwaysAuth: true
   ```

   `~/.yarnrc.yml` (do not commit):

   ```yaml
   npmScopes:
     ivicos-gmbh:
       npmAuthToken: '<your-token>'
   ```

   Or in the project with env: `npmAuthToken: '${NPM_AUTH_TOKEN}'`.

2. Install normally:

   ```json
   "@ivicos-gmbh/widget-sdk": "^0.2.0"
   ```

   Real semver ranges work here — this is a real registry, unlike a raw git-SHA pin.

**Alternative: pinned git dependency.** If you'd rather not set up a GitHub Packages token, you
can still consume this repo directly via git, pinned to a tag or commit SHA:

```json
"@ivicos-gmbh/widget-sdk": "git+ssh://git@github.com/ivicos-GmbH/widget-sdk.git#<tag-or-sha>"
```

The compiled `lib/` output is committed to this repo (not built on install), specifically so
this works identically under npm, yarn, and pnpm regardless of install method — pnpm in
particular blocks dependency lifecycle scripts (`prepare`/`postinstall`) by default as a
supply-chain safeguard, which would otherwise silently skip a build-on-install step and leave
you with a "module not found" error that has nothing obviously to do with pnpm. There's nothing
to build here; the files are already there.

### Quick start

Runnable examples live in [`examples/`](examples), including a complete widget in a single HTML
file with no build step.

```ts
import { WidgetSDK } from '@ivicos-gmbh/widget-sdk';

const sdk = new WidgetSDK();

// widgetId MUST exactly match the id you register this widget under (see below) - a
// mismatch here is the single most common reason a widget silently never renders.
const context = await sdk.init({ widgetId: 'my-widget' });

document.body.textContent = `Hello, ${context.displayName}`;

sdk.onContextChange((context) => {
    // theme, locale, or room changed under you (e.g. the user switched rooms)
});

sdk.onVisibilityChange((visible) => {
    if (!visible) {
        // pause polling/animation - the widget's panel is backgrounded, not closed
    }
});

// The host decides your size: your widget gets a fixed-size area, and your own page scrolls
// inside it. Nothing to call for that - see "About your widget's size" below.
```

`sdk.init()` resolves once the host has completed the handshake **and** pushed the first
context — you don't need to separately wait for both. If the host never responds (wrong
`widgetId`, page not actually embedded as a registered widget, etc.), `init()` rejects after
10 seconds with a descriptive error rather than hanging forever.

### The `WidgetContext` object

Everything you get, in full:

```ts
interface WidgetContext {
    theme: 'light' | 'dark';
    locale: string;        // e.g. "en", "de"
    campusId: string;
    areaId?: string;       // present when embedded inside a specific area
    displayName: string;   // the viewing user's display name
    avatar?: string;       // optional avatar image URL for the viewing user
    status?: string;       // presence: 'available' | 'away' | 'busy' | 'out-of-office' | 'on-the-phone'
    room?: {               // the room the viewer is in
        id: string;
        name: string;
        type: 'personal' | 'common';  // someone's personal room (the viewer's or a colleague's), or a shared one
    };
}
```

That's the entire surface. No user ID, no email, no auth token, no bearer credential of any
kind, no access to any ivCampus API. If your widget needs a backend, it's **your own backend** —
the widget page talks to whatever server you control, using whatever auth model you build for
it; ivCampus is not in that loop.

`status` (and `avatar`) update the same way the rest of the context does — via `onContextChange`
pushes and `getContext()`/the resolved value of `init()` — there's no separate presence API.

`room` is absent only if the host has no room in scope yet. Every placement is inside a room —
either someone's personal room, the viewer's own or a colleague's (`type: 'personal'`), or a
shared one (`type: 'common'`). When the user moves between rooms, the new `room` value arrives via
`onContextChange`; there is no separate call to fetch it, and no way to ask for more than this.

### Using the context

Everything below needs **no permission, no consent prompt and no scope**. There is nothing to
request and no API to call: the host pushes these fields to every approved widget, identically, and
`init()` hands them to you. If a field is not on `WidgetContext`, no widget can get it.

**The viewing user.**

```ts
const context = await sdk.init({ widgetId: 'my-widget' });

context.displayName;  // "Jane Doe" - can be an empty string while the host is still resolving it
context.avatar;       // "https://.../avatar.png", or undefined if they have no picture set
context.status;       // 'available' | 'away' | 'busy' | 'out-of-office' | 'on-the-phone', or undefined
```

**There is no user ID.** `displayName` is a label, not an identifier: it is not unique, not stable,
and two people in the same room can share one. Never use it as a key for storage, analytics, or
anything that has to recognise a person across sessions. If your widget needs a verifiable identity,
it has to establish that itself against your own backend — ivCampus does not provide one.

**The room.**

```ts
if (!context.room) {
    // The host has no room in scope yet. Rare, but render a neutral state rather than crashing.
    return;
}

context.room.id;    // stable id of this room, the same for everyone in it - a key for shared per-room data only
context.room.name;  // display name, e.g. "Team Standup". Falls back to the id before it loads.
context.room.type;  // 'personal' | 'common'
```

`room.id` *is* stable, so a per-room widget (a scratchpad, a poll, a queue) can key its own backend
storage on it. `room.type` tells you what kind of room the viewer is in: `'personal'` is someone's
personal room, which other people can be in too, and `'common'` is a shared room. A widget can't tell
whose personal room it is: the context has no user id. On the Personal Dashboard, `room` is where the
viewer is right now: their own room, a colleague's personal room (`'personal'`) or a shared room
(`'common'`). It is not necessarily their own. This holds wherever the widget is placed: `room.id` is
the same for everyone in that room, so never store data that belongs to one person under it, or others
will see it in the same room. Show everyone in the room the same content; `room.type` can change how
you present it, but it is no reason to show private content:

```ts
if (context.room) {
    // 'personal' is someone's personal room, not necessarily the viewer's: everyone here sees this.
    const label = context.room.type === 'personal' ? 'Personal room' : 'Shared room';
    render(label, sharedAgenda(context.room.id));
}
```

**Reacting to change.** The whole context is re-pushed whenever any part of it changes — most often
because the user walked into a different room. There is no call to re-fetch it; subscribe instead,
and treat the callback as your single source of truth:

```ts
let currentRoomId: string | undefined = context.room?.id;

const unsubscribe = sdk.onContextChange((next) => {
    if (next.room?.id !== currentRoomId) {
        currentRoomId = next.room?.id;
        loadDataFor(currentRoomId);   // the user moved rooms - reload
    }
});
```

Every `on*` method returns an unsubscribe function; call it when your view goes away.

**Two caveats worth knowing before you design around them:**

- `theme` is typed `'light' | 'dark'`, but the host currently always sends `'light'` — ivCampus has
  no dark mode yet. Read the field rather than hardcoding, so your widget follows along when that
  changes, but don't expect to be able to exercise the dark path today.
- `campusId` and `areaId` identify the organisation and the area the widget is embedded in. They are
  opaque strings, useful as scoping keys for your own storage, and nothing more — there is no
  ivCampus API you can pass them to.

### API reference

`new WidgetSDK()` — construct once per page. Everything below is a method on that instance.

| Method | Returns | Notes |
|---|---|---|
| `init(options)` | `Promise<WidgetContext>` | Announces the widget and resolves with the first context. Must be called before anything else. Rejects if the host fails to complete the handshake within 10s, or fails to follow it with a first context within a further 10s. Calling it twice throws. |
| `init({ backFace: true })` | | Tells the host this widget also serves a back face at `<your iframe URL>/backside`, so it offers the flip control. |
| `init({ displayModes })` | | Announces the display modes this widget can render, so the host offers the enlarge control (see [Display modes](#display-modes)). |
| `getContext()` | `WidgetContext \| null` | The most recently received context. `null` until `init()` resolves — prefer the value `init()` gives you. |
| `onContextChange(fn)` | `() => void` | Calls `fn(context)` on every context push. Returns an unsubscribe function. |
| `onVisibilityChange(fn)` | `() => void` | Calls `fn(visible)` when the widget's panel is backgrounded or shown again. Backgrounded is **not** closed — pause polling and animation, don't tear down. Returns an unsubscribe function. |
| `onSessionEnding(fn)` | `() => void` | Calls `fn()` shortly before the widget is torn down. Your last chance to flush unsaved state. Returns an unsubscribe function. |
| `openUrl(url)` | `Promise<OpenUrlStatus>` | Asks the host to open `url` in a new tab — your widget is not allowed to do that itself (see [Opening links out of your widget](#opening-links-out-of-your-widget)). Resolves with `'opened'`, `'blocked'` or `'denied'`; a refusal is an answer, not an exception. Throws only on misuse: calling it before `init()` has resolved (before the handshake the SDK doesn't know the host's origin yet), or an empty URL. If the host never answers (an older host doesn't know the message), the call resolves `'denied'` after 5s. |
| `supportsDisplayModes()` | `boolean` | Whether **this placement** offers more than one display mode. Read from the host's context, not from what you announced. |
| `getDisplayMode()` | `DisplayMode` | The display mode the host last confirmed. `'default'` until it says otherwise. |
| `requestDisplayMode(mode)` | `void` | Asks the host for a display mode. Returns nothing on purpose: the answer arrives at `onDisplayModeChange`, and the host may also change the mode on its own. Throws only if called before `init()` has resolved. |
| `onDisplayModeChange(fn)` | `() => void` | Calls `fn(mode)` on every mode the host confirms — including ones nobody asked for, and refusals, which arrive as the mode you already had. Returns an unsubscribe function. |
| `reportResize(height)` | `void` | Has no effect on layout: the host decides the size itself — see below. The message stays part of the protocol and is still sent, but the host ignores it. Kept for compatibility only. |
| `destroy()` | `void` | Removes the message listener, disconnects the resize observer, drops all listeners. Call it if your page tears the widget down without a full reload (an SPA route change, for instance). |

Also exported from the package: `SDK_VERSION` (the protocol version this build speaks) and the
`WidgetContext` / `InitOptions` / `OpenUrlStatus` / `DisplayMode` types.

**About your widget's size.** The host decides it, not you. Your widget is embedded in a
fixed-size area, and if your content is taller, your own page scrolls inside it — exactly like any
other embedded iframe. You don't have to do anything, or report anything, to get that.

How large that area is depends on where your widget runs: on the Dashboard it is currently around
350×294 CSS pixels; in a room it is the size of the attachment pane, which varies with the window.
Three things follow from this:

- **Design responsively.** Treat those numbers as today's state, not a promise.
- **Don't switch off your own scrolling.** `body { overflow: hidden }` without a scrollable area of
  your own makes content unreachable that would otherwise simply scroll.
- **`height: 100%` and `100vh` work** as you'd expect — your widget has a real viewport.

`init()` still starts a `ResizeObserver` on `document.body` and reports the height; the host just no
longer uses it for layout. Earlier SDK versions were written against a host that grew the iframe to
the reported height — that is no longer the case.

**Handling a failed init.** `init()` rejects rather than hanging forever, so wrap it:

```ts
try {
    const context = await sdk.init({ widgetId: 'my-widget' });
    render(context);
} catch (err) {
    // Almost always a widgetId mismatch, or the page opened directly instead of embedded.
    document.body.textContent = 'This page runs as an ivCampus widget.';
}
```

### The back face

A widget card in the dashboard can flip over. The front is your widget. The back is where you
explain it — what it does, how to use it, what your filters mean, links to your own docs.

Serve it at `/backside`, relative to the URL you registered:

```
registered iframe URL   https://example.com/my-widget
your back face          https://example.com/my-widget/backside
```

Then tell the host it exists, from the **front** page:

```ts
const sdk = new WidgetSDK();
const context = await sdk.init({ widgetId: 'my-widget', backFace: true });
```

Without `backFace: true` no flip control ever appears, so an existing widget is unaffected until
it opts in. If you set it but do not serve `/backside`, users will see your 404 page on the back
of the card — the host has no way to detect that.

**The back page does not need this SDK.** A static HTML file is fine. If you want the theme,
locale or the viewer's name there too, call `init()` from it as well and it receives the same
context the front does.

**Sign-in does not belong on the back face.** If your widget cannot be used without an account,
show your sign-in on the **front** — that is the first thing a user sees, and signing in there
turns the front into your widget. You are free to require a session on the back face as well; it
is your page. But never make the back face the only way in, because a user has no reason to look
there.

**What belongs on the back:** guidelines and usage notes, what your widget does, links to your
documentation or support, optionally a sign-*out* control or widget-specific settings.

**What does not:** your primary content, anything a user needs in order to *use* the widget, and
anything that assumes it is currently on screen. The host sends `visibility-change` to each face
as the card turns, so pause polling when you are flipped away.

**Size:** in a dashboard card the back face gets roughly **294px** of height (a 350×350 card less
its 56px header). That fits a block of guidance and a link or two. It does not fit a multi-step
form.

### Sharing state between your two faces

Your front and back pages are two separate documents in two separate iframes - not two views of
one running script. Nothing in memory carries over between them; only something that actually
crosses that boundary does.

If you need state both faces agree on - most commonly "is this user signed in" - storage on your
own origin is the way to do it: your back face lives at `/backside` on the same origin as your
front by construction, so `localStorage` (or a cookie) written by one face is visible to the
other.

Two things trip people up here:

**Reading it once at load isn't enough.** The back face stays mounted after the first flip - it
is not re-created on every flip - so if the user signs out on one face while the other is still
open, that other face won't notice unless it's listening. Same-origin sibling documents get a
native `storage` event whenever one of them changes `localStorage` - listen for it to react live:

```ts
window.addEventListener('storage', (event) => {
    if (event.key === 'my-widget-signed-in') {
        // react to the *other* face's change - your own writes don't fire this event on you
    }
});
```

**Your widget is embedded on someone else's page, so its storage may be partitioned or blocked.**
Browsers increasingly restrict storage for an iframe whose top-level page is a different site than
the iframe's own origin - which describes every widget here. If `localStorage` isn't behaving the
way you expect, the standards-based fix is the [Storage Access
API](https://developer.mozilla.org/en-US/docs/Web/API/Storage_Access_API):
`document.requestStorageAccess()`, called from a real user gesture (a click, a form submit) - the
host's iframe already carries the `allow-storage-access-by-user-activation` sandbox token needed
for it to work.

None of this is host-mediated. The host never sees, stores or forwards anything about your
widget's own sign-in state - it only ever gives you the flip and the `visibility-change` message.

### Opening links out of your widget

An `<a target="_blank">` or a `window.open()` from inside your widget does not work. The host
renders every widget in a sandboxed iframe without the `allow-popups` token, so the browser refuses
both — no error in your own code, just this in the console:

```
Blocked opening 'https://…/work_packages/2001' in a new window because the
request was made in a sandboxed frame whose 'allow-popups' permission is not set.
```

That is not going to change. Instead, ask the host to open the link — it is not sandboxed, and it
opens it for you:

```ts
button.addEventListener('click', async () => {
    const status = await sdk.openUrl(`https://your-openproject.example.com/work_packages/${id}`);

    if (status === 'blocked') {
        // The popup blocker did this. Offer a link the user can click themselves.
        showManualLink(id);
    }
    if (status === 'denied') {
        // Your configuration, not the user's mistake. Console, not UI.
        console.error('[my-widget] host refused to open the URL');
    }
});
```

`openUrl()` always resolves — with one of three statuses:

| `status` | What it means | What your widget should do |
|---|---|---|
| `opened` | The host opened the window. | Nothing. |
| `denied` | Host policy refused: origin not declared, not `https:`, or no user gesture in effect. | A **developer** error. Log it to the console. Don't show the user a scary message — they did nothing wrong. |
| `blocked` | Policy allowed it; the browser's popup blocker refused. | Show a manual affordance ("Open in OpenProject") the user can click themselves. |

Three things you have to get right for this:

**Declare the origin in your manifest.** Only origins listed in your submission's `allowedOrigins`
can be opened — see [Submitting your widget](#submitting-your-widget). Your widget's own origin is
always permitted and does not need declaring: it is already loaded in your frame, so opening it
exposes nothing new. Anything else answers `denied`.

If you need to link to many subdomains of your own domain (one address per customer, say), enter
your domain in the submission form's "All subdomains of your domain" field; it is stored as the
wildcard `https://*.example.com` in `allowedOrigins`. It covers every subdomain of `example.com` at any depth
(`customer-a.example.com`, `a.b.example.com`) but not `example.com` itself — list that on its own
line if you need it. One wildcard is allowed per widget, next to any number of exact origins.
Endings anyone can register or host under (`*.de`, `*.co.uk`, `*.vercel.app`, `*.github.io`) are
refused.

**Call `openUrl()` from a click handler.** The host only opens while a real user gesture is in
effect, and that lapses after a few seconds. From a `setTimeout`, a `useEffect` or a data-load
callback you will reliably get `denied`. That is deliberate: it makes popup spam physically
impossible without anyone maintaining counters or rate limits.

**Wait for `init()`.** Before the handshake the SDK doesn't know the host's origin yet and would
have to post the URL to `'*'`, so `openUrl()` throws there rather than sending it untargeted. In
practice this never comes up: you already await `init()` before rendering anything clickable.

### Display modes

A dashboard card gives a widget about 350x294 pixels. For a list — work packages, tickets,
appointments — that is a teaser. A widget can announce that it also renders an enlarged
layout, and the host will offer the user a control to switch:

```js
const sdk = new WidgetSDK();
await sdk.init({ widgetId: 'my-widget', displayModes: ['default', 'expanded'] });

sdk.onDisplayModeChange((mode) => {
    // The host has already resized the iframe by the time this runs.
    document.documentElement.dataset.displayMode = mode;
});
```

**The host draws the control, not you.** Announcing `displayModes` is the whole opt-in;
adding your own button means the user sees two.

**Prefer CSS to JavaScript.** The host resizes your iframe, so a media query does the work
with no messages at all — and the same rule then makes your widget use a large room
placement well, which no display mode is involved in:

```css
@media (min-width: 620px) { .list { display: grid; grid-template-columns: 1fr 1fr; } }
```

Announce `'expanded'` only if your layout actually changes. A widget that looks identical at
both sizes gets a control that appears to do nothing.

| Method | Returns | Meaning |
| --- | --- | --- |
| `init({ displayModes })` | — | Announces the modes this widget can render. |
| `supportsDisplayModes()` | `boolean` | Does this **placement** offer more than one mode? |
| `getDisplayMode()` | `DisplayMode` | The mode the host last confirmed. |
| `requestDisplayMode(mode)` | `void` | A request, not a guarantee. |
| `onDisplayModeChange(fn)` | `() => void` | Fires on every confirmation; returns an unsubscribe. |

`supportsDisplayModes()` asks about the placement, not about your widget: a room placement is
already large and offers nothing to switch to. `requestDisplayMode()` exists for expanding in
response to something the user clicked inside your widget — the host still decides, may
refuse, and may collapse you again at any time, which is why only `onDisplayModeChange`
should change your layout.

**Call it from a click handler.** The host accepts a display-mode request only in the moment right
after a real user gesture, the same rule as [`openUrl()`](#opening-links-out-of-your-widget). A
request from a timer, a load handler or a resolved promise long after the click is ignored, and
`onDisplayModeChange` fires with the unchanged mode.

### Hosting requirements

Any HTTPS URL you control works, with three hard requirements:

1. **HTTPS, no exceptions.** Plain `http://` URLs are rejected at registration time.
2. **Your page must allow being framed.** If your host sends a restrictive
   `Content-Security-Policy: frame-ancestors` or `X-Frame-Options` header, the browser will
   silently refuse to render your widget inside ivCampus — no error shown to the end user, it
   just won't appear. Before registering, check your own response headers:
   ```bash
   curl -sI https://your-widget-url.example.com/ | grep -i "x-frame-options\|content-security-policy"
   ```
   If either is present and restrictive, you'll need to relax it for embedding to work. Most
   plain static hosts (GitHub Pages, Vercel, Netlify, S3, your own nginx with no extra config)
   don't set these by default and work fine out of the box.
3. **Your origin is pinned at approval time.** The origin you register is compiled into
   ivCampus's own `Content-Security-Policy: frame-src` when the platform is built, so an
   origin that isn't on that list will not render no matter what the registry says. Moving
   your widget to a *different* origin after approval therefore needs an ivCampus rebuild,
   not just a manifest edit — treat your origin as long-lived, and coordinate any change with
   [support@ivicos.eu](mailto:support@ivicos.eu). Changing the path on the same origin is free.

No specific hosting provider is required or preferred — pick whatever you already use. Being embedded
also changes what your page can store and how it can authenticate — see
[Cross-origin constraints](#cross-origin-constraints).

### Cross-origin constraints

Your widget is served from your origin and embedded in a page served from ivCampus's, so the two are
always cross-origin. **This is not a CORS question.** Loading a document into an iframe is governed
by the framing rules above — `frame-ancestors`/`X-Frame-Options` on your side, `frame-src` on
ivCampus's — and no `Access-Control-Allow-Origin` header on your widget URL is needed or even looked
at. (CORS does apply to `fetch()` calls your widget makes to *your own* backend, if that backend
sits on a different origin than the widget page. That's between you and your server; ivCampus isn't
involved.)

What being cross-origin actually changes is storage and authentication.

**Your cookies are third-party cookies.** Safari blocks cross-site cookies outright; Firefox and
Chrome partition them by top-level site. A session cookie your backend sets works perfectly when you
open your widget's URL directly, and then silently doesn't when the identical page runs inside
ivCampus. This is the most common way a widget that "worked in development" fails once embedded. Any
cookie you depend on must at minimum be `SameSite=None; Secure` — and even then, don't count on
Safari sending it.

**`localStorage`, `sessionStorage` and IndexedDB are partitioned** by top-level site. Your widget
does get real storage — the host grants `allow-same-origin`, so your page keeps its own origin
rather than an opaque one — but it is a *separate bucket* from the one the same page uses when
someone visits your site directly. State does not carry across, and it isn't durable.

**The Storage Access API narrows this, but doesn't remove it.** The host's iframe carries the
`allow-storage-access-by-user-activation` sandbox token, so `document.requestStorageAccess()` is
available to widgets — but only from a real user gesture (a click, a form submit), and only in
browsers that implement the API at all. Design for partitioned storage as the default case; treat a
granted request as something you win back after a click, not something present before your widget
renders its first frame. See [Sharing state between your two faces](#sharing-state-between-your-two-faces)
above for the concrete pattern.

**Interactive login inside a widget is hard, by design.** `allow-popups` is not granted, so
`window.open` is blocked; `allow-top-navigation` is not granted either, so you can't redirect the
parent page. That leaves redirecting *within your own iframe*, which does work — but most identity
providers (Google and Microsoft among them) refuse to be framed at all, so a standard OAuth redirect
to them simply won't render. [`openUrl()`](#opening-links-out-of-your-widget) does not help here: the
host opens with `noopener`, so the opened window cannot report anything back to you. It is a way out,
not an OAuth popup.

**What to do instead.** Prefer an auth model that needs no interactive login in the frame: hold
credentials in memory for the widget's lifetime and re-establish them on each load, and treat every
load as a cold start. Remember that ivCampus gives you no user identity to build on
([Using the context](#using-the-context)) — if you need a verifiable one, that is a problem your own
backend has to solve outside the widget.

### The protocol, if you're not using this SDK

Some widgets are simple enough not to want a build step. You can implement the same protocol by
hand in plain `<script>` — this SDK is a thin convenience wrapper, not a black box. The full
message shapes:

**On load, send:**
```js
window.parent.postMessage(
    { source: 'ivicos-widget-sdk', type: 'ready', widgetId: 'my-widget', sdkVersion: 2, hasBackFace: true },  // or import SDK_VERSION
    '*' // unavoidable here - you don't know the host's origin yet, and this message carries no secrets
);
```

The `hasBackFace` field is optional and omitted entirely when the widget serves no back face. Set it to `true` and the host loads the back face from `<iframeUrl>/backside`, preserving any query string and hash.

**Listen for the host's reply, and pin its origin from the first accepted message:**
```js
let hostOrigin = null;
window.addEventListener('message', (event) => {
    if (event.source !== window.parent) return;
    const msg = event.data;
    if (!msg || msg.source !== 'ivicos-widget-host') return;

    if (hostOrigin === null) {
        hostOrigin = event.origin; // pin it
    } else if (event.origin !== hostOrigin) {
        return; // reject anything from a different origin after that, even if event.source still matches
    }

    if (msg.type === 'handshake') {
        window.parent.postMessage({ source: 'ivicos-widget-sdk', type: 'handshake-ack', nonce: msg.nonce }, hostOrigin);
    }
    if (msg.type === 'context') {
        // msg.context is the WidgetContext object described above
    }
    if (msg.type === 'visibility-change') {
        // msg.visible: boolean
    }
    if (msg.type === 'session-ending') {
        // the widget's session is ending; clean up and prepare for destruction
    }
    if (msg.type === 'open-url-result') {
        // msg.requestId: the id you sent; msg.status: 'opened' | 'blocked' | 'denied'
    }
});
```

**To open an external URL, ask the host** (see [Opening links out of your
widget](#opening-links-out-of-your-widget) for why, and for what the statuses mean). Generate a
fresh `requestId` per request so you can tell several in-flight answers apart, and send it from a
real click handler:

```js
const requestId = crypto.randomUUID(); // fallback where unavailable: `${Date.now()}-${Math.random().toString(36).slice(2)}`
window.parent.postMessage({ source: 'ivicos-widget-sdk', type: 'open-url', requestId, url: 'https://example.com/a' }, hostOrigin);
// The answer comes back as 'open-url-result' with the same requestId. If it never comes, the host
// predates this message - treat that as 'denied' after a few seconds.
```

Both messages are purely additive: `SDK_VERSION` stays at **2**. A host that doesn't know
`open-url` ignores it exactly as silently as it already ignores `resize`.

**You don't need to manage your size.** The host gives your page a fixed-size area to live in, and
your page scrolls inside it normally. The `resize` message is still part of the protocol and is
accepted, but ignored — you don't have to send it:
```js
// Optional, and has no effect on layout:
window.parent.postMessage({ source: 'ivicos-widget-sdk', type: 'resize', height: document.body.scrollHeight }, hostOrigin);
```

The origin-pinning step is not optional — skipping it (e.g. accepting any message where
`event.source === window.parent`) means any code the host page later loads from a different
origin could impersonate the host. This is exactly what the SDK does for you automatically.

### Submitting your widget

You submit a widget **once**, on ivCampus's test environment, in a **testing organisation** run by
ivicos. You test it there, an ivicos reviewer approves it there, and ivicos then brings the approved
widget to production. You never submit to production yourself.

1. **Get access to the testing organisation.** Write to [support@ivicos.eu](mailto:support@ivicos.eu);
   ivicos makes you a manager of the testing organisation. Widgets submitted there are approved for
   that organisation automatically, so you can try yours straight away.

2. **Submit it.** In the testing organisation, open **CAMPUS settings → Integration → Additional
   widgets**, click **Submit a widget** on the **Your submissions** strip at the top, and fill in:

   | Field | Constraint |
   |---|---|
   | Name | free text; shown as the widget's name in the integrations overview |
   | Widget ID | lowercase letters/numbers/hyphens only, unique across the whole registry, and **fixed once submitted** |
   | Widget URL | your HTTPS iframe URL |
   | Version | must look like `X.Y.Z` (e.g. `1.0.0`) |
   | Icon URL | required; publicly reachable HTTPS URL to your icon |
   | Description | free text, can be left empty; explains what the widget does, and appears in the info callout beside its name in the integration settings |
   | Placement | Room, Personal dashboard, or both — at least one is required |
   | Website | optional; https link to a page explaining what your widget does — see below |
   | Email for review updates | optional; the email about each review decision then goes to this address instead of your account's — see step 4 |
   | Sites this widget may send people to (`allowedOrigins`) | optional; up to 10 bare `https:` origins (scheme, host, optional port — no path, no query, no wildcards here: use the field below) your widget may open via [`openUrl()`](#opening-links-out-of-your-widget) |
   | All subdomains of your domain | optional; a domain such as `example.com`; your widget may then open any page under `https://*.example.com`. Stored as `https://*.example.com` in `allowedOrigins`, counts as one of the 10 entries |

   The optional fields sit together in their own section below the required ones. The section is
   open when the form opens, and you can collapse it.

   **About the website.** Before a manager switches your widget on for their whole organisation, they
   want to know what they are switching on. That is what this field is for: give a website and your
   widget's name becomes a link to it in the integrations list — the same place Zammad links to its own
   site. Leave it out and the name stays plain text; nothing breaks, you just give up the chance to
   explain yourself.

   Do **not** point it at your widget URL. Opened as a standalone page, that is the one view of your
   widget guaranteed not to work: `WidgetSDK.init()` throws immediately when `window.parent === window`,
   so there is no handshake and no context. The manager would see a loading state or an empty card. A
   short page explaining in two sentences what your widget does is worth more than a demo that doesn't
   run.

3. **Test it.** Your widget now has the status **Testing (this org only)**. A manager of the testing
   organisation turns it on in the same list, and it renders for that organisation's members and
   nowhere else. Change it as often as you like with **Edit**; it stays in testing.

   **Your submissions** lists only the widgets you submitted yourself. Click **View all** on the
   strip to open them in a side panel. There, a widget in testing has **Preview widget**, which opens
   it without turning it on in an area, and two icons: **Edit** (pencil) and **Delete** (bin), which
   removes it from the testing organisation and the registry. You can submit it again later with the
   same widget ID. Submitting for review and deleting are for you as the widget's creator. The
   organisation's owner can also edit it, with the pencil in the list of additional widgets; other
   managers can't.

4. **Submit it for review.** When it works, click **Submit for review** on its card in the **Your
   submissions** panel. It moves to **In review** and doesn't render anywhere until a reviewer decides:

   | Decision | Result |
   |---|---|
   | Approve | **Approved**: every organisation can turn it on, in the placements you registered for |
   | Deny | back to **Testing (this org only)**; fix it and submit it for review again |

   A reviewer tries your widget in a preview with placeholder data ("Preview user", "Preview room")
   instead of a real user's details, so it must still work and look right with those values.

   Review is manual. You get an email for every decision; for a denial or suspension it holds the
   reviewer's reason word for word. The emails go to your account address. If you fill in
   **Email for review updates (optional)** when you submit or under **Edit**, they go there instead, and only you can
   see it. The emails always go to whoever created the widget. The
   same address is used when ivicos brings the widget to production, where you get another email: an
   approval on the test environment says the widget isn't live for customers yet, and this is the one
   that says it is. Changing the address doesn't put the widget back in testing. If an email doesn't
   arrive, check **Your submissions**, or ask at [support@ivicos.eu](mailto:support@ivicos.eu).

5. **Production.** ivicos exports the approved widget from the test environment and imports it into
   production. You don't submit it a second time.

6. **Changing an approved widget.** Edit it in the testing organisation. Saving puts it back to
   **Testing (this org only)**, so it stops rendering for every other organisation until it is
   approved again: plan changes to a live widget. Submit it for review again; after the approval
   ivicos imports the new version into production, which keeps the old one until then. The Widget
   ID can't be changed: a different ID is a different widget.

The statuses you can see under **Your submissions** and in the list of additional widgets. The
panel groups them: a widget in testing under **Needs your attention**, one in review under **In
review**, and approved or suspended ones under **Decided**.

| Status | What it means |
|---|---|
| Testing (this org only) | usable only inside the testing organisation |
| In review | waiting for a reviewer; renders nowhere |
| Approved | approved on the test environment, where every organisation can turn it on; live for customers once ivicos imports it to production |
| Suspended | withdrawn by a reviewer; renders nowhere until restored |

A suspended widget stops rendering everywhere it was enabled (see
[Status — please read this first](#status--please-read-this-first)).

**`allowedOrigins` is reviewed by a human.** The field is not a formality: approving your widget is
also approving that it may send users to exactly those origins. Every change to the widget's fields
after approval goes through review again, so list every origin you need up front rather than adding them one at a time
later. A wildcard gets a closer look: it has to sit on a domain you own.

**The one thing to get exactly right: your registered Widget ID and the `widgetId` your page
announces itself as (in `sdk.init({ widgetId: '...' })`, or the raw `ready` message if not using
the SDK) must match, character for character.** If they don't, the widget won't load: it times out
after 10 seconds with a generic "this widget did not respond" message. This is the single most
common way a correctly-built widget appears broken — check those two values first.

### Local development

The fastest start is [`examples/hello-widget`](examples/hello-widget) — a complete widget in a
single HTML file, no build step and no dependencies. Host it, register it, and you can watch the
whole loop work. `examples/sdk-widget` does the same thing through this SDK. See
[examples/README.md](examples/README.md) for both.

Test your widget against a real host before submitting, rather than debugging blind:

1. Build and host your widget wherever you'll eventually deploy it (or any throwaway HTTPS URL —
   it doesn't need to be its final location yet).
2. Submit it in the testing organisation, as described in
   [Submitting your widget](#submitting-your-widget). It renders there right away.
3. Watch your widget's own `onContextChange`/console output, and the browser's devtools Network
   and Console tabs, for handshake or origin errors.

### Security model

- Runs inside a `sandbox="allow-scripts allow-forms allow-same-origin
  allow-storage-access-by-user-activation"` iframe the host controls. That last token only lets
  your widget call `document.requestStorageAccess()` from a real user gesture (see
  [Sharing state between your two faces](#sharing-state-between-your-two-faces)) — it grants
  nothing else. Still notably **not** granted: popups (`window.open` is blocked), top-level
  navigation of the parent page, and no access to any ivCampus cookie/localStorage/DOM outside
  your own iframe.
- **External links are opened by the host, not by your widget.** That is deliberate: your widget is
  never granted the right to open windows — it may only ask ([`openUrl()`](#opening-links-out-of-your-widget)),
  and the host checks the origin against your `allowedOrigins` and opens only during a real user
  gesture. The host clears `window.opener` before the page loads, so the opened page gets no handle
  back to the campus. It can see the campus origin as the referrer, but not the path.
- Never receives the end user's real ivCampus credentials, in any form.
- All messages are validated against `event.source === window.parent` and, after the first
  accepted message, a pinned expected origin — see [the protocol section](#the-protocol-if-youre-not-using-this-sdk)
  above, or `src/sdk.ts` for the exact implementation.

**Found a security problem?** Report it privately — see [SECURITY.md](SECURITY.md) for what is in
scope and where to send it. Please don't open a public issue for security bugs.

### Build (for contributing to the SDK itself)

```bash
yarn install
yarn build   # tsc -> lib/ (real ESM output - see git history if this ever regresses to CJS)
yarn test    # type-checks + lints src/ and test/, then runs the Vitest suite
```

`lib/` is committed (see [Install](#install) for why), which means it does **not** regenerate
itself automatically — if you change anything in `src/`, you must run `yarn build` and
commit the resulting changes in `lib/` in the same commit. Nothing will fail loudly if you
forget; consumers will just silently keep getting the old compiled output. CI enforces this on
every push/PR by diffing a fresh build against what's committed.
