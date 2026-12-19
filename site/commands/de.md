# Sprachbefehle für Audio Agent

Diese Seite beantwortet eine Frage: Was kannst du sagen? Die Sätze sind Beispiele, der Sinn zählt mehr als der genaue Wortlaut. Steht ein Satz nicht auf der Liste, probier ihn trotzdem: Das KI-Modell versteht freie Sprache. Die Sprachbedienung auf Deutsch ist neu und noch nicht von einer muttersprachlichen Person Korrektur gelesen.

[[toc]]

## So funktionieren die Befehle {#how}

Es gibt zwei Wege. Bei jeder Gruppe unten steht, welchen ihre Sätze nehmen.

**Läuft sofort, ohne das Modell.** Das Telefon erkennt kurze Sätze selbst und führt sie im Bruchteil einer Sekunde aus. Der ganze Satz muss passen. Die Aufnahme darf höchstens etwa 4,5 Sekunden lang sein oder höchstens 8 Wörter haben. „Bitte“ und Füllwörter wie „okay“, „mal“ oder „äh“ werden nicht mitgezählt, egal wo sie im Satz stehen. Erkennt das Telefon einen Satz nicht als Befehl (er ist länger, anders formuliert oder enthält eine Korrektur), geht nichts verloren: Er geht von selbst an das KI-Modell (LLM), das die Bitte ausführt.

**Über das Modell.** Alles andere versteht das KI-Modell. Es akzeptiert freie Formulierungen, lange Sätze und Korrekturen unterwegs, zum Beispiel: „stell einen Timer auf zehn, nein, lieber auf fünfzehn Minuten“. Die Antwort dauert ein paar Sekunden.

Sätze, die sofort laufen, funktionieren nur in deinen Befehlssprachen: Einstellungen, Sprachen, „Sprachbefehle: Hauptsprache“ (voreingestellt „Wie der Bildschirm“; Russisch bei ukrainischem Bildschirm) und, wenn du eine wählst, „Sprachbefehle: zweite Sprache“. Befehle gibt es auf Englisch, Russisch und Deutsch. Deutsch ist neu und noch nicht von einer muttersprachlichen Person Korrektur gelesen; Ukrainisch ist nur eine Oberflächensprache und hat keine Sprachbefehle. Ein Satz in einer anderen Sprache geht an das Modell, und die Antwort kommt in der Sprache deines Satzes (Englisch, Russisch oder Deutsch). Ein Satz, der zwei Sprachen mischt, geht ebenfalls an das Modell.

**Dienstaustausch.** Kurze Bitten wie Wetter, Uhrzeit, Timer, Erinnerungen, Musik und Chatsteuerung werden als Befehle markiert. Sie werden nicht in die Zusammenfassung und das Gedächtnis des Chats übernommen und nach einem Tag gelöscht. Um einen solchen Austausch im Chat zu behalten, füge dem Satz „und speichere das im Chat“ hinzu. Im Chat auf dem Bildschirm steht ein Befehls- oder Musik-Austausch in einer Zeile; tippe darauf, um ihn aufzuklappen.

## Chats und Gedächtnis {#chats}

### Neuer und vorheriger Chat

**Läuft sofort, ohne das Modell.**
- „Neuer Chat.“
- „Neuer Chat, erzähl mir etwas über Kafka.“ Die Frage geht direkt in den neuen Chat, egal wie lang sie ist.
- „Vorheriger Chat.“ Die App öffnet ihn und nennt ihn.
- „Lies die Themen der letzten Chats vor.“ Liest fünf Titel.
- „Speichere das Audio vom Chat als Material.“

### Einen Chat finden und frühere Chats durchsuchen

**Über das Modell.**
- „Finde den Chat über Kafka.“ Dann „öffne den Chat“ und seinen Namen.
- „Was haben wir zum Signaturschlüssel entschieden?“ „In welchem Chat habe ich über Docker gesprochen?“ Die Suche schaut auf deine eigenen Worte, die Chattitel und die kurzen Zusammenfassungen, nicht auf die Antworten des Assistenten. Sie liest bis zu drei Treffer auf einmal, insgesamt bis zu 15. Die Antwort beginnt mit der Anzahl, dann folgt jeder Treffer der Reihe nach mit Zeitpunkt und Thema; ein Chat, dessen Titel dein Wort enthält, kommt zuerst. Wird nichts gefunden, sagt die App das in einem Satz: Formuliere die Frage um oder nenne das Datum.
- „Trenne den Chat, die letzten drei Fragen in einen neuen.“ „Trenne den Chat ab der Stelle, an der wir über Docker gesprochen haben.“

**Direkt nach einer Suche, ohne das Modell.** „Mehr“, „die vorherigen Ergebnisse“ und „lies die Ergebnisse noch einmal vor“ funktionieren nur direkt nach einer Suche, bis zu 10 Minuten lang und solange du nichts anderes sagst.
- „Zeig mehr Ergebnisse.“ „Mehr.“ Liest die nächsten drei.
- „Die vorherigen Ergebnisse.“ Eine Seite zurück.
- „Lies die Ergebnisse noch einmal vor.“ Dieselbe Seite noch einmal.
- Jeder Treffer klingt etwa so: „Erster: Chattitel, 12. November“, und am Ende, wie viele noch übrig sind.
- „Öffne den zweiten.“ „Geh zum ersten Ergebnis.“ „Wechsle zum dritten.“ „Öffne den ersten Treffer.“ Öffnet den Chat aus den gerade vorgelesenen. „Vierte“ und „fünfte“ zählen in der ganzen Liste.
- Die gefundene Liste bleibt bis zu deiner nächsten Suche erhalten (höchstens eine Stunde, nur im Arbeitsspeicher), auch nachdem du einen Chat geöffnet oder etwas anderes gefragt hast. Den falschen Chat geöffnet? Sag „geh zum zweiten Ergebnis der Suche“, und er öffnet sich ohne neue Suche. „Mehr“ und „die vorherigen Ergebnisse“ funktionieren weiterhin nur in den ersten 10 Minuten und solange du nichts anderes gesagt hast.

### Themenwechsel

**Läuft sofort, ohne das Modell.** Wenn das Gespräch zu einem anderen Thema abschweift, bietet der Assistent einmal an, einen neuen Chat zu beginnen. Stimme zu mit „ja, öffne einen neuen Chat“ oder „ja, ich stimme zu“. Ein bloßes „ja“ reicht nicht. Antworte bald nach dem Angebot.

### Gedächtnis über dich

**Über das Modell.**
- „Merk dir, dass ich die Datenschutzerklärung schon veröffentlicht habe.“ „Erklär mir Docker nicht mehr.“
- „Vergiss Nummer 3.“ „Vergiss, dass ich die Datenschutzerklärung kenne.“
- „Vergiss alles.“ „Vergiss alles über Autos.“ Die App fragt zuerst: Antworte „ja, löschen“ oder „nein“. Ein bloßes „ja“ löscht nichts.
- „Was weißt du über mich zum Thema Autos?“ Liest nur dieses Thema vor.
- „Schalte das Gedächtnis aus.“ „Schalte das Gedächtnis ein.“

**Läuft sofort, ohne das Modell.**
- „Was weißt du über mich?“ „Was steht in deinem Gedächtnis?“ Liest die Liste mit Nummern vor.

### Einen Chat löschen

**Über das Modell.**
- „Lösche diesen Chat.“ Nur den offenen Chat. Die App fragt zuerst: Antworte „ja, löschen“ oder „nein“.
- „Stell den Chat wieder her.“ Holt den zuletzt gelöschten Chat zurück. Ein gelöschter Chat bleibt 7 Tage im Papierkorb.

### Dokumente und verbundene Dienste

**Über das Modell.**
- Wenn ein Dokument an den Chat angehängt ist: „In welchem Abschnitt geht es um die doppelte Abbuchung?“ „Was steht im fünften Kapitel?“
- „Welche Dokumente hat dieser Chat?“ Nennt sie mit Nummern und Größen.
- „Entferne das Dokument 2 aus dem Chat.“ Die App nennt das Dokument und wartet auf „Ja“ oder „Nein“ (hier genügt ein einfaches „Ja“). Es wird nur aus diesem Chat entfernt und bleibt auf dem Telefon; per Sprache lässt es sich nicht endgültig löschen (das geht unter Einstellungen, Dokumente).
- Nach dem Trennen eines Chats fragt die App eventuell, ob die früheren Dokumente an den neuen Chat angehängt werden sollen: Antworte „Ja“ oder „Nein“.
- MCP-Dienste, die du in den Einstellungen hinzugefügt hast: „Welche Dienste sind verbunden?“ „Verbinde den Dienst Transkription.“ „Trenne den Dienst Transkription.“ „Trenne alle Dienste.“

## Stunden und Chats aus einer Vorlage {#templates}

In einem Chat, der aus einer Chat-Vorlage gemacht wurde (siehe die [Anleitung](../../guide/de/), „Chat-Vorlagen“), gibt es weniger Befehle als in einem gewöhnlichen Chat: nur die ständigen und die Gruppen, die die Vorlage erlaubt. Sätze einer Gruppe, die die Vorlage nicht erlaubt, werden nicht ausgeführt: Du hörst „Das ist hier nicht verfügbar.“

Die Sätze gelten in den Befehlssprachen der Vorlage (der Ladebildschirm nennt sie). Die englischen Vorlagen dieses Builds nehmen englische Sätze; eine Vorlage ohne genannte Sprache behält deine Befehlssprachen, und dann passen die Sätze unten.

**Läuft sofort, ohne das Modell.**
- Immer in einer Stunde: „neuer Chat“, „vorheriger Chat“, „lies die Themen der letzten Chats vor“, „wiederhole“, „lies die vorherige Antwort vor“, „überspring die Antwort“, „Stopp“, „Pause“, „ich formuliere meine Frage um“, „lauter“, „leiser“, „sprich langsamer“, „sprich schneller“, „lies die nicht vorgelesene Nachricht“, außerdem Ja oder Nein auf eine Frage der App.
- „Verlasse den Chat.“ Auch „schließe den Chat“ und „raus aus dem Chat“. Die Sprachausgabe stoppt, die Stunde bleibt erhalten, und ein neuer gewöhnlicher Chat öffnet sich. Nach einer Pause oder „und“ läuft die nächste Anfrage schon im neuen Chat: „verlasse den Chat und finde den Chat über Logging“. In einem gewöhnlichen Chat sind diese Sätze gewöhnliche Anfragen.
- Die Stunde beenden (die Auswertung): „beende das Gespräch“, „Auswertung“, „werte das Gespräch aus“ in einer Vorlage, die eine Auswertung hat. Die Auswertung wird in den Chat geschrieben und vorgelesen, danach öffnet sich ein neuer gewöhnlicher Chat. Gibt es seit der letzten Auswertung nichts Neues, sagt die App es.

**In einer Live-Stunde** (voller Build, eine Vorlage, die Live erlaubt; siehe die Anleitung, „Live-Stunde“). Die Sprechtaste hält das Mikrofon: Halte sie gedrückt und sprich, lass los, um die Antwort zu hören. „Stopp“ (die Stopp-Taste) beendet die Stunde, „wiederholen“ (die Wiederholen-Taste) spielt die letzte Antwort noch einmal ab, „neuer Chat“ beendet sie und öffnet einen neuen Chat. In einer Live-Stunde wird kein gesprochener Befehl ausgewertet, weil alles, was du sagst, an die Stunde geht; deshalb funktionieren „sprich langsamer“ und „sprich schneller“ dort nicht: Nutze die Tempo-Taste.

**Über das Modell.** Alles andere, was die Vorlage erlaubt, zum Beispiel Musik in einer Vorlage mit der Gruppe Musik. Das Modell weiß, dass der Rest hier nicht verfügbar ist.

## Die Antwort {#answer}

**Läuft sofort, ohne das Modell.**
- „Ausführlicher.“ Für den ganzen Chat. „Kürzer.“
- „Wiederhole.“ „Sag das noch einmal.“ Wiederholt die letzte Antwort.
- „Lies die vorherige Antwort vor.“ Noch einmal gesagt, geht es eine Antwort weiter zurück.
- „Geh zwei Antworten zurück.“ Die Zahl als Wort oder Ziffer. Abgespielt wird der gespeicherte Ton des offenen Chats; ist der Ton einer Antwort nicht mehr da, sagt die App das.
- „Überspring die Antwort.“ „Hör auf zu lesen.“ Bricht die gesprochene Antwort ab, die nächste folgt.
- „Stopp.“ „Stoppe die Wiedergabe.“ „Stoppe die Wiedergabe, bitte.“ Stoppt alles, was klingt: Antwort und Musik. Die Musikwarteschlange bleibt.
- „Ich formuliere meine Frage um.“ Löscht die letzte Frage mit ihrer Antwort, damit du neu fragen kannst.
- „Wechsle zu Qwen.“ „Wechsle zu DeepSeek.“ „Wechsle zum Denkmodell.“ Das Modell für diesen Chat.
- „Sprich langsamer.“ „Sprich schneller.“ Ändert das Sprechtempo des offenen Chats um eine Stufe. Die einzelnen Wörter „langsamer“ und „schneller“ gehen an das Modell. Dasselbe Tempo stellen die Tachometer-Taste des Chats und Einstellungen, Stimme und Antworten ein.
- „Lies die nicht vorgelesene Nachricht.“ Eine späte Antwort wird nicht von selbst vorgelesen: Eine Benachrichtigung meldet sie, und dieser Satz liest sie.
- Eine Aufnahme, die mit einem Stoppwort und einer Pause beginnt, etwa „Stopp, erzähl mir vom Wetter“, bricht die gesprochene Antwort sofort ab, und der Rest des Satzes wird einmal ausgeführt.

## Musik {#music}

Die Musikdateien müssen auf dem Telefon, auf einer SD-Karte oder einem USB-Laufwerk sein. Musik auf einer Karte oder einem Laufwerk wird wie der eigene Speicher des Telefons gefunden und gespielt, und der Name eines Ordners auf der Karte funktioniert bei der Suche („spiel“ und der Ordnername).

### Auswählen und eine Warteschlange bilden

**Über das Modell.**
- „Spiel Metallica.“ „Spiel Los Van Van.“ Sag „die ganze Liste“ oder „eine Auswahl“, um eine Warteschlange nach Interpret zu bilden.
- „Spiel gemischt.“
- „Füg Metallica zur Warteschlange hinzu.“ „Füg die Playlist Road zur Warteschlange hinzu.“ Die Musik wird nicht unterbrochen.
- „Spiel das fünfte Lied.“
- „Was habe ich gestern gehört?“ „Spiel, was ich heute Morgen gehört habe.“

**Läuft sofort, ohne das Modell.**
- „Stell die vorherige Warteschlange wieder her.“ Wurde eine Warteschlange durch eine neue ersetzt, bleibt die alte erhalten.

### Steuerung des Players

**Läuft sofort, ohne das Modell.**
- „Nächstes Lied.“ „Überspring das Lied.“
- „Voriger Titel.“
- „Pause machen.“ „Mach weiter.“
- „Stopp die Musik.“ Warteschlange, Titel und Stelle bleiben: „Mach weiter“ spielt an derselben Stelle weiter.
- „Spiel Musik.“ Funktioniert nur, wenn es eine Warteschlange gibt.
- „Leere die Warteschlange.“ Der einzige Sprachbefehl, der die Warteschlange leert. Auf dem Tab Player macht „Leeren“ dasselbe.
- „Spul 30 Sekunden vor.“ „Spul 2 Minuten zurück.“ „Spul eine halbe Minute zurück.“
- „Was läuft gerade?“
- „Lauter.“ „Etwas leiser.“ „Lautstärke auf 50 Prozent.“ „Maximale Lautstärke.“

### Playlists

**Über das Modell.**
- „Speichere das als Playlist Road.“
- „Spiel die Playlist Road.“ „Welche Playlists habe ich?“
- „Lösche die Playlist Road.“ Die App bittet um Bestätigung: Antworte „ja, löschen“ oder „nein“. Das Löschen einer Erinnerung oder eines gespeicherten Ortes fragt genauso.

## Uhrzeit, Timer, Erinnerungen, Kalender {#time}

### Uhrzeit und Timer

**Läuft sofort, ohne das Modell.** Wenn du den Satz in der üblichen Form sagst.
- „Wie spät ist es?“
- „Stell einen Timer auf zehn Minuten.“ „Timer auf anderthalb Stunden.“
- „Wie lange läuft der Timer noch?“ „Lösch den Timer.“

**Über das Modell.** Jede andere Formulierung und Korrekturen, zum Beispiel: „stell einen Timer auf zehn, nein, lieber auf fünfzehn Minuten“.

### Erinnerungen und Wecker

**Über das Modell.**
- „Erinnere mich morgen um zehn daran, die Bank anzurufen.“
- „Erinnere mich im Supermarkt daran, Milch zu kaufen.“ Eine ortsbezogene Erinnerung.
- „Welche Erinnerungen habe ich?“ „Lösch die Erinnerung an die Bank.“
- „Weck mich um halb acht.“

### Kalender

**Über das Modell.**
- „Was steht morgen in meinem Kalender?“
- „Plane am Freitag um 15 Uhr eine Besprechung.“ Sag „markiere den Termin als frei“, wenn die Zeit frei bleiben soll.

## Nachrichten, Anrufe, Routen, Notizen, Wetter und Neuigkeiten {#more}

Alles in diesem Abschnitt geht **über das Modell**.

### Nachrichten (SMS)

- „Lies meine ungelesenen Nachrichten.“
- „Welche SMS kamen von Correos?“ „Meine Nachrichten der letzten drei Tage.“
- „Lies die letzte Nachricht.“ „Die letzten drei Nachrichten.“ „Die letzte von SEUR.“
- „Lies Nachricht 4.“ „Lies sie noch einmal.“

Telefonnummern, Codes, Links und lange Zahlen werden auf dem Telefon verborgen, bevor der Text an das Modell geht.

### Anrufe und Routen

- „Ruf Mama an.“ „Wähl die Nummer von Ivan.“ Die Wähltastatur öffnet sich, auf Anrufen drückst du selbst.
- „Bring mich nach Hause.“ „Plane eine Route zur Arbeit.“ „Wie komme ich zu Fuß zum Bahnhof?“ Die Karten öffnen sich.
- „Merk dir diesen Ort als Kinderarzt.“ „Welche Orte habe ich?“ „Lösche den Ort Kinderarzt.“

### Notizen und Listen

- „Setz Milch auf die Einkaufsliste.“ „Notiere: die Bank anrufen.“
- „Was steht auf der Einkaufsliste?“ „Streich Milch von der Liste.“ „Leere die Einkaufsliste.“

### Wetter und Neuigkeiten

- „Wie ist das Wetter in Madrid?“
- „Finde Neuigkeiten über ...“ Die Websuche funktioniert mit einem DeepSeek-Schlüssel.

## Was kein Befehl ist {#not}

- „Mehr“ blättert die Suchergebnisse nur direkt nach einer Suche. Zu jeder anderen Zeit geht so ein Satz an das Modell.
- „Stopp“ und „wiederhole“ ohne das Wort „Ergebnisse“ behalten ihre übliche Bedeutung: alles stoppen, die Antwort wiederholen. Sie blättern nicht in den Suchergebnissen.
- Das einzelne Wort „weiter“ ist kein sofortiger Befehl. Sag „nächstes Lied“ oder „mach weiter“. Auch „zurück“ allein ist keiner: Sag „voriger Titel“ oder „die vorherigen Ergebnisse“.
- Ein Satz mit einem zusätzlichen Wort oder einem Titelnamen („nächstes Lied Metallica“) geht an das Modell. Ebenso ein Satz mit mehr als 8 Wörtern, wenn die Aufnahme zugleich länger als 4,5 Sekunden dauert.

Erkennt das Telefon einen Befehl nicht, geht nichts verloren: Der Satz geht an das Modell, und das kommt meist damit zurecht.

Die vollständige Anleitung: [Anleitung](../../guide/de/).
