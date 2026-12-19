# Audio Agent

[English](README.md) | [Русский](README.ru.md) | **Deutsch** | [Українська](README.uk.md) | [Español](README.es.md)

> Diese Übersetzung wurde von einem Sprachmodell erstellt und ist nicht von einer muttersprachlichen Person Korrektur gelesen. Bei Abweichungen gilt die englische [README.md](README.md).

Ein Sprachassistent für Android, den du mit einer einzigen Taste, einer Bluetooth-Fernbedienung oder einer Tastatur bedienen kannst. Er ist vor allem für blinde und sehbehinderte Menschen gemacht, für Menschen mit eingeschränkter Handbeweglichkeit oder anderen Behinderungen und für alle, die ein Telefon per Stimme steuern müssen, ohne den Bildschirm zu berühren. Er ist kein Werkzeug für einzelne Befehle: Er führt ein langes Gespräch, der Chat geht über viele Runden und behält den Zusammenhang, und du kannst einem Chat ein Dokument anhängen und per Stimme darüber sprechen.

Was er kann, alles per Stimme:

- Eine Taste genügt: Du kannst mit dem Assistenten über eine einzige Taste an einer Fernbedienung, an einem Schalter oder auf einer Tastatur sprechen (Aufnahme starten, stoppen, Antwort wiederholen). Bei mehr Tasten kannst du jeder eine Funktion geben, und jede Taste kann bis zu sechs verschiedene Dinge tun (kurzer oder langer Druck, einmal, zweimal oder dreimal).
- Lange Gespräche, die den Zusammenhang behalten.
- Dokumente: Füge einem Chat ein Text- oder Markdown-Dokument mit der Büroklammer (Zwischenablage, Datei oder schon gespeichert) oder mit Teilen hinzu und frag dann danach. Dokumente werden nur einmal gespeichert, von mehreren Chats genutzt und in den Einstellungen verwaltet.
- Musik: nach Interpret, Album oder Titel abspielen; Pause, nächster, vorheriger, Vor- und Zurückspulen, Lautstärke, Playlists.
- Chats: einen neuen Chat beginnen, zum vorherigen zurückgehen, die Themen der letzten Chats hören, einen Chat nach Thema finden und öffnen, einen Chat teilen. Auf dem Bildschirm: einen Chat löschen, seine kurze Zusammenfassung kopieren, aus einer Nachricht einen neuen Chat abzweigen.
- Timer und Erinnerungen (nach Zeit oder Ort), Notizen und Listen.
- Wetter, Uhrzeit, Neuigkeiten und Websuche (Suche und Neuigkeiten brauchen einen DeepSeek-Schlüssel).
- Kalender, einen Kontakt anrufen, Routen und gespeicherte Orte, ungelesene SMS vorlesen.
- Die gerade gesprochene Antwort überspringen, die letzte Frage umformulieren, helles und dunkles Design.
- Frühere Antworten per Stimme oder mit der Wiedergabetaste an einer Nachricht noch einmal hören und innerhalb einer gesprochenen Antwort vor- und zurückspringen.

**Sprachen.** Sprachbedienung (Befehle, gesprochene Sätze, Hilfe): Englisch, Russisch, Deutsch, Spanisch (Deutsch und Spanisch sind neu und noch nicht von einer muttersprachlichen Person Korrektur gelesen; der spanische Text dieser Website ist maschinell geschrieben). Bildschirme der App: Englisch, Russisch, Deutsch, Spanisch, Ukrainisch. Ukrainisch ist nur die Oberfläche: Die App versteht und spricht kein Ukrainisch.

**Website und Downloads:** https://nnpopov.github.io/audio_agent/de/ (Englisch, Russisch, Deutsch, Spanisch und Ukrainisch)

**Status: ALPHA.** Früher als Beta. Es ist experimentelle Software, von einer einzigen Person entwickelt: Rechne mit Fehlern, fehlenden Funktionen und Änderungen ohne Ankündigung und verlass dich bei nichts Wichtigem oder Sicherheitskritischem darauf. Keine Garantie auf Support oder Updates.

Dieses Repository enthält die öffentliche Website, die Datenschutzerklärung, die Nutzungsbedingungen und die Liste der öffentlichen Builds. Es enthält keinen Quellcode der App.

## Installation

Erfordert Android 12 oder neuer. Die App ist nicht bei Google Play.

1. Öffne die [Website](https://nnpopov.github.io/audio_agent/de/) (oder die Releases-Seite dieses Repositorys) und lade die APK des neuesten Alpha-Builds herunter. Die Seite nennt den SHA-256 jedes Builds.
2. Öffne die Datei auf dem Telefon. Android fragt, ob das Installieren von Apps aus dieser Quelle (deinem Browser oder Dateimanager) erlaubt sein soll: Erlaube es für diese Installation. Play Protect kann warnen, dass die App unbekannt ist; das ist bei einer App außerhalb von Google Play zu erwarten.
3. Öffne Audio Agent, lies die ersten Bildschirme (sie erklären jede Berechtigung) und gib in den Einstellungen deine eigenen API-Schlüssel ein.

Wenn die Installation blockiert wird (die Namen der Menüs hängen von deiner Android-Version und bei Samsung von One UI ab):

- Play Protect („Von Play Protect blockiert“ oder unbekannte App): tippe auf „Weitere Details“, dann auf „Trotzdem installieren“; der Link kann weiter unten stehen, scroll nach unten. Gibt es diese Auswahl nicht: tippe in Google Play auf dein Profilbild, dann auf Play Protect und das Zahnrad, schalte „Apps mit Play Protect prüfen“ aus, installiere und schalte es danach wieder ein.
- Samsung: Der Auto Blocker (Einstellungen, Sicherheit und Datenschutz, Auto Blocker) blockiert Installationen von außerhalb der Stores. Schalte ihn für die Installation aus und danach wieder ein. Erlaube auf Nachfrage auch das Installieren aus dieser Quelle (dein Browser oder „Eigene Dateien“).
- „App nicht installiert“ oder ein Paketkonflikt: Auf dem Telefon ist schon ein anderer Build mit demselben Namen, aber anderer Signatur (zum Beispiel ein Test-Build). Er muss zuerst deinstalliert werden, und seine Daten verschwinden mit ihm (Chats, Notizen, Erinnerungen, Einstellungen, Schlüssel); die Anleitung beschreibt nur den Export der Fernbedienungsprofile. Deinstalliere nicht, bevor du gesichert hast, was dir wichtig ist.
- Die Datei prüfen: Vergleiche den SHA-256 der heruntergeladenen Datei (Windows: „certutil -hashfile Datei SHA256“; Linux: „sha256sum Datei“; Mac: „shasum -a 256 Datei“) mit dem Wert auf der Seite.
- Mit TalkBack: „Trotzdem installieren“ liegt unter „Weitere Details“; erkunde durch Berühren oder wische nach rechts, bis du es hörst. Samsung-Einstellungen kannst du nach Namen suchen.

Schritt für Schritt, für Einsteiger: die [Anleitung](https://nnpopov.github.io/audio_agent/guide/de/) ([in English](https://nnpopov.github.io/audio_agent/guide/en/), [по-русски](https://nnpopov.github.io/audio_agent/guide/ru/), [Español](https://nnpopov.github.io/audio_agent/guide/es/), [українською](https://nnpopov.github.io/audio_agent/guide/uk/)).

## Du brauchst eigene Schlüssel

Die App hat keinen eigenen Server und keine Konten. Sie spricht direkt mit KI-Diensten (Qwen und DeepSeek), mit API-Schlüsseln, die du selbst eingibst. Du brauchst also eigene Schlüssel und eine eigene Vereinbarung mit diesen Anbietern; die Anbieter können dir Kosten berechnen.

## Daten

Kein Server des Entwicklers, keine Konten, keine Analyse, keine Werbung. Deine Stimme und deine Anfragen gehen direkt von deinem Telefon an die KI-Anbieter, deren Schlüssel du eingegeben hast. Diese Website stellt keine Anfragen an Dritte. Lies die [Datenschutzerklärung](https://nnpopov.github.io/audio_agent/privacy/de/).

## Probleme melden

Nutze die [Issues-Seite](https://github.com/NNPopov/audio_agent/issues) dieses Repositorys oder schreib an nn.popov@gmail.com. Poste keine API-Schlüssel und keine privaten Aufnahmen.

## Lizenz

- Der Text der Website und die Datenschutzerklärung in diesem Repository stehen unter [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (Namensnennung „Audio Agent“ und Link auf dieses Repository); siehe [LICENSE](LICENSE).
- Die App-Builds (APKs): alle Rechte vorbehalten, für den privaten Gebrauch kostenlos, unter den [Nutzungsbedingungen](TERMS.de.md) ([in English](TERMS.md)). Mit dem Herunterladen akzeptierst du sie.
- Der Quellcode ist nicht veröffentlicht: Er liegt in einem separaten privaten Repository. Eine Veröffentlichung als Open Source ist eine mögliche spätere Entscheidung.

Hinweise für die Betreuung (wie die Website erzeugt und Builds veröffentlicht werden): [MAINTAINING.md](MAINTAINING.md).
