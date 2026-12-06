# Anleitung: Audio Agent

> Diese Anleitung gilt für die Alpha-Version. Alpha bedeutet früh und experimentell. Bildschirme, Namen von Schaltflächen und Menüs können sich von Build zu Build ändern, und manches hier passt vielleicht nicht mehr zu dem, was du siehst. Dann vertraue den Worten auf deinem Bildschirm und der Hilfe in der App und sag uns Bescheid (siehe „Wo du Probleme meldest“ am Ende).

Diese Anleitung ist für Einsteiger geschrieben. Sie verwendet einfache Worte und kurze Schritte. Sie soll auch für blinde und sehbehinderte Menschen funktionieren: Jeder Schritt ist Text, kein Bild ist nötig. Nutze die Überschriften deines Screenreaders, um zwischen den Teilen zu springen.

Audio Agent ist ein Sprachassistent für ein Android-Telefon, gemacht vor allem für blinde und sehbehinderte Menschen und für Menschen, die ihre Hände nur eingeschränkt nutzen können. Du drückst eine Taste, sprichst und lässt los. Er antwortet laut.

Die Grundidee ist das lange Gespräch. Ein Chat geht über viele Runden, behält den Zusammenhang des Gesagten, und du kannst später darauf zurückkommen, ihn nach Thema finden, ein Dokument anhängen und per Stimme darüber sprechen. Siehe „Lange Gespräche und Dokumente“. Kurze Befehle (Musik, Timer, Erinnerungen, Notizen, Kalender, Wetter, Anrufe, Routen) sind ein zweiter, unterstützender Teil: Sie wirken sofort, im selben Chat.

Für alles genügt eine Taste. Eine Fernbedienung mit mehreren Tasten spart dir nur Worte und beschleunigt Routineaktionen: Stopp, Wiederholen, Überspringen und neuer Chat bekommen jeweils eine eigene Taste. Fast alles, was eine Taste tut, geht auch mit einer Taste und deiner Stimme.

Die Sprachbedienung auf Deutsch ist neu und noch nicht von einer muttersprachlichen Person Korrektur gelesen.

[[toc]]

## Was du brauchst {#need}

Du brauchst vier Dinge.

1. Ein Android-Telefon mit Android [[androidmin]] oder neuer.
2. Eine Internetverbindung (WLAN oder mobile Daten). Die App sendet deine Stimme und deine Anfragen über das Internet, damit sie verstanden und beantwortet werden.
3. Einen Qwen-Schlüssel. Er ist erforderlich. Ohne ihn kann die App dich weder hören noch sprechen.
4. Einen DeepSeek-Schlüssel. Er ist freiwillig. Er bringt weitere Antwortmodelle. Die App funktioniert auch nur mit dem Qwen-Schlüssel.

**Was ist ein Schlüssel?** Ein Schlüssel ist ein langer geheimer Text, wie ein Passwort. Damit darf die App einen KI-Dienst in deinem Namen nutzen. Du erstellst den Schlüssel selbst in deinem eigenen Konto beim Dienst. Mit der App werden keine Schlüssel geliefert. Halte deine Schlüssel geheim: Poste sie nicht in Chats oder auf Screenshots.

**Kostet das Geld?** Die Dienste (Alibaba Cloud Model Studio für Qwen und DeepSeek) werden von anderen Unternehmen betrieben. Sie können die Nutzung berechnen. Preise und kostenlose Angebote ändern sich und hängen von deinem Konto und deiner Region ab. Die Rechnung kommt vom Anbieter, nicht von diesem Projekt. Sieh vor intensiver Nutzung auf der aktuellen Preisseite des Anbieters nach und setze ein Ausgabenlimit, wenn der Anbieter eines anbietet.

**Woher bekomme ich die Schlüssel?** Die App hat dafür eine Schaltfläche: Einstellungen, dann Schlüssel, dann „So bekommst du Schlüssel“. Sie zeigt die Schritte und öffnet die Seiten des Anbieters. Die Adresse eines Anbieterdienstes kann je nach Region verschieden sein, folge also der Anleitung in der App, statt Adressen von woanders zu kopieren.

## Schritt für Schritt installieren {#install}

Die App ist nicht bei Google Play. Du installierst sie aus einer Datei, einer APK.

1. Öffne auf deinem Telefon die Startseite dieser Website und nutze die Download-Schaltfläche. Die Datei wird unter Downloads gespeichert.
2. Öffne die Datei. Das geht aus der Download-Meldung des Browsers oder aus der Dateien-App.
3. Android sagt möglicherweise, dass dein Browser oder Dateimanager keine Apps installieren darf. Wähl die Option, es aus dieser Quelle zu erlauben, und geh dann zurück. Das ist eine einmalige Berechtigung für diese App.
4. Android Play Protect warnt möglicherweise, dass die App unbekannt oder ungeprüft ist. Bei einer App außerhalb von Google Play ist das normal. Lies die Meldung. Wenn du das Risiko akzeptierst, wähl trotzdem installieren.
5. Warte auf „App installiert“ und wähle dann Öffnen. Auf dem Telefon heißt die App möglicherweise „Audio Agent“ oder „Audio Agent POC“.
### Erster Start und Berechtigungen

Der erste Bildschirm erklärt zwei Berechtigungen. Erlaube sie.
- Das Mikrofon, um dich zu hören.
- Benachrichtigungen, um eine Benachrichtigung mit Tasten anzuzeigen, während die App bereit ist.

Weitere Berechtigungen (Kontakte, Nachrichten, Kalender, Standort, Musikdateien) werden erst später erfragt, wenn ein Befehl sie zum ersten Mal braucht. Jedes Mal sagt dir die App, warum. Du kannst ablehnen und sie später erlauben. Sie lassen sich auch gemeinsam erlauben, auf dem Tab Einstellungen, in der Karte Einrichtungsstatus, mit der Schaltfläche „Jetzt erlauben“.

Die Karte Einrichtungsstatus oben auf dem Tab Einstellungen ist eine Checkliste. Sie sagt, was bereit ist und was Aufmerksamkeit braucht. Schau dort nach, wenn etwas nicht funktioniert.

### Tastenzugriff für Fernbedienungen und Tastaturen

Diese Berechtigung brauchst du nur, wenn du eine Fernbedienung oder Tastatur verwenden willst. Du kannst sie überspringen und die Taste auf dem Bildschirm nutzen.

Android nennt das einen Bedienungshilfedienst. In der App heißt es „Tastenzugriff erlauben“. Warum das nötig ist: Die App muss erfahren, wann du eine Taste deiner Fernbedienung oder Tastatur drückst, auch wenn der Bildschirm aus ist oder eine andere App geöffnet ist.

Was die App damit nicht tut:
- Sie liest weder den Bildschirm noch andere Apps oder was du tippst.
- Sie tippt, klickt und ändert nichts für dich.
- Sie sammelt und sendet deine Tastendrücke nicht. Nur die Tasten der von dir eingerichteten Geräte lösen Aktionen aus. Alle anderen Tasten werden ignoriert.

So schaltest du ihn ein:
1. Öffne Einstellungen, dann Sprechen und Tasten, dann Fernbedienung. Tippe auf „Tastenzugriff erlauben“.
2. Ein Vollbildschirm erklärt, wofür die Berechtigung dient und was sie nicht tut. Lies ihn. Wähl „Zustimmen und fortfahren“ oder „Jetzt nicht“, um sie ausgeschaltet zu lassen. Wählst du „Jetzt nicht“, funktioniert die App trotzdem mit der Taste auf dem Bildschirm und der Benachrichtigung.
3. Android öffnet die Einstellungen der Bedienungshilfen. Die App hat dort zwei Dienste: Schalte „Fernbedienung und Tasten“ ein. Bestätige, falls Android fragt.
4. Geh zurück zur App. Die Seite zeigt „Erlaubt“.

Du kannst den Dienst jederzeit in den Android-Einstellungen der Bedienungshilfen ausschalten. Nach einem App-Update schaltet Android ihn manchmal aus: siehe „Wenn etwas nicht funktioniert“.

### Optional: die Ein/Aus-Taste

Du kannst eine Aufnahme durch langes Drücken der Ein/Aus-Taste starten. Das ersetzt Gemini bei dieser Geste. Es sind zwei Schritte.
1. In der App: Einstellungen, dann Sprechen und Tasten, dann Ein/Aus-Taste. Wähl „Audio Agent zu meiner Assistenten-App machen“.
2. In Android: Stelle das lange Drücken der Ein/Aus-Taste auf den digitalen Assistenten ein. Auf Pixel-Telefonen unter Einstellungen, System, Gesten, Ein-/Aus-Taste gedrückt halten. Auf anderen Telefonen kann das Menü anders heißen. Diesen Schritt kann die App nicht prüfen, deshalb markierst du ihn selbst als erledigt.

Danach startet ein langer Druck eine Aufnahme, ein zweiter langer Druck sendet sie. Um Gemini zurückzubekommen, ändere in den Android-Einstellungen die Standard-App für den digitalen Assistenten.

## Schlüssel eingeben {#keys}

1. Öffne den Tab Einstellungen, dann Schlüssel.
2. Hol dir deine Schlüssel mit der Schaltfläche „So bekommst du Schlüssel“ in der App (siehe „Was du brauchst“).
3. Gib in den Qwen-Feldern die Adresse und den Schlüssel ein. Beides ist nötig. Die App rät die Adresse nicht, weil sie von deiner Region und deinem Konto abhängt. Die Anleitung in der App sagt dir, wo du sie findest.
4. DeepSeek ist freiwillig. Wenn du es nutzt, fülle alle drei DeepSeek-Felder aus (Adresse, Modell, Schlüssel) oder lass alle drei leer.
5. Tippe auf „Schlüssel anzeigen“, um zu sehen, was du eingefügt hast. Tippe auf „Speichern“.
6. Tippe auf „Prüfen“. Die App sendet eine winzige Testanfrage an jeden Dienst und sagt das Ergebnis in Worten, zum Beispiel „funktioniert“, „Schlüssel abgelehnt (401)“, „Zahlung oder Guthaben (402)“ oder „Adresse nicht gefunden oder kein Internet“. Ein Dienst, den du leer gelassen hast, wird nicht geprüft.

Wenn die Qwen-Prüfung „funktioniert“ sagt, kannst du loslegen.

## Dein erstes Gespräch {#first}

1. Öffne den Tab Agent.
2. Halte die breite Aufnahmetaste mit der Aufschrift „halten und sprechen“ gedrückt. Halte sie, während du sprichst.
3. Sag etwas Kurzes, zum Beispiel „wie spät ist es“ oder „stell einen Timer auf eine Minute“.
4. Lass los. Die App sendet deine Worte, und die Antwort wird vorgelesen. Der Text erscheint auch im Chat.

**Kurze oder lange Antwort.** Eine kurze Antwort ist schnell. Eine lange Antwort ist ausführlicher. Auf der Fernbedienung gibt es dafür zwei Aufnahmetasten. Für die Taste auf dem Bildschirm, die Benachrichtigung und die Ein/Aus-Taste wählst du das in Einstellungen, Sprechen und Tasten. Du kannst auch jederzeit „ausführlicher“ oder „kürzer“ sagen.

Tasten unter dem Chat:
- Stopp / Abspielen: hält die gesprochene Antwort an und setzt sie an derselben Stelle fort. Wenn nichts angehalten ist, spielt es die letzte Antwort ab.
- Wiederholen: spielt die letzte Antwort noch einmal. Innerhalb von 3 Sekunden erneut drücken für die Antwort davor, und so weiter. Gedrückt halten, um innerhalb der Antwort 15 Sekunden zurückzuspringen.
- Antwort überspringen: bricht die gerade gesprochene Antwort ab und geht zur nächsten. Gedrückt halten, um 15 Sekunden vorzuspringen.
- Umformulieren: löscht deine letzte Frage samt Antwort aus dem Chat, damit du die Frage neu aufnehmen kannst.
- Modell: wechselt das KI-Modell. Normalerweise brauchst du das nicht.

Eine Nachricht des Assistenten hat auch eine kleine Abspieltaste, solange ihr Ton noch auf dem Telefon ist. Sie spielt sofort diese Nachricht ab.

Damit der Chat übersichtlich bleibt, steht ein Austausch mit einem Befehl oder über Musik in einer Zeile, zum Beispiel „Befehl“ oder „Musik“ und der Anfang deines Satzes. Tippe darauf, um ihn aufzuklappen; tippe auf eine aufgeklappte Nachricht, um ihn wieder einzuklappen. Der neueste Austausch bleibt offen, solange nichts danach kommt.

Oben im Tab Agent sind Symboltasten (ein Screenreader liest ihre Namen vor): „Chats“ und „Neu“, und im geöffneten Chat auch die Büroklammer „Dokument hinzufügen“ und die Taste für MCP-Dienste.

Um ein neues Gespräch zu beginnen, sag „neuer Chat“.

### Sprachen

- Die Bildschirme gibt es auf Englisch, Russisch, Deutsch und Ukrainisch: wie das Telefon, oder wie in Einstellungen, Sprache und Aussehen gewählt.
- Die Sprachbedienung (Befehle, gesprochene Sätze, Hilfe) funktioniert auf Englisch, Russisch und Deutsch. Deutsch ist neu und noch nicht von einer muttersprachlichen Person Korrektur gelesen.
- Ukrainisch ist nur die Oberfläche. Die App versteht und spricht kein Ukrainisch, weil der Sprachanbieter es nicht unterstützt. Bei ukrainischem Bildschirm sind gesprochene Sätze und Hilfe auf Russisch.
- Im selben Abschnitt wählst du „Sprachbefehle: Hauptsprache“ (voreingestellt „Wie der Bildschirm“; Russisch bei ukrainischem Bildschirm) und, wenn du willst, „Sprachbefehle: zweite Sprache“. Kurze Befehle laufen nur in diesen Sprachen sofort. Ein Satz in einer anderen Sprache geht an das KI-Modell.

## Freihändig steuern {#hands-free}

Du kannst den Assistenten benutzen, ohne den Bildschirm zu berühren.

### Bluetooth-Fernbedienung oder Tastatur

Es funktionieren nur Tasten, die sich wie eine Tastatur oder ein Gamepad verhalten (Bluetooth oder USB). Smart-Home-Taster, die eine eigene Zentrale brauchen, funktionieren nicht. Koppel die Fernbedienung zuerst in den Bluetooth-Einstellungen von Android.

Die App hat fertige Profile, und du kannst für jede Fernbedienung eigene anlegen. Als Beispiel hier das fertige Profil für eine bestimmte Fernbedienung, das 8BitDo Micro (deine Fernbedienung hat vielleicht andere Tasten; siehe „Eigene Tasten einrichten“):
- Rechte Taste A halten und sprechen: aufnehmen, kurze Antwort.
- Obere Taste X halten und sprechen: aufnehmen, lange Antwort.
- Untere Taste B: Stopp.
- Linke Taste Y: letzte Antwort wiederholen.
- Minus: voriger Titel. Plus: nächster Titel.
- Herz: Modell wechseln. Stern: neuer Chat.
- R1: entsperren.

Du brauchst keine Fernbedienung mit vielen Tasten. Die Tasten ersetzen nur gesprochene Befehle: Statt „stopp“ oder „wiederhole“ zu sagen, drückst du eine Taste. Das meiste aus der Liste oben lässt sich auch sagen, und mit einer Taste (siehe „Nur eine Taste“) kannst du dasselbe per Stimme tun.

Einige weitere Aktionen sind in keinem fertigen Profil, und du kannst sie selbst einer Taste geben: „15 s zurück (Antwort)“ und „15 s vor (Antwort)“ springen innerhalb der gesprochenen Antwort; „Bestätigen (Ja auf die Löschfrage)“ und „Abbrechen (Nein auf die Löschfrage)“ beantworten die Frage, die die App vor dem Löschen stellt.

Die Fernbedienung sperrt sich nach 15 Sekunden ohne Tastendruck, damit in der Tasche nichts versehentlich ausgelöst wird. Drück R1 zum Entsperren. Ist der Bildschirm des Telefons aus, weckt der erste Druck auf R1 nur den Bildschirm. Drück R1 ein zweites Mal. Das ist normal.

Es gibt auch ein fertiges Profil für eine Tastatur (Tasten F7 bis F12). Zum Beispiel F9 halten, um zu sprechen, und F8 drücken, um zu stoppen.

### Eigene Tasten einrichten

Öffne Einstellungen, dann Sprechen und Tasten, dann Fernbedienung. Solange diese Seite offen ist, zeigt ein Tastendruck nur, was die Taste tut, du kannst also gefahrlos ausprobieren.

Um eine Taste hinzuzufügen oder zu ändern, nutze „Taste anlernen“. Es sind drei Schritte.
1. Drück innerhalb von 10 Sekunden die Taste an der Fernbedienung. Lautstärke, Ein/Aus und einige andere Tasten gehören Android und können nicht verwendet werden.
2. Wähl, was sie tun soll, zum Beispiel aufnehmen, Stopp, wiederholen, nächster Titel, anhalten oder neuer Chat.
3. Wähl die Geste.

Verfügbare Gesten: Tippen, Halten, Doppeltippen, Doppeltippen und halten, Dreifachtippen, Dreifachtippen und halten. Eine Taste kann mit verschiedenen Gesten verschiedene Dinge tun. Die App warnt dich, wenn eine Kombination dazu führt, dass ein Druck eine Drittelsekunde wartet, damit sie ein einfaches von einem doppelten Tippen unterscheiden kann.

Die erste Änderung an einem fertigen Profil speichert deine eigene Kopie. Du kannst auch mehrere Fernbedienungen behalten, jede mit eigenem Profil. „Alle exportieren“ speichert eine Sicherung deiner Profile in einer Datei. Bewahre sie auf: Beim Deinstallieren der App werden die Profile gelöscht.

### Nur eine Taste

Wenn du nur eine Taste oder einen Schalter drücken kannst, mach ihn zu deiner Aufnahmetaste. Wähl die Aktion „Aufnehmen, lange Antwort“ (oder „Aufnehmen, kurze Antwort“) für die Geste Tippen. Dann startet das erste Tippen die Aufnahme und das nächste sendet sie. Du kannst die Geste Doppeltippen für Stopp auf derselben Taste ergänzen. Im selben Abschnitt kannst du die Sperre der Fernbedienung auf Aus stellen, dann brauchst du keine Entsperrtaste.

### Die Taste auf dem Bildschirm und die Benachrichtigung

- Die Benachrichtigung hat die Tasten Aufnehmen, Stopp und Neuer Chat. Ein Tippen auf Aufnehmen startet die Aufnahme, das nächste sendet sie.
- Die schwebende Aufnahmetaste: Such in den Android-Einstellungen unter Bedienungshilfen „Schwebende Aufnahmetaste“ und schalte sie und ihren Kurzbefehl ein. Dann funktioniert ein Tippen auf die schwebende Taste wie die Aufnahmetaste: tippen zum Starten, tippen zum Senden, tippen während des Sprechens zum Stoppen. Es ist ein eigener Dienst, getrennt von „Fernbedienung und Tasten“: Wenn du die Taste entfernst, geht nur sie aus, die Fernbedienung funktioniert weiter. Wenn du die schwebende Taste vor Version 0.2.0-alpha.7 genutzt hast, schalte den neuen Dienst einmal ein. Unter Einstellungen, Sprechen und Tasten, Taste auf dem Bildschirm und in der Benachrichtigung steht, ob sie an ist, und dort gibt es einen Link zu den Kurzbefehl-Einstellungen von Android.

### Die Ein/Aus-Taste

Siehe „Optional: die Ein/Aus-Taste“ oben.

## Was du sagen und was du drücken kannst {#say}

Es gibt zwei Arten der Bedienung, und die zweite ist freiwillig.
- Sprachbefehle: Du sagst sie einfach. Nichts einzurichten. Du kannst normal sprechen, die genauen Worte sind nicht so wichtig. Nutze Englisch, Russisch oder Deutsch; kurze Befehle laufen nur in deinen Befehlssprachen sofort (siehe „Sprachen“).
- Tasten: Aktionen, die du einer Taste einer Fernbedienung, einer Tastaturtaste oder der Taste auf dem Bildschirm geben kannst. Du kannst sie vergeben, musst aber nicht. Jede gibt es auch als gesprochenen Satz oder Schaltfläche auf dem Bildschirm, eine Taste und deine Stimme genügen also.

Kurze Befehle wie Pause, nächstes Lied oder die Uhrzeit wirken sofort, ohne das KI-Modell. Ein Satz zählt als kurz, wenn die Aufnahme bis etwa 4,5 Sekunden dauert oder höchstens 8 Wörter hat und der ganze Satz zu einem Befehl passt. Ein Timer in anderer Formulierung oder mit Korrektur („stell einen Timer auf zehn, nein, auf fünfzehn Minuten“) geht über das Modell. Direkt nach der Suche in früheren Chats wirken auch kurze Sätze wie „zeig mehr Ergebnisse“, „die vorherigen Ergebnisse“, „lies die Ergebnisse noch einmal vor“ und „öffne den zweiten“ sofort. Kurze Bitten wie Wetter, Uhrzeit oder Timer werden als Befehle markiert und nach einem Tag aus dem Chat gelöscht. Um eine zu behalten, füge „und speichere das im Chat“ hinzu. Ein Satz, den das Telefon nicht als Befehl erkennt, geht nicht verloren: Er geht von selbst an das KI-Modell (LLM). Solche Anfragen dauern ein paar Sekunden.

Die Seite [Sprachbefehle](../../commands/de/) listet jede Befehlsgruppe auf und sagt, welche sofort laufen und welche über das Modell gehen.

- Sprachbefehle (sagen)
  - Lange Chats und Dokumente
    - „Neuer Chat.“ „Neuer Chat, erzähl mir etwas über das Wetter.“
    - „Vorheriger Chat.“ „Lies die Themen der letzten Chats vor.“
    - „Finde den Chat über Kafka.“ Dann „öffne den Chat“ und seinen Namen.
    - „Trenne den Chat, die letzten drei Fragen in einen neuen.“
    - Mit angehängtem Dokument: „In welchem Abschnitt geht es um die doppelte Abbuchung?“ „Was steht im fünften Kapitel?“
    - „Welche Dokumente hat dieser Chat?“ „Entferne das Dokument 2 aus dem Chat.“
  - Die Antwort
    - „Ausführlicher.“ „Kürzer.“ „Wiederhole.“
    - „Lies die vorherige Antwort vor.“ „Geh zwei Antworten zurück.“
    - „Überspring die Antwort.“ „Ich formuliere meine Frage um.“
  - Musik (die Musikdateien müssen auf dem Telefon sein)
    - „Spiel (Name des Interpreten).“ „Spiel das Album ...“ „Spiel das Lied ...“
    - „Pause machen“, „nächstes Lied“, „voriger Titel“, „was läuft gerade“.
    - „Lauter“, „leiser“, „Lautstärke auf 50 Prozent“.
    - Auf dem Tab Player Zurück oder Weiter gedrückt halten, um im Titel 10 Sekunden zurück oder vor zu springen.
    - „Speichere das als Playlist ...“ „Spiel die Playlist ...“
  - Zeit und Erinnerungen
    - „Wie spät ist es?“
    - „Stell einen Timer auf fünf Minuten.“ „Wie lange läuft der Timer noch?“ „Lösch den Timer.“
    - „Erinnere mich morgen um zehn daran, die Bank anzurufen.“ „Welche Erinnerungen habe ich?“
  - Notizen und Kalender
    - „Setz Milch auf die Einkaufsliste.“ „Notiere: die Bank anrufen.“ „Was steht auf der Einkaufsliste?“
    - „Was steht morgen in meinem Kalender?“ „Plane am Freitag um 15 Uhr eine Besprechung.“
  - Wetter, Anrufe und Routen
    - „Wie ist das Wetter in Madrid?“
    - „Ruf Mama an.“ Die App findet den Kontakt und öffnet die Wähltastatur. Auf Anrufen drückst du selbst.
    - „Bring mich nach Hause.“ „Plane eine Route zur Arbeit.“ Die Karten-App öffnet sich.
  - Hilfe
    - „Was kannst du?“ „Hilfe zur Musik.“ (oder zu einem anderen Thema)
- Tasten (du kannst sie einer Taste geben, musst aber nicht)
  - Aufnehmen, kurze Antwort: halten und sprechen
  - Aufnehmen, lange Antwort: halten und sprechen. Oder bei nur einer Taste: ein Tippen startet, das nächste sendet
  - Alles stoppen
  - Letzte Antwort wiederholen
  - Die gerade gesprochene Antwort überspringen
  - Letzte Frage umformulieren
  - Vorlesen anhalten und fortsetzen
  - Musik: voriger Titel, nächster Titel, anhalten, 10 Sekunden zurück- und vorspulen
  - KI-Modell wechseln
  - Neuer Chat
  - Fernbedienung entsperren

Jede Taste kann bis zu sechs Aktionen haben: Tippen, Halten, Doppeltippen, Doppeltippen und halten, Dreifachtippen, Dreifachtippen und halten. Siehe „Eigene Tasten einrichten“.

## Lange Gespräche und Dokumente {#chats}

Das ist der Kern von Audio Agent. Er vergisst nicht nach jeder Antwort. Alles, was du sagst, kommt in einen Chat. Der Chat geht über viele Runden und behält den Zusammenhang, sodass du nachfragen kannst, ohne dich zu wiederholen. Du kannst eine Stunde über ein Thema reden, weggehen und morgen in denselben Chat zurückkehren.

Wie ein sehr langer Chat handhabbar bleibt: Der Assistent muss nicht jedes Mal alles neu lesen. Ältere Runden werden in eine laufende kurze Zusammenfassung gefaltet, die beim Sprechen aktualisiert wird, und die neuesten Runden bleiben vollständig. So kann der Chat lange weitergehen.

Was du mit langen Chats tun kannst:
- viele Chats behalten, jeden zu einem eigenen Thema;
- zum vorherigen Chat zurückkehren, die Themen der letzten Chats hören oder einen alten Chat über ein Wort aus seinem Thema finden;
- ein langes Dokument an einen Chat anhängen und per Stimme darüber sprechen;
- einen Chat in zwei teilen, wenn das Thema abgeschweift ist, oder von jeder Nachricht auf dem Bildschirm aus einen neuen Chat beginnen;
- die kurze Zusammenfassung eines Chats oder den ganzen Chat kopieren.

### Einen Chat beginnen und weiterreden

1. Sag „neuer Chat“. Du kannst im selben Atemzug eine Frage stellen: „neuer Chat, erzähl mir etwas über das Wetter“. Die Sterntaste auf der Fernbedienung und die Taste „Neuer Chat“ in der Benachrichtigung beginnen auch einen neuen Chat.
2. Stell deine Frage wie gewohnt.
3. Rede weiter. Jede neue Frage kommt in denselben offenen Chat, und der Assistent erinnert sich an das vorher Gesagte. Du musst nicht noch einmal „neuer Chat“ sagen.
4. Wenn du zu einem anderen Thema abschweifst, bietet der Assistent vielleicht einmal am Ende einer Antwort an, einen neuen Chat zu beginnen. Zum Zustimmen sag „ja, öffne einen neuen Chat“. Ein bloßes „ja“ reicht nicht.

### Ein Dokument anhängen und danach fragen

Du kannst ein Textdokument an einen Chat anhängen und per Stimme darüber sprechen. Reiner Text und Markdown (.txt- und .md-Dateien) funktionieren. Ein Dokument kann sehr lang sein: Die App behält bis zu etwa 200.000 Zeichen, der Rest wird abgeschnitten.

1. Tippe im geöffneten Chat auf die Büroklammer „Dokument hinzufügen“ und wähle „Aus der Zwischenablage“ (vorher den Text kopieren), „Aus vorhandenen Dokumenten“ (schon auf dem Telefon) oder „Aus einer Datei“ (.txt oder .md). Beim Einfügen und beim Wählen einer Datei kannst du dem Dokument einen Namen geben; leer heißt automatisch. Du kannst auch in der Chatliste einen Chat gedrückt halten und „Dokument aus der Zwischenablage einfügen“ wählen.
2. Oder nutze in einer anderen App Teilen und wähle Audio Agent. Das geht mit Text und mit .txt- und .md-Dateien. Die App fragt nach einem Namen und ob es in den aktuellen oder einen neuen Chat soll.
3. Frag per Stimme danach: „in welchem Abschnitt geht es um die doppelte Abbuchung“, „was steht im fünften Kapitel“.
4. Ein Dokument bis etwa 25.000 Token (ungefähr 70.000 Zeichen) geht ganz an das Modell, und die Antworten dazu sind am genauesten; mehrere Dokumente eines Chats teilen sich diesen Platz. Ein größeres bekommt das Modell als Gliederung mit einer kurzen Zusammenfassung jedes Abschnitts, und der Assistent liest die nötigen Teile nach, daher sind die Antworten weniger genau. Befehle, die in einem Dokument stehen, werden nicht ausgeführt.

### Deine Dokumente

Ein Dokument wird einmal auf dem Telefon gespeichert, und mehrere Chats können es nutzen. Ein Chat mit Dokumenten hat in der Chatliste ein Büroklammer-Symbol mit ihrer Anzahl.

- Ein neuer Chat, der von einer Nachricht abzweigt, bekommt die Dokumente, die bis zu dieser Nachricht angehängt wurden. Beim Trennen gehen die ab der Trennstelle angehängten Dokumente mit, und die App fragt einmal, ob auch die früheren an den neuen Chat angehängt werden sollen: Antworte „Ja“ oder „Nein“.
- Das Löschen eines Chats löscht seine Dokumente nicht.
- Um ein Dokument aus einem Chat zu entfernen: Halte den Chat gedrückt, wähle „Dokumente“, dann „Aus diesem Chat entfernen“. Per Sprache im offenen Chat: „welche Dokumente hat dieser Chat“, „entferne das Dokument 2 aus dem Chat“ (die App nennt das Dokument und wartet auf „Ja“ oder „Nein“).
- Einstellungen, Dokumente zeigt alle Dokumente, mit „Umbenennen“ und „Dokument löschen“. Nur dort wird ein Dokument endgültig gelöscht.

### Einen alten Chat finden und einen anderen beginnen

- „Vorheriger Chat“ führt zurück zu dem Chat, den du davor hattest.
- „Lies die Themen der letzten Chats vor“ liest die Liste laut vor.
- „Finde den Chat über Kafka“ durchsucht deine früheren Chats nach Thema. Sag dann „öffne den Chat“ und seinen Namen.
- „Trenne den Chat, die letzten drei Fragen in einen neuen“ verschiebt das Ende eines Gesprächs in einen neuen Chat.

Auf dem Bildschirm: Tippe auf einen Chat in der Liste, um ihn zu öffnen. Halte einen Chat gedrückt, um seine Zusammenfassung oder den ganzen Chat zu kopieren, ihn zu löschen oder ein Dokument einzufügen. Halte eine Nachricht gedrückt und wähle, von dort aus einen neuen Chat zu beginnen (Abzweigung); das geht nur auf dem Bildschirm.

Du kannst den offenen Chat auch per Stimme löschen: „lösche diesen Chat“. Die App fragt zuerst; antworte „ja, löschen“ oder „nein“. Ein gelöschter Chat bleibt 7 Tage im Papierkorb: Sag „stell den Chat wieder her“ oder nutze die Zeile „Papierkorb“ am Ende der Chatliste.

### Gedächtnis

Der Assistent kann kurze Fakten über dich zwischen Chats behalten. Unter Einstellungen, Gedächtnis sind sie nach Thema aufgelistet; du kannst sie ändern oder löschen oder das Gedächtnis ausschalten. Per Stimme: „was weißt du über mich“, „vergiss alles über Autos“. Halte einen Chat gedrückt und wähle „Themen…“, um seine Themen zu sehen oder festzulegen. Die Option „Frühere Chats nach Thema in einem neuen Chat“ ist standardmäßig aus.

### Einstellungen für Stimme und Antworten

Unter Einstellungen, Stimme und Antworten findest du außerdem:
- „Erkennung“: Streaming (kürzeste Wartezeit, kostet etwa 2,6-mal mehr), in Teilen (Standard) oder ganze Aufnahme;
- „Wenn die Qwen-Erkennung scheitert, DeepSeek nutzen“ (standardmäßig aus; braucht den DeepSeek-Schlüssel; die Aufnahme geht dann an DeepSeek);
- „Längste Aufnahme“: 2 (Standard), 5, 10 oder 15 Minuten; höchstens 4 bei ganzer Aufnahme;
- „Websuchen pro Anfrage“: 3 (Standard), 5, 7 oder 10;
- „Qwen-Modell“: das Modell, mit dem Qwen antwortet;
- „Aufbewahrte gesprochene Antworten“: wie viele der neuesten gesprochenen Antworten zum erneuten Abspielen auf dem Telefon bleiben (voreingestellt 50).

## Gespeicherte Orte, Designs und der schwarze Bildschirm {#places}

**Gespeicherte Orte.** Tippe unter Einstellungen, dann Gespeicherte Orte auf „Ort hinzufügen“. Gib ihm einen Namen wie „Zuhause“, „Arbeit“ oder „Arzt“. Du kannst weitere Namen, eine Adresse oder Koordinaten hinzufügen oder auf „Mein aktueller Standort“ tippen. Dann sag „bring mich zum Arzt“, und die Karten-App öffnet sich mit der Route. Du kannst auch „merk dir diesen Ort als Ferienhaus“ sagen, wenn du dort bist.

**Designs.** Unter Einstellungen, dann Sprache und Aussehen wählst du die Bildschirmsprache (Englisch, Russisch, Deutsch, Ukrainisch oder „Systemstandard“; siehe „Sprachen“), die Sprachen für Sprachbefehle und das Design: Hell, Dunkel oder Wie das System.

**Schwarzer Bildschirm.** Im selben Abschnitt zeigt die Schaltfläche „Schwarzer Bildschirm“ einen völlig schwarzen, dunklen Bildschirm, der Berührungen ignoriert und eingeschaltet bleibt. Er ist fürs Autofahren gedacht, damit der Bildschirm nicht aufleuchtet. Zum Verlassen drückst du Zurück oder Esc auf einer angeschlossenen Tastatur oder die Ein/Aus-Taste.

## Aktualisieren, Deinstallieren und deine Daten {#update}

**Aktualisieren.** Die Startseite listet die Builds. Die Versionen sind wie 0.2.0-alpha.1, dann 0.2.0-alpha.2 und so weiter nummeriert. Die Website behält nur die neuesten Builds. Zum Aktualisieren lädst du die neueste APK herunter und installierst sie über die alte, so wie beim ersten Mal. Deine Chats, Einstellungen und Fernbedienungsprofile bleiben. Android akzeptiert keinen älteren Build über einem neueren. Die Version deiner App steht in Einstellungen, dann Hilfe und Feedback. Wenn du die schwebende Aufnahmetaste vor 0.2.0-alpha.7 genutzt hast, schalte einmal „Schwebende Aufnahmetaste“ in den Android-Einstellungen für Bedienungshilfen ein.

**Wo deine Daten liegen.** Chats, Notizen, Erinnerungen, Playlists, Einstellungen und Schlüssel werden nur auf deinem Telefon gespeichert. Das Projekt hat keinen Server und kein Konto. Deine Stimme und deine Anfragen werden mit deinen eigenen Schlüsseln an Qwen und DeepSeek gesendet, damit sie antworten können. Details stehen in der [Datenschutzerklärung](../../privacy/de/).

**Deinstallieren.** Öffne die Android-Einstellungen, dann Apps, wähle die App und tippe auf Deinstallieren. Damit wird alles auf dem Telefon gelöscht: Chats, Einstellungen, Schlüssel und Fernbedienungsprofile. Wenn du deine Profile behalten willst, nutze zuerst „Alle exportieren“ und speichere die Datei an einem sicheren Ort.

## Wenn etwas nicht funktioniert {#trouble}

**Die Fernbedienung reagiert nicht.**
- Prüfe Einstellungen, Sprechen und Tasten, Fernbedienung. Steht dort „Noch nicht erlaubt“, ist der Tastenzugriff aus. Nach einem App-Update schaltet Android ihn manchmal aus. Schalte ihn wie unter „Schritt für Schritt installieren“ wieder ein.
- Prüfe, ob die Fernbedienung in den Bluetooth-Einstellungen von Android verbunden ist.
- Die Fernbedienung ist vielleicht gesperrt. Drück die Entsperrtaste (R1 beim Beispielprofil 8BitDo Micro). Ist der Bildschirm aus, drück sie zweimal.
- Öffne die Seite Fernbedienung und drück die Taste. Zeigt der Bildschirm „nicht belegt“, hat die Taste keine Aktion: Nutze „Taste anlernen“.
- Steuerkreuze und Sticks können nicht verwendet werden. Aktionstasten und Tastaturtasten schon.

**Die schwebende Taste ist weg oder tut nichts.** Schalte „Schwebende Aufnahmetaste“ in den Android-Einstellungen für Bedienungshilfen ein (siehe den Abschnitt zur Steuerung ohne Hände).

**Es kommt keine Antwort oder ein Fehler.**
- Prüfe deine Internetverbindung.
- Öffne Einstellungen, dann Schlüssel, und tippe auf „Prüfen“. Das Ergebnis sagt dir, ob ein Schlüssel falsch ist („401“), ob auf dem Konto kein Geld ist („402“) oder ob die Adresse nicht zur Region des Schlüssels passt (wieder „401“). Schlüssel und Adressen müssen aus derselben Region stammen.
- Stelle sicher, dass Qwen-Adresse und Schlüssel beide ausgefüllt sind.
- Sieh dir die Karte Einrichtungsstatus auf dem Tab Einstellungen an.

**Tonprobleme.**
- Stell die Lautstärke des Telefons höher. Sag „lauter“.
- Drück „Wiederholen“, um die letzte Antwort noch einmal zu hören.
- Reagiert die App nicht mehr, nachdem sie eine Weile im Hintergrund war, öffne die Android-Einstellungen, dann Apps, wähle die App, dann Akku, und stelle sie auf uneingeschränkt.
- Kann die App das Mikrofon deines Bluetooth-Headsets nicht nutzen, erlaube die Berechtigung „Geräte in der Nähe“.

**Eine falsche oder schädliche Antwort.** Halte die Antwort im Chat gedrückt und wähle „Diese Antwort melden“. Dein Mailprogramm öffnet sich mit dem Text, und du schickst ihn selbst ab.

## Wo du Probleme meldest {#report}

- Eröffne ein Issue: <https://github.com/[[repo]]/issues>
- Oder schreib an [[contact]].

Bitte sende keine API-Schlüssel. Bitte poste keine privaten Aufnahmen. Um uns zu helfen, kannst du das Protokoll schicken: Einstellungen, Hilfe und Feedback, „Protokoll teilen“. Das kurze Protokoll enthält keinen Gesprächstext, keine Namen und keine Nummern, und du siehst, was gesendet wird, bevor es das Telefon verlässt.

Danke, dass du die Alpha-Version ausprobierst.
