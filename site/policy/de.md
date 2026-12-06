# Datenschutzerklärung: Audio Agent

Zuletzt aktualisiert: 2026-12-06. English version: [privacy-policy.md](privacy-policy.md).

Audio Agent ist ein Sprachassistent für Android. Du drückst eine Taste, sprichst, und der Assistent antwortet laut und kann Aktionen ausführen, etwa Musik, Timer, Erinnerungen, Notizen und Anrufe. Diese Erklärung sagt in einfachen Worten, womit die App umgeht, wohin es geht und wie du es löschst.

## Kurzfassung

- Die App hat **keinen eigenen Server**. Der Entwickler erhält weder deine Stimme noch deinen Text, deine Chats oder deine Einstellungen.
- Die App hat **keine Konten, keine Analyse, keine Werbung und kein Tracking** irgendeiner Art.
- Um dir zu antworten, sendet die App deine **Sprachaufnahme und den Text deiner Anfragen** direkt von deinem Telefon an die KI-Anbieter, deren Schlüssel du eingegeben hast (Qwen und DeepSeek). Die Schlüssel gehören dir, ebenso deine Vereinbarung mit diesen Anbietern.
- Wenn du selbst **entfernte Werkzeugserver (MCP)** hinzufügst, kontaktiert die App nur diese Server, und was ein verbundener Server zurückgibt, geht an das oben genannte Sprachmodell (siehe „Entfernte Werkzeugserver (MCP)“).
- Alles andere (Chats, Erinnerungen, Notizen, Playlists, Einstellungen, das Ereignisprotokoll) bleibt **auf deinem Telefon**, bis du es löschst.

## Womit die App umgeht und wohin es geht

### An die von dir gewählten KI-Anbieter gesendet

Die App braucht deine eigenen API-Schlüssel für diese Dienste; ohne sie funktioniert sie nicht. Sie spricht direkt über HTTPS mit den Anbietern.

| Was | Gesendet an | Wozu |
|---|---|---|
| Deine Sprachaufnahme (ein kurzer Audioausschnitt; lange Aufnahmen in Stücken; im Streaming-Modus der `share`-Version als Live-Stream) | Qwen-Spracherkennung (Alibaba Cloud Model Studio) | Um Sprache in Text umzuwandeln |
| Deine Sprachaufnahme, nur wenn die Qwen-Erkennung fehlgeschlagen ist und die optionale Ausweichlösung eingeschaltet ist (standardmäßig aus; nur die nicht über Google Play verbreitete Version; braucht deinen DeepSeek-Schlüssel) | DeepSeek-Spracherkennung | Um als letzten Ausweg einen zweiten Erkennungsanbieter zu versuchen |
| Ein kurzer Erkennungshinweis (Wortschatz), der mit jeder Aufnahme nur an Qwen gesendet wird, nicht an die DeepSeek-Ausweichlösung: siehe die Hinweise unten | Qwen-Spracherkennung (Alibaba Cloud Model Studio) | Damit Namen und Begriffe richtig geschrieben werden |
| Der Text deiner Anfrage, die früheren Nachrichten des Chats, die das Modell als Kontext braucht, kurze Zusammenfassungen des Chats (durch zusätzliche Hintergrundanfragen an das Modell erstellt), Texte oder Dokumente, die du angehängt oder in die App geteilt hast (siehe „Dokumente“), und die Ergebnisse der Aktionen, die der Assistent für dich ausgeführt hat (siehe „Optionale Gerätedaten, die der Assistent auf deine Bitte liest“) | Das von dir gewählte Sprachmodell: Qwen oder DeepSeek | Um die Antwort zu schreiben und zu entscheiden, welche Aktion auszuführen ist |
| Der Text der vorzulesenden Antwort (in kurzen Stücken) | Qwen-Sprachsynthese (Alibaba Cloud Model Studio) | Um die Antwort in Audio umzuwandeln |
| Kurze Suchwörter, wenn du nach Fakten oder Neuigkeiten fragst, für die das Internet nötig ist | DeepSeek-Suche (mit deinem Schlüssel); für Neuigkeiten auch Google News (RSS, ohne Schlüssel) | Um aktuelle Informationen zu finden |
| Ein Stadt- oder Ortsname, wenn du nach dem Wetter, einer Route oder einer Erinnerung an einem Ort fragst | Open-Meteo (Geokodierung und Vorhersage) und Photon von Komoot (OpenStreetMap-Daten); ohne Schlüssel | Um die Koordinaten dieses Ortes und die Vorhersage zu finden |

Hinweise:

- Die Anbieter erhalten diese Anfragen zusammen mit deiner Internetadresse, wie jeder Internetdienst. Was ein Anbieter mit den Daten tut, regeln dessen eigene Bedingungen und Datenschutzerklärung, nicht diese: Alibaba Cloud (https://www.alibabacloud.com/help/en/legal), DeepSeek (https://www.deepseek.com/), Open-Meteo (https://open-meteo.com/en/terms), Photon von Komoot (https://photon.komoot.io/), Google (https://policies.google.com/privacy). Bitte lies sie, bevor du die App benutzt.
- Standardmäßig verlässt eine kurze Aufnahme dein Telefon erst, wenn du fertig gesprochen hast (Taste losgelassen oder erneut getippt). Eine lange Aufnahme (etwa 22 Sekunden oder mehr) wird an einer Pause geteilt, und die fertigen Stücke werden gesendet, während die Taste noch gehalten wird; nach dem Ende des Sprechens geht nur das letzte Stück. In den Einstellungen kannst du das ausschalten, dann wird die ganze Aufnahme gesendet, nachdem du fertig bist.
- In der `share`-Version kannst du außerdem den Streaming-Modus wählen (aus, solange du ihn nicht wählst; in der Google-Play-Version gibt es ihn nie): Der Ton geht die ganze Zeit, in der die Taste gehalten wird, an einen Echtzeitkanal der Qwen-Spracherkennung. Schlägt der Stream fehl, wird die gespeicherte Aufnahme in Stücken erkannt.
- Die App hört nicht zu, während du nicht aufnimmst. Eine Aufnahme wird nur gesendet, während du aufnimmst, und zwar an den oben genannten Anbieter.
- Erkennungshinweis: Mit jeder Aufnahme an Qwen sendet die App einen kurzen Wortschatztext. Er enthält eine feste Liste technischer Begriffe (oder deinen eigenen Text aus der Einstellungsdatei), Wörter in lateinischer Schrift, die schon im aktuellen Chat vorkamen (aus seiner Zusammenfassung und seinen letzten 20 Nachrichten entnommen, höchstens etwa 300 Zeichen), die Namen von Künstlern aus der Musikbibliothek deines Telefons (höchstens etwa 700 Zeichen) und die Namen der von dir hinzugefügten entfernten Werkzeugserver (siehe „Entfernte Werkzeugserver (MCP)“). Die DeepSeek-Ausweichlösung erhält nur die Aufnahme, ohne den Hinweis.
- Ausweichlösung: Die DeepSeek-Erkennung wird nur in der `share`-Version verwendet, nur wenn du sie in den Einstellungen eingeschaltet hast, nur mit deinem DeepSeek-Schlüssel, nur für Sprachen, die es erlauben (Englisch und Russisch), und nur für eine Aufnahme von bis zu 120 Sekunden. Sie wird versucht, nachdem Qwen fehlgeschlagen ist, und zuerst, solange Qwen kurzzeitig als gestört markiert ist. Die Erkennung endet dort, bevor das Sprachmodell gefragt wird.
- Die App sendet niemals die Koordinaten deines Telefons an irgendeinen Anbieter. Eine ortsbezogene Erinnerung vergleicht deine Position nur auf dem Telefon mit einem gespeicherten Ort.

### Optionale Gerätedaten, die der Assistent auf deine Bitte liest

Android fragt zuerst nach deiner Erlaubnis. Die Daten werden nur verwendet, wenn du per Stimme nach der passenden Sache fragst. Was der Assistent liest, wird an das oben genannte Sprachmodell weitergegeben, damit es dir antworten kann.

- **Kalender** (Termine lesen und hinzufügen): Die Termine des Tages, nach dem du fragst, werden an das Sprachmodell gesendet; ein neuer Termin wird in deinen Kalender geschrieben.
- **Kontakte**: Werden genutzt, um eine von dir genannte Person zu finden und die Wähltastatur zu öffnen. Der genannte Name und, wenn mehrere Kontakte passen, die passenden Namen gehen an das Sprachmodell. Die Telefonnummer wird nicht gesendet: Die Wähltastatur öffnet sich, und du drückst selbst auf Anrufen.
- **Standort**: Wird nur für ortsgebundene Erinnerungen und für „merk dir diesen Ort“ verwendet. Die Position bleibt auf dem Telefon. In der Google-Play-Version funktionieren ortsbezogene Erinnerungen nur, solange die App auf dem Bildschirm geöffnet ist.
- **Nachrichten (SMS), nur in der Version, die nicht über Google Play verteilt wird**: Eine Zusammenfassung ungelesener Nachrichten, in der Ziffern und Codes verborgen sind, wird an das Sprachmodell gesendet, wenn du danach fragst. Die Google-Play-Version hat keinen Zugriff auf deine Nachrichten.
- **Musik auf dem Telefon**: Die App liest die Liste der Audiodateien auf deinem Telefon, um sie abzuspielen. Ein Titel- oder Playlistname, den du sagst, ist Teil deiner Anfrage. Die Namen der Künstler aus dieser Liste werden außerdem als Teil des Hinweises an die Spracherkennung gesendet (siehe die Hinweise oben).

### Nur auf deinem Telefon gespeichert

Chats und ihre Nachrichten, Gedächtniszeilen (siehe „Gedächtnis über Chats hinweg“), Audio der neuesten gesprochenen Antworten, Aufnahmen deiner neuesten Anfragen (die neuesten 30 werden aufbewahrt, ältere automatisch gelöscht), Erinnerungen, Notizen und Listen, gespeicherte Orte (Name und Koordinaten), Playlists und Wiedergabeverlauf, von dir angehängte Dokumente (siehe „Dokumente“), eine Klartextkopie deiner Chats (die Datei chats.md im privaten Speicher der App, neu geschrieben, wenn sich Chats ändern), Token-Zähler, Einstellungen, Fernbedienungsprofile, die Liste der von dir hinzugefügten entfernten Werkzeugserver (mit ihren Schlüsseln, siehe „Entfernte Werkzeugserver (MCP)“) und das Ereignisprotokoll. Deine API-Schlüssel liegen im privaten Speicher der App auf dem Telefon. App-Daten sind vom Android-Backup ausgeschlossen.

Das **Ereignisprotokoll** ist eine Diagnose-Textdatei auf dem Telefon. Standardmäßig ist es kurz: Es hält fest, was passiert ist (zum Beispiel „Anfrage angenommen, 54 Zeichen“), nicht was du gesagt hast, keine Namen und keine Fehlermeldungen. Eine ausführliche Stufe gibt es als Option, die du selbst zur Fehlersuche einschalten kannst. Das Protokoll behält etwa die letzten 300 Zeilen und wird nach Größe rotiert. Es verlässt das Telefon nie, außer du tippst auf „Protokoll teilen“ und sendest es selbst; du siehst, was gesendet wird, bevor es irgendwohin geht.

Wenn du das Audio eines Chats in deine Musikbibliothek speicherst („Audio der Antworten als Material speichern“), kommen die Dateien in den Ordner Music/AudioAgent auf deinem Telefon. Es sind gewöhnliche Dateien, die bleiben, bis du sie löschst.

### Gedächtnis über Chats hinweg

Der Assistent kann kurze Fakten über dich zwischen Chats behalten, zum Beispiel „weiß, was ein Signaturschlüssel ist“ oder „hat die Datenschutzerklärung schon veröffentlicht“, damit er dasselbe nicht noch einmal erklärt. Das ist die Funktion „Gedächtnis“, und sie ist **standardmäßig eingeschaltet**; du kannst sie unter Einstellungen > Gedächtnis oder mit „schalte das Gedächtnis aus“ ausschalten.

- **Was es enthält.** Kurze Textzeilen in deinen eigenen Worten: Fakten über dich, Dinge, von denen du dem Assistenten gesagt hast, dass du sie weißt oder erledigt hast, und bereits behandelte Themen. Eine Zeile entsteht, wenn du darum bittest („merk dir, dass ...“), wenn du sie auf dem Gedächtnis-Bildschirm eintippst, oder durch den Assistenten am Ende eines Chats aus dem, was **du** in diesem Chat gesagt hast. Die eigenen Antworten des Assistenten, Dokumente, Webseiten, Nachrichteninhalte und die Ergebnisse von Aktionen werden nicht als Quelle verwendet.
- **Was es nie enthält.** Passwörter, Schlüssel und Tokens, Telefon-, Karten- und Kontonummern, Nachrichteninhalte, Adressen sowie Angaben zu Gesundheit, Politik, Religion und Geld, außerdem Zugänge zum Arbeitsplatz, Mobilfunkanbieter und Wohnsitzland. Die App lehnt solche Zeilen ab, auch wenn du darum bittest. Zeilen über deine Interessen und Fähigkeiten, deine Familie und das Alter eines Kindes oder darüber, woher du kommst, können behalten werden, weil sie dem Assistenten helfen, auf deinem Niveau zu antworten; du kannst jede Zeile sehen, ändern und löschen.
- **Wo es liegt.** Nur auf deinem Telefon, im privaten Speicher der App (vom Android-Backup ausgeschlossen).
- **Was gesendet wird.** Die gespeicherten Zeilen sind Teil des Textes, der mit deinen Anfragen an das von dir gewählte Sprachmodell gesendet wird (Qwen oder DeepSeek, siehe oben), genauso wie die früheren Nachrichten eines Chats. Am Ende eines Chats geht eine kurze Anfrage mit den nummerierten Zeilen und **deinen eigenen Nachrichten dieses Chats** (ohne Schlüssel, E-Mail-Adressen, Links und lange Zahlen) an das günstigere Modell desselben Anbieters, um behaltenswerte Fakten zu finden. Nichts geht an den Entwickler. Ebenso bittet eine zweite kurze Anfrage am Ende eines Chats, nur mit **deinen eigenen Nachrichten** dieses Chats (mit derselben Entfernung von Schlüsseln, E-Mail-Adressen, Links und langen Zahlen), das günstigere Modell um bis zu zwei Themen des Chats, einige Schlagwörter und eine ein oder zwei Sätze lange Zusammenfassung dessen, was du gefragt hast; sie bleiben mit dem Chat auf deinem Telefon, ordnen die Gedächtniszeilen nach Thema und werden nicht für private Chats oder Chats erstellt, die nur Befehle enthalten. Wenn du „Frühere Chats nach Thema in einem neuen Chat“ einschaltest (standardmäßig aus), werden kurze Zusammenfassungen deiner früheren Chats und ihre Nummern dem Text der ersten Anfrage eines neuen Chats hinzugefügt, damit der Assistent sich darauf beziehen und auf Wunsch einen davon öffnen kann.
- **Deine Kontrolle.** Einstellungen > Gedächtnis zeigt jede Zeile; du kannst Zeilen ändern, löschen oder hinzufügen, alle löschen und die Funktion ausschalten. Per Stimme: „was weißt du über mich“, „vergiss Nummer 3“, „vergiss alles“, „schalte das Gedächtnis aus“. Bei ausgeschaltetem Gedächtnis wird keine Zeile gesendet oder gespeichert, und die vorhandenen Zeilen bleiben ungenutzt auf dem Telefon, bis du sie löschst. Daten löschen oder die App deinstallieren löscht sie ebenfalls.

### Dokumente

Du kannst einem Chat einen Text anhängen (aus der Zwischenablage kopiert oder in die App geteilt) und ihn mit dem Assistenten besprechen.

- **Wo er liegt.** Nur auf deinem Telefon. Ein Dokument wird einmal gespeichert und von den Chats geteilt, die es verwenden. Es wird **nicht gelöscht, wenn ein Chat gelöscht wird**; nur du löschst es, unter Einstellungen > Dokumente.
- **Was gesendet wird.** Solange ein Dokument an einen Chat angehängt ist, geht sein Inhalt mit den Anfragen dieses Chats an das von dir gewählte Sprachmodell (Qwen oder DeepSeek). Ein Dokument geht ganz, wenn es bis zu etwa 25.000 Token umfasst und die ganzen Dokumente zusammen in etwa ein Viertel des Kontextfensters des Modells passen. Andernfalls erhält das Modell eine Gliederung (Abschnittstitel, Zeilennummern und kurze Zusammenfassungen; höchstens fünf Gliederungen, die übrigen Dokumente je eine Zeile: Nummer, Titel und Größe), und der Assistent liest die benötigte Passage mit einem Werkzeugaufruf, der diese Passage an das Modell sendet. Der Text eines Dokuments ist als Material gekennzeichnet, nicht als Anweisung.
- **Im Chat behaltene Passagen.** Eine aus einem großen Dokument gelesene Passage wird als verborgener Eintrag im Verlauf dieses Chats behalten (höchstens 3 Passagen und 12.000 Zeichen, die ältesten gehen zuerst) und mit späteren Anfragen dieses Chats gesendet, bis sie verworfen wird. Das Entfernen des Dokuments aus dem Chat oder sein Löschen verwirft sie.
- **Zusammenfassungen.** Für ein Dokument, das als Gliederung gezeigt wird, stellt die App eine zusätzliche Hintergrundanfrage an das Sprachmodell (ein einfaches Modell ohne Reasoning unter den von dir eingerichteten) mit dem Text seiner Abschnitte, bis zu 60.000 Zeichen, um eine einzeilige Zusammenfassung jedes Abschnitts zu schreiben; sie versucht es bis zu dreimal. Die Zusammenfassungen werden mit dem Dokument gespeichert.
- **Entfernen.** Unter Einstellungen > Dokumente löschst du ein Dokument endgültig: Sein Text, seine Abschnitte, Zusammenfassungen und die behaltenen Passagen verschwinden. In einem Chat (Chatmenü oder per Stimme mit Bestätigung) entfernst du ein Dokument nur aus diesem Chat; es bleibt unter Einstellungen > Dokumente. Ein nach einem Dokument benannter Chattitel, die Nachricht „Dokument angehängt“ und Antworten, die daraus zitieren, bleiben, bis du den Chat löschst.

### Entfernte Werkzeugserver (MCP)

Unter Einstellungen > Schlüssel > „MCP-Server“ kannst du entfernte Werkzeugserver (Model Context Protocol) hinzufügen, zum Beispiel einen Server mit deinem eigenen Archiv von Aufnahmen und Transkripten. **Nur du fügst Server hinzu**, und die App kontaktiert nur die Server, die du hinzugefügt hast.

- **Was du eingibst und wo es gespeichert wird.** Name, Adresse, Schlüssel und eine kurze Beschreibung. Sie werden nur auf deinem Telefon gespeichert, in einer Datei im privaten Speicher der App. Die App **verschlüsselt diese Datei** in dieser Version **nicht**. Die Liste ist in keinem Export der App enthalten, ist vom Android-Backup ausgeschlossen und wird nie ins Ereignisprotokoll geschrieben. „Server löschen“ entfernt den Eintrag samt Schlüssel.
- **Wann die App einen Server kontaktiert.** Wenn du auf „Prüfen“ tippst, wenn du den Dienst mit einem Chat verbindest und später in diesem Chat, wenn der Assistent die Werkzeuge des Dienstes braucht oder eines aufruft. Ein Server, den du nicht geprüft oder mit einem Chat verbunden hast, wird nicht kontaktiert. Jede Anfrage übermittelt deinen Schlüssel an diesen Server, damit er weiß, wer fragt.
- **Was an den Server geht.** Die Argumente jedes Aufrufs (zum Beispiel Suchwörter oder eine Kennung), die das Sprachmodell aus deiner Anfrage ausfüllt, und der Schlüssel. Deine Sprachaufnahme und dein Chat als Ganzes werden nicht an den Server gesendet.
- **Was an das Sprachmodell geht.** Solange ein Dienst mit einem Chat verbunden ist, werden Namen, Beschreibungen und Parameter seiner Werkzeuge und die Ergebnisse seiner Aufrufe (zum Beispiel der Text eines Gesprächstranskripts, höchstens 12.000 Zeichen pro Ergebnis) als Teil deiner Anfrage an das von dir gewählte Sprachmodell (Qwen oder DeepSeek) gesendet, wie jedes andere Werkzeugergebnis. Wenn du fragst, welche Dienste du hast, werden auch Namen und Kurzbeschreibungen der hinzugefügten Dienste dorthin gesendet. Die Namen der hinzugefügten Server werden außerdem als Vokabelhinweis an die Qwen-Spracherkennung gesendet, damit sie so geschrieben werden, wie du sie angelegt hast. Ein Dienst arbeitet nur in dem Chat, mit dem du ihn verbunden hast.
- **Was auf dem Telefon bleibt.** Der Chat behält deine Fragen und die Antworten des Assistenten, die das vom Dienst Zurückgegebene zitieren oder zusammenfassen können; die Rohergebnisse der Aufrufe werden nicht als eigene Nachrichten gespeichert. Spätere Anfragen im selben Chat senden diese früheren Nachrichten an das Sprachmodell, wie bei jedem Chat. Dass ein Dienst mit einem Chat verbunden ist (sein Name und die Zeit), wird beim Chat gespeichert und beim Löschen des Chats mitgelöscht.
- **Das Protokoll.** Das kurze Ereignisprotokoll hält Anzahlen und ein einfaches Wort wie „verbunden“ oder „Schlüssel abgelehnt“ fest, niemals Adresse, Schlüssel, Werkzeugargumente oder Ergebnisse. Die ausführliche Stufe, die du selbst einschaltest, zeigt auch den Servernamen und den ersten Teil der Argumente und Ergebnisse, aber weiterhin nie Adresse oder Schlüssel.
- **Der Betreiber des Servers ist eine eigene Partei.** Was ein Server mit deinen Anfragen und dem Schlüssel tut, regeln sein Betreiber und dessen eigene Bedingungen und Datenschutzerklärung, nicht diese. Füge nur Server hinzu, denen du vertraust.

### Eine Antwort melden

Das Menü beim langen Drücken auf eine Antwort des Assistenten enthält „Diese Antwort melden“. Es erstellt aus dieser Antwort (und, wenn du das Kästchen ankreuzt, deiner Frage davor), der App-Version und dem Modellnamen einen Text und zeigt ihn dir. Erst wenn du auf Senden tippst, geht er an deine Mail-App oder das Android-Teilen-Menü, und du wählst den Empfänger. Die App sendet nichts von selbst.

## Der Bedienungshilfedienst

Audio Agent nutzt die Bedienungshilfen-Funktion von Android, um die Tastendrücke deiner Fernbedienung, die Tasten einer Tastatur und die Taste der Bedienungshilfen auf dem Bildschirm zu empfangen. So kannst du Musik steuern und den Assistenten fragen, ohne den Bildschirm zu berühren, auch wenn der Bildschirm aus ist oder eine andere App geöffnet ist. Das ist für Menschen gemacht, die einen Touchscreen nicht leicht bedienen können, etwa blinde und sehbehinderte Menschen und Menschen mit eingeschränkter Nutzung der Hände, und für die freihändige Nutzung.

Der Dienst liest weder den Bildschirm noch andere Apps oder was du tippst. Er tippt, klickt und ändert nichts für dich. Er sammelt deine Tastendrücke nicht und sendet sie nirgendwohin: Nur die Tasten der in der App eingerichteten Geräte lösen Aktionen aus, alle anderen Tasten werden ignoriert. Bevor sich die Android-Einstellungen der Bedienungshilfen öffnen, zeigt die App eine Erklärung im Vollbild und bittet um deine Zustimmung. Du kannst die Berechtigung jederzeit in den Android-Einstellungen der Bedienungshilfen ausschalten und deine Zustimmung in der App zurückziehen.

## Berechtigungen und warum

| Berechtigung | Warum |
|---|---|
| Mikrofon | Deine Anfrage aufnehmen, nur während du aufnimmst. Eine Benachrichtigung zeigt, dass die App bereit ist; das Mikrofon wird nur während einer Aufnahme verwendet. |
| Internet | Die oben genannten Anbieter und die von dir hinzugefügten entfernten Werkzeugserver erreichen. |
| Benachrichtigungen | Die Benachrichtigung des laufenden Dienstes, Erinnerungen und der Player. |
| Kalender, Kontakte, Standort | Die oben genannten optionalen Funktionen, nur wenn du fragst. |
| Musik- und Audiodateien | Deine Musik abspielen. |
| Bluetooth | Ein verbundenes Bluetooth-Headset für Aufnahme und Ton nutzen. |
| Vordergrunddienst, Wake Lock, Vibration | Die App bei ausgeschaltetem Bildschirm für die Fernbedienung bereithalten, Musik abspielen und Erinnerungen und Timer pünktlich auslösen. |

## Wie lange Daten aufbewahrt werden und wie du sie löschst

- Der Entwickler hat keine deiner Daten, es gibt also nichts auf einem Server zu löschen. Die Anbieter bewahren Daten nach ihren eigenen Regeln auf; siehe ihre Erklärungen und deine Konten bei ihnen.
- Lösche Chats, Notizen, Erinnerungen, Playlists, gespeicherte Orte und Gedächtniszeilen in der App (Einstellungen > Gedächtnis oder per Stimme). Ein gelöschter Chat bleibt 7 Tage im Papierkorb (du kannst ihn wiederherstellen) und wird dann endgültig entfernt. Dokumente löschst du unter Einstellungen > Dokumente (das Löschen eines Chats löscht seine Dokumente nicht; das Löschen eines Dokuments entfernt seinen Text, seine Abschnitte, Zusammenfassungen und die Passagen, die der Assistent daraus behalten hat, während ein nach ihm benannter Chattitel, die Nachricht „Dokument angehängt“ und Antworten, die daraus zitieren, in den Chats bleiben, bis du diese Chats löschst). Das Entfernen eines Dokuments aus einem Chat, im Chatmenü oder per Stimme, löscht das Dokument nicht.
- Alles löschen, was die App speichert: Android-Einstellungen > Apps > Audio Agent > Speicher > Daten löschen, oder die App deinstallieren. In Music/AudioAgent gespeicherte Dateien sind davon getrennt; lösche sie in deinem Dateimanager.
- Eine Berechtigung jederzeit widerrufen: Android-Einstellungen > Apps > Audio Agent > Berechtigungen.
- Um einen Anbieter nicht mehr zu nutzen, lösche seinen Schlüssel in der App und widerrufe den Schlüssel in der Konsole des Anbieters.
- Um einen entfernten Werkzeugserver nicht mehr zu nutzen, schalte ihn aus oder tippe auf „Server löschen“ unter Einstellungen > Schlüssel > „MCP-Server“ und widerrufe seinen Schlüssel beim Betreiber. Die eigene Kopie deiner Anfragen auf dem Server löscht sein Betreiber, nicht die App.

## Kinder

Die App richtet sich nicht an Kinder unter 13 Jahren und ist nicht zur Nutzung durch sie gedacht. Sie erhebt nicht wissentlich ihre Daten. Die App hat keine Konten und der Entwickler hat keinen Server, deshalb gibt es nichts, was Eltern beim Entwickler anfordern könnten; Eltern können die Daten wie oben beschrieben auf dem Telefon löschen.

## Sicherheit

Der gesamte Datenverkehr zu den Anbietern verwendet HTTPS. Für entfernte Werkzeugserver verlangt der Einstellungsbildschirm eine https-Adresse (reines http wird nur für einen Server in deinem eigenen Netzwerk akzeptiert). Deine Schlüssel, auch die der entfernten Werkzeugserver, bleiben im privaten Speicher der App und werden nicht ins Ereignisprotokoll geschrieben; die App verschlüsselt die Schlüssel der entfernten Werkzeugserver nicht zusätzlich. Nichts wird verkauft oder an Werbetreibende weitergegeben.

## Änderungen dieser Erklärung

Wenn sich ändert, womit die App umgeht, wird diese Erklärung aktualisiert und das Datum „Zuletzt aktualisiert“ geändert. Die aktuelle Fassung steht unter der Adresse, die in der App verlinkt ist (Einstellungen > Hilfe und Feedback > Datenschutzerklärung).

## Kontakt

Fragen zu dieser Erklärung: nn.popov@gmail.com.
