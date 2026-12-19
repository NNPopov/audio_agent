# Privacy policy: Audio Agent

Last updated: 2026-12-19. Русская версия: [privacy-policy.ru.md](privacy-policy.ru.md).

Audio Agent is a voice assistant for Android. You press a button, speak, and the assistant answers aloud and can run actions such as music, timers, reminders, notes and calls. This policy says in plain words what the app handles, where it goes and how you delete it.

## The short version

- The app has **no server of its own**. The developer does not receive your voice, your text, your chats or your settings.
- The app has **no accounts, no analytics, no advertising and no tracking** of any kind.
- To answer you, the app sends your **voice recording and the text of your requests** directly from your phone to the AI providers whose keys you entered (Qwen and DeepSeek). The keys are yours, and so is your agreement with those providers. The app contains no keys of its own or of anyone else: you enter yours in Settings > Connection > AI services.
- If you add **remote tool servers (MCP)** yourself, the app contacts only those servers, and what a connected server returns goes to the language model above (see "Remote tool servers (MCP)").
- Everything else (chats, reminders, notes, playlists, settings, the event log) stays **on your phone** until you delete it.

## What the app handles and where it goes

### Sent to the AI providers you chose

The app needs your own API keys for these services; without them it does not work. It talks to the providers directly over HTTPS.

| What | Sent to | Why |
|---|---|---|
| Your voice recording (a short audio clip; long recordings in pieces; in the streaming mode of the `share` build as a live stream; a clip may be sent compressed, as Opus audio in an Ogg file, so that it uploads faster on a weak connection) | Qwen speech recognition (Alibaba Cloud Model Studio) | To turn speech into text |
| Your voice recording, only if Qwen recognition failed and the optional fallback is on (off by default; the version that is not distributed through Google Play only; needs your DeepSeek key) | DeepSeek speech recognition | To try a second recognition provider as a last resort |
| A short recognition hint (vocabulary), sent with each recording to Qwen only, not to the DeepSeek fallback: see the notes below | Qwen speech recognition (Alibaba Cloud Model Studio) | So that names and terms are written correctly |
| In a Live lesson (the `share` build only, only in a chat you switched to Live): your voice as audio, in real time, while you hold the talk key, with the instructions of the chat, its topic and the last exchanges as context | Qwen realtime (`qwen3.8-omni-flash-realtime`, Alibaba Cloud Model Studio) | So that the model listens and answers by voice; its spoken reply and the text of what you both said come back |
| The text of your request, the earlier messages of the chat that the model needs as context, short summaries of the chat (made by extra background requests to the model), text or documents you attached or shared into the app (see "Documents"), the instructions of a chat made from a template, including the text you typed into its fields (see "Chat templates"), and the results of the actions the assistant ran for you (see "Optional device data") | The language model you selected: Qwen or DeepSeek | To write the answer and to decide which action to run |
| The text of the answer to be spoken (in short pieces; with the optional "Streamed answer" the pieces go while the model is still writing the answer), with the voice and the speech speed you chose | Qwen speech synthesis (Alibaba Cloud Model Studio) | To turn the answer into audio |
| Short search words, when you ask for facts or news that need the internet | DeepSeek search (with your key); for news also Google News (RSS, no key) | To find current information |
| A city or place name, when you ask for the weather, a route, or a reminder at a place | Open-Meteo (geocoding and forecast) and Photon by Komoot (OpenStreetMap data); no key | To find the coordinates of that place and the forecast |

Notes:

- The providers receive these requests together with your internet address, as any internet service does. What a provider does with the data is governed by that provider's own terms and privacy policy, not by this one: Alibaba Cloud (https://www.alibabacloud.com/help/en/legal), DeepSeek (https://www.deepseek.com/), Open-Meteo (https://open-meteo.com/en/terms), Photon by Komoot (https://photon.komoot.io/), Google (https://policies.google.com/privacy). Please read them before you use the app.
- By default a short recording leaves your phone only after you finish speaking (button released or tapped again). A long recording (about 22 seconds or more) is cut at a pause, and the finished pieces are sent while the button is still held; only the last piece goes after you finish. In Settings you can switch this off, so that the whole recording is sent after you finish.
- In the `share` build you can also choose the streaming mode (off unless you choose it, never in the Google Play version): the sound goes to a real-time channel of Qwen speech recognition all the time the button is held. If the stream fails, the saved recording is recognized in pieces.
- The app does not listen while you are not recording. A recording is sent only while you record, to the provider above.
- Recognition models: Qwen recognition uses the models `qwen-audio-3.1-asr-flash` (a recording, whole or in pieces) and `qwen-audio-3.1-asr-flash-streaming` (the streaming mode of the `share` build); the provider (Alibaba Cloud Model Studio) and the data sent are the same as before. A line in the settings file can select the former models.
- Live lesson: in a chat you switched to Live (`share` build only; the Google Play version has no Live lesson) your voice goes to Qwen realtime as audio, in real time, only while you hold the talk key; the model's spoken reply and the text of both sides come back. The connection opens at the first press of the talk key and closes when you stop the lesson, leave the chat or an error ends it. The app stores the text of the lesson in the chat on your phone, not the audio. Like any other provider request, it goes with your internet address and is governed by the provider's own terms.
- Recognition hint: with each recording to Qwen the app sends a short vocabulary text. It holds a fixed list of technical terms (or your own text from the settings file), Latin-script words that already appeared in the current chat (taken from its summary and its last 20 messages, at most about 300 characters), the names of artists found in the music library of your phone (at most about 700 characters), and the names of the remote tool servers you added (see "Remote tool servers (MCP)"). The DeepSeek fallback receives only the recording, without the hint.
- Fallback: the DeepSeek recognition is used only in the `share` build, only if you switched it on in Settings, only with your DeepSeek key, only for the languages that allow it (English and Russian) and only for a recording up to 120 seconds. It is tried after Qwen failed, and first while Qwen is marked as failing for a short time. Recognition ends there, before the language model is asked.
- The app never sends the coordinates of your phone to any provider. A place reminder compares your position with a saved place on the phone only.

### Optional device data the assistant reads when you ask

Android asks for your permission first. The data is used only when you ask for the matching thing by voice. What the assistant reads is passed to the language model above so that it can answer you.

- **Calendar** (read and add events): the events of the day you ask about are sent to the language model; a new event is written to your calendar.
- **Contacts**: used to find a person you name and open the dialer. The name you said and, if several contacts match, the matching names go to the language model. The phone number is not sent: the dialer opens and you press call yourself.
- **Location**: used only for reminders tied to a place and for "save this place". The position stays on the phone. In the Google Play version place reminders work only while the app is open on the screen.
- **Messages (SMS), only in the version that is not distributed through Google Play**: a digest of unread messages with digits and codes hidden is sent to the language model when you ask for it. The Google Play version has no access to your messages.
- **Music on the phone**: the app reads the list of audio files on your phone to play them. A track or playlist name you say is part of your request. The names of the artists in this list are also sent to speech recognition as part of the hint (see the notes above).

### Stored only on your phone

Chats and their messages, memory lines (see "Memory across chats"), audio of the latest spoken answers, recordings of your latest requests (the newest 30 are kept, older ones are deleted automatically), reminders, notes and lists, saved places (name and coordinates), playlists and play history, documents you attached (see "Documents"), a plain-text copy of your chats (the file chats.md in the app's private storage, rewritten when chats change), token counters, settings (among them the voice for each language, the speech speed and the values you typed into the fields of chat templates), the copy of the template that each template chat keeps, the memory of chat templates (see "Chat templates"), the notice of a late answer (see "Late answers"), remote-control profiles, the list of remote tool servers you added (with their keys, see "Remote tool servers (MCP)") and the event log. Your API keys are stored in the app's private storage on the phone. App data is excluded from Android backup.

The **event log** is a diagnostic text file on the phone. By default it is brief: it records what happened (for example "request accepted, 54 characters"), not what you said, names or error messages. A detailed level exists as an option you can switch on yourself for troubleshooting. The log keeps about the last 300 lines and is rotated by size. It never leaves the phone unless you press "Share log" and send it yourself; you see what is sent before it goes anywhere.

If you save the audio of a chat to your music library ("save chat audio"), the files go to the folder Music/AudioAgent on your phone. They are ordinary files that stay until you delete them.

### Memory across chats

The assistant can keep short facts about you between chats, for example "knows what a signing key is" or "already published the privacy policy", so that it does not explain the same thing again. This is the "Memory" feature, and it is **on by default**; you can switch it off in Settings > Memory or by saying "turn memory off".

- **What it holds.** Short lines of text in your own words: facts about you, things you told the assistant that you know or have done, and topics already covered. A line is created when you ask ("remember that ..."), when you type it on the Memory screen, or by the assistant at the end of a chat, from what **you** said in that chat. The assistant's own answers, documents, web pages, message contents and the results of actions are not used as a source.
- **What it never holds.** Passwords, keys and tokens, phone, card and account numbers, message contents, addresses, and health, politics, religion and money details, and workplace access, mobile operator and country of residence. The app refuses such lines even if you ask for them. Lines about your interests and skills, your family and the age of a child, or where you are from may be kept, because they help the assistant answer at your level; you can see, change and delete each line.
- **Where it is.** On your phone only, in the app's private storage (it is excluded from Android backup).
- **What is sent.** The saved lines are part of the text sent with your requests to the language model you selected (Qwen or DeepSeek, see above), in the same way as the earlier messages of a chat. At the end of a chat, a short request with the numbered lines and **your own messages of that chat** (with keys, e-mail addresses, links and long numbers removed) goes to the same provider's cheaper model to find facts worth keeping. Nothing goes to the developer. In the same way, a second short request at the end of a chat, with only **your own messages** of that chat (the same removal of keys, e-mail addresses, links and long numbers), asks the cheaper model for up to two topics of the chat, a few tags and a one or two sentence summary of what you asked; they stay on your phone with the chat, group the memory lines by topic and are not made for private chats or chats that hold only commands. If you switch on "Past chats by topic in a new chat" (off by default), short summaries of your earlier chats and their numbers are added to the text of a new chat's first request so the assistant can refer to them and open one when you ask.
- **Your control.** Settings > My data on the phone > Memory shows every line; you can change, delete or add lines, delete all of them, and switch the feature off. By voice: "what do you remember about me", "forget number 3", "forget everything", "turn memory off". With memory off, no line is sent or saved and the lines already stored stay on the phone, unused, until you delete them. Clear data or uninstalling the app deletes them too.

### Documents

You can attach a text to a chat (copied from the clipboard, shared into the app, or a .txt or .md file that you pick with the paperclip or with "Own file" in the form of a chat from a template) and discuss it with the assistant.

- **Where it is.** On your phone only. A document is stored once and shared by the chats that use it. It is **not deleted when a chat is deleted**; it is deleted only by you, in Settings > My data on the phone > Documents.
- **What is sent.** While a document is attached to a chat, its content goes to the language model you selected (Qwen or DeepSeek) with the requests of that chat. A document goes whole when it is up to about 25,000 tokens and the whole documents together fit in about a quarter of the model's context window. Otherwise the model gets an outline (section titles, line numbers and short summaries; at most five outlines, the other documents are one line each: number, title and size) and the assistant reads the passage it needs with a tool call, which sends that passage to the model. The text of a document is marked as material, not as instructions.
- **Passages kept in the chat.** A passage read from a large document is kept as a hidden entry in the history of that chat (at most 3 passages and 12,000 characters, the oldest go first) and is sent with later requests of that chat until it is dropped. Removing the document from the chat, or deleting it, drops it.
- **Summaries.** For a document shown as an outline, the app makes one extra background request to the language model (a plain, non-reasoning model of those you set up) with the text of its sections, up to 60,000 characters, to write a one-line summary of each section; it tries up to three times. The summaries are stored with the document.
- **Removing.** In Settings > My data on the phone > Documents you delete a document for good: its text, sections, summaries and the kept passages go. In a chat (the chat menu, or by voice with a confirmation) you remove a document from that chat only; it stays in Settings > My data on the phone > Documents. A chat title named after a document, the "document attached" message and answers that quote it stay until you delete the chat.

### Chat templates

A chat template is a ready-made kind of chat with its own rules, for example a language lesson. You pick it on the Agent tab, set its options and topic on one form and start the chat. A template is made only of text files; it has no program code.

- **Where it is.** The built-in templates are part of the app. A template you load from a zip file (Settings > My data on the phone > Chat templates > "Load from a file") is checked and then written to the app's private storage on your phone, only after you accept a consent screen that shows what the template asks for. The template files are not sent anywhere. Each chat made from a template keeps its own copy of the template's instructions in the chat on your phone.
- **Text parameters.** A template may ask you to type text into fields, for example a name or a street. The values are stored on your phone only, in the app's settings, for each template, until you change or empty a field or clear the app's data. They are written into the instructions of that chat, and therefore they go to the language model you selected (Qwen or DeepSeek) with the requests of that chat, like any other text of the chat, and stay in the chat's copy of the instructions on the phone until you delete the chat. Every field may be left empty; type only what you are willing to send to that provider. The values are not written to the event log (only the number of filled fields is).
- **Own files.** A text file you attach to a new chat with "Own file" becomes a document, see "Documents".
- **Isolation.** The built-in templates do not read or write the general memory (see "Memory across chats") and do not search other chats. A template that asks for this says so on the consent screen before you load it. A chat from a template can still be found from other chats by the search of past chats, and is then treated like any other chat.
- **Review and template memory.** When you finish a lesson (the button "Finish and review", a phrase of the template, or after an idle time), the app sends the messages of that chat since the last review (up to 48,000 characters) to the language model you selected in one request, to write a review that is stored as a message of the chat. From that review the app stores short items about your most frequent mistakes (phrases, words, grammar) in a separate memory of that template, on your phone only. The most frequent of them are added to the instructions of the next chats of the same template and so go to the language model with their requests. In Settings > My data on the phone > Chat templates you see these items with their counts and can delete any of them. Deleting a chat or a template does not delete them; deleting them, or clearing the app's data, does.
- **Voice, speed and languages.** A template may set a speech speed and the languages of commands and answers. These are settings on the phone; the speech speed and the language of the speech go to speech synthesis together with the text (see the table above).

### Late answers

If an answer arrives after the waiting limit you chose (Settings > Voice and sound > Sounds and vibration), the app does not read it out by itself. It shows a notification "Late answers" with the chat title and the beginning of the answer, marked private so that Android can hide its content on the lock screen according to your settings, and marks the answer in the chat as not played. The notification is made on your phone; it sends nothing anywhere.

### Remote tool servers (MCP)

In Settings > Connection > "MCP servers" you can add remote tool servers (the Model Context Protocol), for example a server with your own archive of recordings and transcripts. **Only you add servers**, and the app contacts only the servers you added.

- **What you enter and where it is stored.** A name, an address, a key and a short description. They are stored on your phone only, in a file in the app's private storage. The app does **not encrypt this file** in this version. The list is not part of any export the app makes, is excluded from Android backup and is never written to the event log. "Delete server" removes the entry together with its key.
- **When the app contacts a server.** When you press "Check", when you connect the service to a chat, and later in that chat when the assistant needs the service's tools or calls one. A server you have not checked or connected to a chat is not contacted. Each request carries your key to that server, so that the server knows who is asking.
- **What goes to the server.** The arguments of each call (for example search words or an identifier), which the language model fills in from your request, and the key. Your voice recording and your chat as a whole are not sent to the server.
- **What goes to the language model.** While a service is connected to a chat, the names, descriptions and parameters of its tools and the results of its calls (for example the text of a call transcript, at most 12,000 characters per result) are sent to the language model you selected (Qwen or DeepSeek) as part of your request, like any other tool result. When you ask which services you have, the names and short descriptions of the services you added are sent there too. The names of the servers you added are also sent to Qwen speech recognition as a vocabulary hint, so that they are written as you set them up. A service works only in the chat you connected it to.
- **What stays on the phone.** The chat keeps your questions and the assistant's answers, which may quote or summarize what the service returned; the raw results of the calls are not saved as separate messages. Later requests in the same chat send those earlier messages to the language model, as for any chat. The fact that a service is connected to a chat (its name and the time) is stored with the chat, and deleting the chat deletes it.
- **The log.** The brief event log records counts and a plain word such as "connected" or "key refused", never the address, the key, the tool arguments or the results. The detailed level, which you switch on yourself, also shows the server name and the first part of the arguments and results, but still never the address or the key.
- **The server's operator is a separate party.** What a server does with your requests and with the key is governed by its operator and that operator's own terms and privacy policy, not by this one. Add only servers you trust.

### Report an answer

The long-press menu of an assistant answer has "Report this answer". It builds a text from that answer (and, if you tick the box, your question before it), the app version and the model name, and shows it to you. Only when you press Send does it go to your mail app or the Android share sheet, and you choose the recipient. The app sends nothing by itself.

## The accessibility service

Audio Agent uses Android's accessibility feature to receive the presses of your remote control, the keys of a keyboard and the accessibility button on the screen. This lets you control music and ask the assistant without touching the screen, also when the screen is off or another app is open. It is made for people who cannot easily use a touch screen, such as blind and low-vision users and people with limited use of their hands, and for hands-free use.

It does not read the screen, other apps or what you type. It does not tap, type or change anything for you. It does not collect your key presses or send them anywhere: only the keys of the devices you set up in the app trigger actions, all other keys are ignored. Before Android's accessibility settings open, the app shows a full-screen explanation and asks for your agreement. You can switch the permission off at any time in Android's accessibility settings and withdraw your agreement in the app.

## Permissions and why

| Permission | Why |
|---|---|
| Microphone | Recording your request, only while you record. A notification shows that the app is ready; the microphone is used only during a recording. |
| Internet | Reaching the providers listed above and the remote tool servers you add. |
| Network state | Writing the kind and quality of the connection (for example mobile or Wi-Fi, estimated speed) into the local event log, to find out why an answer stalls. No network names or addresses. |
| Notifications | The notification of the running service, reminders and the player, and the notice that a late answer is ready (Android 13 and later asks for this permission). |
| Calendar, Contacts, Location | The optional features above, only when you ask. |
| Music and audio files | Playing your music. |
| Bluetooth | Using a connected Bluetooth headset for recording and sound. |
| Phone | Only if you turn on "Read the mobile signal for the reserve" in Settings (off by default; Android asks you then). The app reads the signal level (0 to 4) and the type of the mobile network (for example 4G or 5G) to decide how much of a spoken answer to hold back on a weak connection, and writes them into the local event log. It does not read your phone number, calls, the cell id or the operator. Nothing of it leaves the phone. |
| Foreground service, wake lock, vibration | Keeping the app ready for the remote while the screen is off, playing music, and firing reminders and timers on time. |

## How long data is kept and how to delete it

- The developer holds none of your data, so there is nothing to delete on a server. The providers keep data under their own rules; see their policies and your accounts with them.
- Delete chats, notes, reminders, playlists, saved places and memory lines inside the app (Settings > My data on the phone > Memory, or by voice). The mistakes that a chat template remembers are deleted in Settings > My data on the phone > Chat templates; the text you typed into template fields is replaced by changing or emptying the field. A deleted chat stays in the trash for 7 days (you can restore it) and is then removed for good. Documents are deleted in Settings > My data on the phone > Documents (deleting a chat does not delete its documents; deleting a document removes its text, sections, summaries and the passages the assistant kept from it, while a chat title named after it, the "document attached" message and answers that quote it stay in the chats until you delete those chats). Removing a document from one chat, in the chat menu or by voice, does not delete the document.
- Delete everything the app stores: Android Settings > Apps > Audio Agent > Storage > Clear data, or uninstall the app. Files you saved to Music/AudioAgent are separate; delete them in your file manager.
- Revoke a permission at any time in Android Settings > Apps > Audio Agent > Permissions.
- To stop using a provider, delete its key in the app and revoke the key in the provider's console.
- To stop using a remote tool server, switch it off or press "Delete server" in Settings > Connection > "MCP servers" and revoke its key with the server's operator. The server's own copy of your requests is deleted by its operator, not by the app.

## Children

The app is not directed at children under 13 and is not meant to be used by them. It does not knowingly collect their data. The app has no accounts and the developer has no server, so there is nothing for a parent to request from the developer; a parent can delete the data on the phone as described above.

## Security

All traffic to the providers uses HTTPS. For remote tool servers the Settings screen asks for an https address (plain http is accepted only for a server on your own network). Your keys, including the keys of remote tool servers, stay in the app's private storage and are not written to the event log; the app does not additionally encrypt the keys of remote tool servers. Nothing is sold or shared with advertisers.

## Changes to this policy

When the app changes what it handles, this policy is updated and the "Last updated" date changes. The current version is the one at the address linked from the app (Settings > Help and voice commands > Privacy policy).

## Contact

Questions about this policy: nn.popov@gmail.com.
