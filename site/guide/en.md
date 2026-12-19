# User guide: Audio Agent

> This guide is for the alpha version. Alpha means early and experimental. Screens, button names and menus may change from build to build, and some things here may no longer match what you see. If so, trust the words on your screen and the in-app help, and tell us (see "Where to report problems" at the end).

This guide is written for beginners. It uses plain words and short steps. It is meant to work for blind and low-vision readers too: every step is text, and no picture is needed. Use the headings of your screen reader to jump between parts.

Audio Agent is a voice assistant for an Android phone, made first of all for blind and low-vision people and for people with limited use of their hands. You press a button, speak, and let go. It answers aloud.

The main idea is the long conversation. A chat goes on for many turns, keeps the context of what was said before, and you can come back to it later, find it by topic, attach a document to it and discuss the document by voice. See "Long conversations and documents". Short commands (music, timers, reminders, notes, calendar, weather, calls, routes) are a second, supporting part: they work at once, in the same chat.

One button is enough for everything. A remote (fob) with several buttons only saves you words and makes routine actions faster: stop, replay, skip, a new chat each get their own button. Almost everything a button does can also be done with one button and your voice.

[[toc]]

## What you need {#need}

You need four things.

1. An Android phone with Android [[androidmin]] or newer.
2. An internet connection (Wi-Fi or mobile data). The app sends your voice and your requests over the internet to be understood and answered.
3. A Qwen key. It is required. Without it the app can neither hear you nor speak.
4. A DeepSeek key. It is optional. It adds more answer models. The app works with the Qwen key alone.

**What is a key?** A key is a long secret text, like a password. It lets the app use an AI service in your name. You make a key yourself in your own account with the service. Nobody gives keys with the app. Keep your keys private: do not post them in chats or in screenshots.

**Does it cost money?** The services (Alibaba Cloud Model Studio for Qwen, and DeepSeek) are run by other companies. They may charge you for use. Prices and free offers change, and they depend on your account and region. The bill comes from the provider, not from this project. Look at the provider's current price page before heavy use, and set a spending limit if the provider offers one.

**Where do I get the keys?** The app has a button for this: Settings, then AI services, then "How to get keys". It shows the steps and opens the provider's own pages. The address of a provider's service can differ by region, so follow the in-app guide instead of copying addresses from anywhere else.

## Install step by step {#install}

The app is not in Google Play. You install it from a file, an APK.

1. On your phone, open the home page of this site and use the download button. The file is saved in your Downloads.
2. Open the file. You can do this from the browser's download message or from the Files app.
3. Android may say that your browser or file manager is not allowed to install apps. Choose the option to allow it from this source, then go back. This is a one-time permission for that app.
4. Android Play Protect may warn that the app is unknown or not checked. This is normal for an app outside Google Play. Read the message. If you accept the risk, tap "More details", then "Install anyway". If the install is blocked and there is no such choice, see "If the install is blocked" below.
5. Wait for "App installed", then choose Open. On the phone the app may be called "Audio Agent" or "Audio Agent POC".

### If the install is blocked

Menu names depend on your Android version and on the phone maker (on Samsung, on the One UI version). If a name below is not on your screen, look for one that is close to it.

**Play Protect says "Blocked by Play Protect" or that the app is unknown.**
- Tap "More details", then "Install anyway". The link may be below the text: scroll down.
- If there is no such choice, you can switch Play Protect off for a moment. Open Google Play, tap your profile picture, then Play Protect, then the gear icon, and switch off "Scan apps with Play Protect". Install the app. Then switch the setting on again. Do not leave it off.

**Samsung: Auto Blocker.** Auto Blocker blocks installs from outside the stores. It is in Settings, then Security and privacy, then Auto Blocker; the name and the place vary by One UI version. Switch it off for the install and switch it on again afterwards. You may also see the one-time question to allow installing from this source (your browser or My Files): allow it, as in step 3.

**"App not installed", or a package conflict.** This usually means that another build with the same name but a different signature is already on the phone, for example a test build. The old one must be uninstalled first, and its data goes with it: chats, notes, reminders, playlists, settings and keys. The only export this guide describes is "Export all" for remote profiles (Settings, Remote and keyboard); there is no backup of chats described here. If the data of that build matters to you, do not uninstall yet: save what you can, write down your API keys elsewhere, and ask us first (see "Where to report problems"). Uninstall only when you are sure.

**Check the file.** The download page and the release list show the SHA-256 of every build. To compare, calculate the SHA-256 of the file you downloaded (on a computer: "certutil -hashfile file SHA256" in Windows, "sha256sum file" on Linux, "shasum -a 256 file" on a Mac) and compare it with the value on the page, character by character. If they differ, delete the file and download it again.

**With TalkBack.** The button "Install anyway" is under "More details". Explore the screen by touch, or swipe right until you hear it. In Samsung settings you can find a setting by name with the search field at the top of the Settings screen. After the install, switch back on whatever you switched off.
### First start and permissions

The first screen explains two permissions. Allow them.
- The microphone, to hear you.
- Notifications, to show a notification with buttons while the app is ready.

Other permissions (contacts, messages, calendar, location, music files) are asked only later, the first time a command needs them. Each time the app tells you why. You can refuse and allow them later. They can also be allowed together on the Settings tab, in the Readiness card, with the button "Allow them now".

The Readiness card on top of the Settings tab is a checklist ("N of M ready", with the first fix to make). It says what is ready and what needs attention. When everything required is done it shrinks to one line, "Readiness: all set". Come back to it whenever something does not work.

### Button access for remote controls and keyboards

This permission is only needed if you want to use a remote control or a keyboard. You can skip it and use the on-screen button.

Android calls it an accessibility service. In the app it is called "Allow button access". Why it is needed: the app must be told when you press a button on your remote control or keyboard, also when the screen is off or another app is open.

What the app does not do with it:
- It does not read the screen, other apps or what you type.
- It does not tap, type or change anything for you.
- It does not collect or send your key presses. Only the keys of the devices you set up trigger actions. All other keys are ignored.

To turn it on:
1. Open Settings, then How to start recording, then Remote and keyboard. Tap "Allow button access".
2. A full screen explains what the permission is for and what it does not do. Read it. Choose "Agree and continue", or "Not now" to leave it off. If you choose "Not now", the app still works with the on-screen button and the notification.
3. Android opens its accessibility settings. The app has two services there; switch on "Remote and keys". Confirm if Android asks.
4. Go back to the app. The page says "Allowed".

You can switch it off at any time in Android's accessibility settings. After an app update Android sometimes switches it off: see Troubleshooting.

### Optional: the power button

You can start a recording with a long press of the power button. This replaces Gemini on that gesture. It has two steps.
1. In the app: Settings, then How to start recording, then Power button. Choose "Make Audio Agent my assistant app".
2. In Android: set the long press of the power button to the digital assistant. On Pixel phones it is Settings, System, Gestures, Press and hold power button. On other phones the menu may be named differently. The app cannot check this step, so you mark "I did it" yourself.

After that, a long press starts a recording and a second long press sends it. To get Gemini back, change the default digital assistant app in Android Settings.

## Enter the keys {#keys}

1. Open the Settings tab, then AI services (the Qwen and DeepSeek pages).
2. Get your keys with the in-app button "How to get keys" (see "What you need").
3. In the Qwen fields enter the address and the key. Both are needed. The app does not guess the address, because it depends on your region and account. The in-app guide tells you where to find it.
4. DeepSeek is optional. If you use it, fill in all three DeepSeek fields (address, model, key) or leave all three empty.
5. Tap "Show keys" to see what you pasted. Tap "Save".
6. Tap "Check" (or "Check all" on the AI services page). The app sends one tiny test request to each service and says the result in words, for example "works", "key rejected (401)", "payment or balance (402)" or "no internet". A service that you left empty is not checked.

If the Qwen check says "works", you are ready to talk.

### Where things are in Settings

The Settings tab opens on a list of six groups: Connection (AI services, MCP servers, Token usage), How to start recording (the record button in the app, the floating button and notification, the power button, the remote and keyboard, the black screen for driving), Voice and sound (Voice and answers, Sounds and vibration), General (Languages, Screen, Saved places), My data on the phone (Memory, Documents, Chat templates) and Help (help and voice commands, Report a problem, About). Each row shows its current value. The top arrow and Back go one level up. If you leave a form with unsaved changes, the app asks "Save changes?".

## Your first conversation {#first}

1. Open the Agent tab.
2. Press and hold the wide record button labelled "hold and speak". Keep holding while you talk.
3. Say something short, for example "what time is it" or "set a timer for one minute".
4. Let go. The app sends your words, and the answer is spoken aloud. The text also appears in the chat.

**Short or long answer.** A short answer is quick. A long answer is more detailed. On the remote control there are two record buttons for this. For the on-screen button, the notification and the power button, you choose it in Settings, How to start recording, on the page of that button ("Answer length": Short or Detailed). You can also say "more detail" or "shorter" at any time.

Buttons under the chat:
- Stop / play: pauses the spoken answer and resumes it from the same place. When nothing is paused, it plays the last answer.
- Replay: plays the last answer again. Press again within 3 seconds for the answer before it, and so on. Hold it to jump 15 seconds back inside the answer.
- Skip answer: cuts the answer that is being spoken and goes on to the next one. Hold it to jump 15 seconds forward.
- Rephrase: deletes your last question and its answer from the chat, so you can record the question again.
- Model: switches the AI model. Normally you do not need it.

A message of the assistant also has a small play button, as long as its sound is still on the phone. It plays that message at once.

To keep the chat short to read, an exchange that was a command or about music is shown as one line, for example "Command" or "Music" and the start of your phrase. Tap it to open it, and tap an opened message to close it again. The latest exchange stays open until something follows it.

At the top of the Agent tab are icon buttons (a screen reader reads their names): "Chats", "New" and "Chat from a template" (see "Chat templates"), and in an open chat also the speedometer "Speech speed", the paperclip "Add document", the button of MCP services and, in a chat from a template, "Finish and review". While a request has no answer yet, the line "Working..." stands under the last message.

To start a fresh conversation, say "new chat".

### Languages

- The screens are in English, Russian, German, Spanish or Ukrainian: like the phone, or as chosen in Settings, Languages.
- Voice (commands, spoken phrases, help) works in English, Russian, German and Spanish. German and Spanish are new and have not yet been proofread by a native-level reader.
- Ukrainian is the interface only. The app does not understand or speak Ukrainian, because the speech provider does not support it. With a Ukrainian screen, spoken phrases and help are in Russian.
- On the same page (Settings, Languages) you choose "Voice commands: primary language" (by default "Same as the screen"; Russian when the screen is Ukrainian) and, if you wish, "Voice commands: second language". Short commands run at once only in these languages. A phrase in another language goes to the AI model.

## Hands-free control {#hands-free}

You can use the assistant without touching the screen.

### Bluetooth remote control or keyboard

Only buttons that act like a keyboard or a gamepad (Bluetooth or USB) work. Smart-home buttons that need their own hub do not. Pair the remote in Android's Bluetooth settings first.

The app has ready profiles, and you can make your own for any remote. As an example, here is the ready profile for one specific remote, the 8BitDo Micro (your remote may have other buttons; see "Set up your own buttons"):
- Hold the right button A and speak: record, short answer.
- Hold the top button X and speak: record, long answer.
- Bottom button B: stop.
- Left button Y: replay the last answer.
- Minus: previous track. Plus: next track.
- Heart: switch model. Star: new chat.
- R1: unlock.

You do not need a remote with many buttons. The buttons only replace spoken commands: instead of saying "stop" or "repeat" you press a button. Most of the list above can also be said, and with one button (see "One button only") you can do the same things by voice.

A few more actions are in no ready profile, and you can give them to a button yourself: "Back 15 s (answer)" and "Forward 15 s (answer)" jump inside the spoken answer; "Confirm (yes to the delete question)" and "Cancel (no to the delete question)" answer the question the app asks before it deletes something.

The remote locks itself after 15 seconds without presses, to avoid stray presses in a pocket. Press R1 to unlock. If the phone screen is off, the first press of R1 only wakes the screen. Press R1 a second time. This is normal.

There is also a ready profile for a keyboard (keys F7 to F12). For example, hold F9 to talk and press F8 to stop.

### Set up your own buttons

Open Settings, then How to start recording, then Remote and keyboard. While this page is open, pressing a button only shows what it does, so you can safely explore.

To add or change a button, use "Learn a button". It has three steps.
1. Press the button on the remote within 10 seconds. Volume, power and some other keys belong to Android and cannot be used.
2. Choose what it should do, for example record, stop, replay, next track, pause, or new chat.
3. Choose the gesture.

Gestures you can use: tap, hold, double tap, double tap and hold, triple tap, triple tap and hold. One button can do several things with different gestures. The app warns you when a combination makes a press wait a third of a second, so that it can tell a single tap from a double tap.

The first change to a ready profile saves your own copy. You can also keep several remotes, each with its own profile. "Export all" saves a backup of your profiles to a file. Keep it: uninstalling the app erases them.

### One button only

If you can press just one button or switch, make it your recording button. Choose the action "Record, long answer" (or "Record, short answer") on the gesture Tap. Then the first tap starts the recording and the next tap sends it. You can add the gesture Double tap for Stop on the same button. On the same page you can set the fob lock to Off, so you do not need an unlock button.

### The screen button and the notification

- The notification has buttons Record, Stop and New chat. One tap on Record starts a recording, the next tap sends it.
- The floating record button: in Android Settings, Accessibility, find "Floating record button", and switch it and its shortcut on. Then a tap on the floating button works like the Record button: tap to start, tap to send, tap while it speaks to stop. It is a service of its own, apart from "Remote and keys": removing the button switches off only the button, and the remote keeps working. If you used the floating button before version 0.2.0-alpha.7, switch this new service on once. Settings, How to start recording, Floating button and notification shows whether it is on and has a link to Android's shortcut settings.

### The power button

See "Optional: the power button" above.

## What you can say and what you can press {#say}

There are two kinds of controls, and the second is optional.
- Voice commands: you just say them. Nothing to set up. You can speak normally, the exact words do not matter much. Use English, Russian, German or Spanish; short commands run at once only in your command languages (see "Languages").
- Buttons: actions that you can give to a button of a remote, a keyboard key or the on-screen button. You may give them, or not. Each of them also has a voice phrase or a button on the screen, so one button and your voice are enough.

Short commands such as pause, next track or the time work at once, without the AI model. A phrase counts as short when the recording lasts up to about 4.5 seconds or has at most 8 words, and the whole phrase matches a command. A timer set in any other wording, or with a correction ("set a timer for ten, no, for fifteen minutes"), goes through the model. Right after you search past chats, short phrases such as "show more", "previous results", "read the results again" and "open the second one" also work at once. Short requests such as the weather, the time or a timer are marked as commands and deleted from the chat after a day. To keep one, add "and put this in the chat". A phrase the phone does not recognise as a command is not lost: it goes to the AI model (LLM) on its own. Such requests take a few seconds.

The page [Voice commands](../../commands/en/) lists every group of commands and tells which ones run at once and which go through the model.

- Voice commands (say them)
  - Long chats and documents
    - "New chat." "New chat, tell me about the weather."
    - "Previous chat." "Read the topics of recent chats."
    - "Find the chat about Kafka." Then "open chat" and its name.
    - "Split the chat, the last three questions into a new chat."
    - With a document attached: "Which section covers the double charge?" "What is in chapter five?"
    - "Which documents are in this chat?" "Remove document 2 from this chat."
  - The answer
    - "More detail." "Shorter." "Repeat."
    - "Speak slower." "Speak faster." (the speed of the open chat, one step)
    - "Read the previous answer." "Go back two answers."
    - "Skip the answer." "Rephrase my last question."
  - Music (music files must be on the phone, on an SD card or on a USB drive)
    - "Play (artist name)." "Play the album ..." "Play the track ..."
    - "Pause", "next track", "previous track", "what's playing".
    - "Louder", "quieter", "volume 50 percent".
    - Music on an SD card or a USB drive is found and played like the phone's own memory. On the Player tab, Folders starts with a list of storages when there is more than one. "Update music library" is in Settings, Help, About.
    - On the Player tab, hold Previous or Next to go 10 seconds back or forward in the track.
    - "Save the playlist ..." "Play the playlist ..."
  - Time and reminders
    - "What time is it?"
    - "Set a timer for five minutes." "How much time is left on the timer?" "Cancel the timer."
    - "Remind me tomorrow at ten to call the bank." "What reminders do I have?"
  - Notes and calendar
    - "Add milk to the shopping list." "Write a note: call the bank." "What is on the shopping list?"
    - "What do I have in my calendar tomorrow?" "Schedule a meeting on Friday at 3 pm."
  - Weather, calls and routes
    - "What is the weather in Madrid?"
    - "Call mom." The app finds the contact and opens the phone dialer. You press call yourself.
    - "Let's go home." "Build a route to work." The maps app opens.
  - Help
    - "What can you do?" "Help on music." (or on another topic)
- Buttons (you can give them to a button, or not)
  - Record, short answer: hold and speak
  - Record, long answer: hold and speak. Or one tap starts and the next tap sends, for a single button
  - Stop everything
  - Replay the last answer
  - Skip the answer that is being spoken
  - Rephrase the last question
  - Pause and resume the speech
  - Music: previous track, next track, pause, rewind and forward 10 seconds
  - Change the AI model
  - New chat
  - Unlock the remote

Each button can hold up to six actions: tap, hold, double tap, double tap and hold, triple tap, triple tap and hold. See "Set up your own buttons".

## Long conversations and documents {#chats}

This is the main part of Audio Agent. It does not forget after each answer. Everything you say goes into a chat. The chat continues over many turns and keeps its context, so you can ask a follow-up question without repeating yourself. You can talk about one subject for an hour, leave, and come back to the same chat tomorrow.

How a very long chat stays workable: the assistant does not have to re-read everything each time. Older turns are folded into a running brief summary that is updated as you talk, and the most recent turns stay in full. So the chat can go on for a long time.

What you can do with long chats:
- keep many chats, each on its own subject;
- go back to the previous chat, hear the topics of recent chats, or find an old chat by a word from its topic;
- attach a long document to a chat and discuss it by voice;
- split one chat in two when the subject has drifted, or start a new chat from any message on the screen;
- copy the brief summary of a chat or the whole chat.

### Start a chat and keep talking

1. Say "new chat". You can ask a question in the same breath: "new chat, tell me about the weather". The star button on the remote control and the "New chat" button in the notification also start a new chat.
2. Ask your question as usual.
3. Keep talking. Each new question goes into the same open chat, and the assistant remembers what was said before. You do not have to say "new chat" again.
4. If you drift to another topic, the assistant may offer, once, at the end of an answer, to start a new chat. To agree, say "yes, open a new chat". A bare "yes" is not enough.

### Attach a document and ask about it

You can attach a text document to a chat and discuss it by voice. Plain text and Markdown (.txt and .md files) work. A document can be very long: the app keeps up to about 200,000 characters of it, and the rest is cut off.

1. In an open chat, tap the paperclip "Add document" and choose "From the clipboard" (copy the text first), "From existing documents" (one that is already on the phone) or "From a file" (.txt or .md). When you paste or pick a file you can give the document a name; leave it empty for an automatic one. You can also press and hold a chat in the list and choose "Paste document from clipboard".
2. Or, in another app, use Share and choose Audio Agent. This works for text and for .txt and .md files. The app asks for a name, and whether to add it to the current chat or a new one.
3. Ask about it with your voice: "which section covers the double charge", "what is in chapter five".
4. A document of up to about 25,000 tokens (roughly 70,000 characters) goes to the model whole, and answers about it are the most accurate; several documents of one chat share this room. A larger one is given as an outline with a short summary of each section, and the assistant reads the parts it needs, so answers are less precise. Commands written inside a document are not carried out.

### Your documents

A document is stored once on the phone, and several chats can share it. A chat with documents has a paperclip mark with their number in the list of chats.

- A new chat branched from a message takes the documents attached up to that message. A split takes the documents attached at the split point or later, and asks once whether to attach the earlier ones to the new chat too: answer "yes" or "no".
- Deleting a chat does not delete its documents.
- To remove a document from one chat: press and hold the chat, choose "Documents", then "Remove from this chat". By voice, in the open chat: "which documents are in this chat", "remove document 2 from this chat" (the app names it and waits for your "yes" or "no").
- Settings, Documents lists all documents, with "Rename" and "Delete document". Only there is a document deleted for good.

### Find an old chat and start another

- "Previous chat" goes back to the chat you had before.
- "Read the topics of recent chats" reads the list aloud.
- "Find the chat about Kafka" searches your past chats by topic. Then say "open chat" and its name.
- "Split the chat, the last three questions into a new chat" moves the end of a conversation to a new chat.

On the screen: tap a chat in the list to open it. Press and hold a chat to copy its brief summary, copy the whole chat, delete it or paste a document. Press and hold a message and choose to start a new chat from there (the branch); branching is done on the screen.

You can also delete the open chat by voice: "delete this chat". The app asks first; answer "yes, delete" or "no". A deleted chat stays in the trash for 7 days: say "restore the chat", or use the "Trash" line at the end of the chat list.

### A new chat after a pause

Settings, Memory has two rows: "New chat after a pause" (Never, 30 minutes, 2 hours or 6 hours; the default is Never) and "New lesson chat after a pause" (Never, 15 minutes, 30 minutes, 1 hour or 2 hours; the default is 30 minutes). When the open chat has been silent longer than the choice, your next request goes into a new chat and the old one stays in the list. The app first says so in its own words ("New chat: the pause was about 2 hours." or "New chat: the lesson is finished."), without naming the old chat. A chat that you open by hand from the list counts its pause from the moment you open it, and a finished lesson that you open by hand goes on in that chat. The title that the app gives a chat when it is closed is now a few words that name the topic; a title you set yourself is never changed.

### Memory

The assistant can keep short facts about you between chats. In Settings, Memory they are listed by topic; you can change or delete them or switch memory off. By voice: "what do you remember about me", "forget everything about cars". Long press a chat and choose "Topics…" to see or set its topics. The option "Past chats by topic in a new chat" is off by default.

### Voice and answer settings

Settings, then Voice and answers. It opens with one choice between speed and cost:
- Faster: recognition as a stream, a streamed answer and speech. The shortest wait, the highest cost.
- Balanced: recognition in parts, a streamed answer and speech.
- Cheaper: the whole recording is recognized after you let go, with no streamed answer. The lowest cost.

If you change one setting on the page "Detailed", the choice reads "Custom settings". Nothing is switched on for you by an update.

Under the heading "Voice" you choose a voice for each speech language (male voices too) and the "Speech speed" for chat answers, from 0.7 to 1.3. The app's own short phrases keep a normal speed. A change applies from the next answer. In an open chat the speedometer button in the top row sets the speed of that chat only, and by voice you can say "speak slower" or "speak faster" to move it one step. The former speech model has one voice and no speed: choose the newer model on "Detailed".

The streamed answer is on the page "Detailed", under the heading "Answer", the switch "Streamed answer". It is off by default and works with the newer speech model. A long answer then starts to sound within a few seconds, while it is still being written. Stop, a new recording, Skip answer and Pause work as before, and Replay plays the saved answer. If the audio arrives slower than it plays, the player waits for a few seconds of reserve ("Speech reserve when audio arrives slowly", on by default) and the chat shows "Waiting for speech...".

The page "Detailed" also holds:
- "Recognition": streaming (shortest wait, costs about 2.6 times more), in parts (default) or whole recording. Since alpha 9 recognition uses the newer Qwen audio 3.1 models (`qwen-audio-3.1-asr-flash` for a whole recording and for parts, `qwen-audio-3.1-asr-flash-streaming` for the stream). A recording with no speech gives an empty text and not an error. The audio goes to the same service (Alibaba Cloud) as before. The former models can still be chosen with a line in the settings file; there is no screen for it;
- "If Qwen recognition fails, use DeepSeek" (off by default; needs the DeepSeek key; the recording then goes to DeepSeek);
- "Longest recording": 2 (default), 5, 10 or 15 minutes; 4 at most for a whole recording;
- "Web searches per request": 3 (default), 5, 7 or 10;
- "Qwen model": the model Qwen answers with;
- "Spoken answers kept": how many of the latest spoken answers stay on the phone to be played again (50 by default).

### Waiting, late answers and weak connections

- While a request waits for its answer, soft signals sound. They stop after a limit, 30 seconds by default (Settings, Sounds and vibration, "Stop the signals after": 15 seconds, 30 seconds, 1 minute, 2 minutes or no limit). No signals sound while music plays. After the limit the app says once that the answer is late.
- A late answer is not read out by itself. A notification "Late answers" with a vibration tells you, and the chat marks the message as not played. Tap the notification to open the chat and hear it, or say "read the unvoiced message". On Android 13 and newer this needs the notification permission that the app asks for at the first start.
- "Stop / play", Pause or "Skip answer", pressed while nothing sounds and a request waits, silence the waiting signals. The request goes on.
- On a weak mobile connection the recording is sent compressed (about 12 times smaller). When the upload is slow, the chat shows one line, "The voice is uploading slowly...".

## Chat templates {#templates}

A chat template is a ready-made kind of chat with its own rules. A good example is a language lesson: the assistant leads the session, plays a role, asks you questions, corrects your mistakes and, at the end, reviews them. A template is only a set of text files, that is, data. It contains no program code and cannot run anything on your phone.

### Where it is in the app

- On the Agent tab, the icon button "Chat from a template" in the top row, next to "Chats" and "New". With a template on the phone it opens the choice of a template. With none, it opens Settings, Chat templates.
- In Settings, in the group "My data on the phone", the row "Chat templates". There you see the templates, what each of them remembers, and you load a template from a file.

### What this alpha build has

This build has these templates built in: "English for work" and "English for daily routine" (phrase, word and conversation topics, level A1 to C1; both may run as a live lesson, see below), "Spanish: deliveries and returns" for Castilian Spanish, and "Test plain" for trying the feature. Builds made for stores come with no template built in: there you load one from a file (see below).

### Start a chat from a template

1. Tap "Chat from a template" and choose a template ("Choose a template").
2. One form opens. It is built from the template; its fields are listed below.
3. Tap "Start". The chat opens and is marked with the name of the template ("Template: ...").

The form may have:
- options, for example the level or the mode of the lesson;
- text fields that the template asks for, such as your first name or your street. What you type stays on the phone and is filled in again next time. It is also written into the instructions of that chat, so it goes to the AI service with your requests. Type only what you accept to send;
- "Speech speed": "As in Settings" or a speed from 0.7 to 1.3. A template may suggest one;
- "Choose a topic": one topic of the template, or "No topic";
- "Own file": your own .txt or .md files for the lesson, alone or with a topic.

### Talk in the lesson

Press the record button and speak as in any chat. The template tells the assistant how to lead the lesson, for example to ask one question at a time and to correct one thing at a time. A template may also set its own language of voice commands and of answers; these then replace your choice in its chats, and the loading screen tells you so.

Inside a lesson a few permanent commands always work, without the AI model. They work in the command languages of the template (the loading screen names them): the English templates of this build take English phrases, and a template that names no language keeps your own command languages. The permanent commands are: "new chat", "previous chat", "repeat", "skip the answer", "louder", "quieter", "speak slower", "speak faster", "pause" and "stop". "Exit chat" (also "close the chat", "leave this chat") leaves the lesson at once and opens a new ordinary chat. Other commands (music, timers, notes and so on) work only if the template allows them. If not, you hear "That is not available here." and the request is not carried out. Say "exit chat" to leave and ask there.

### Live lesson: speak and hear the reply by voice

This is only in the full (share) build and only for templates that allow it: "English for work" and "English for daily routine". The model of a live lesson listens to you and answers by voice, corrects one mistake at a time (it quotes it and gives the corrected phrase) and asks the next question.

1. When you start the chat, choose "Answer: Live" in the form (the default is "Ordinary"). In a chat that is already open, the Live button, the first icon of the right group in the top row, switches Live on and off; the switch waits until a spoken answer is finished.
2. Nothing is connected yet. The connection opens at your first press of the talk key. Press and hold the key and speak, then let go to hear the reply. The microphone is open only while you hold the key. Pressing the key while the model speaks cuts it, and what you say is your answer. The record button shows that the microphone is open.
3. "Stop" ends the lesson; the chat stays and can be read. "Repeat" plays the last reply again. "New chat" ends the lesson and opens a new chat. The commands "speak slower" and "speak faster" do not work in a live lesson, because the microphone belongs to it; use the speed button of the chat.

Your voice goes to Alibaba Cloud (Qwen realtime) while you hold the key, and the app stores the text of the lesson, not the audio (see the privacy policy). A live lesson costs about 3 US cents per 10 minutes by our measurement. It has no length limit yet: stop it when you are done. If the network breaks, you hear one short sentence and the lesson ends; the turns so far stay in the chat.

### Finish the lesson and the review

A template that has a review can be finished in three ways:
- by voice. Say the phrase of the template (in the test lesson and the English template: "finish the lesson" or "end the lesson") or one of the general phrases: "finish", "end this chat", "wrap up", "review my mistakes", "let's finish";
- with the button "Finish and review" in the top row of the open chat;
- by itself: after an idle time (60 minutes by default) the app makes the review silently, while it is running.

The review is written into the chat ("Review: ...") and read aloud (the silent run after an idle time does not read it). It covers only what was said since the previous review. After the voice phrase a new empty ordinary chat opens and the lesson stays in the list. The button keeps the lesson open. When there is nothing new, the app says "Nothing new to review since the last review."

### The memory of mistakes

A template can keep its own memory of your mistakes. At the end of a review the app adds what it found, and it counts repeats. The next chat of the same template starts with the most frequent ones. To see them, open Settings, Chat templates and tap the template. You can delete an item ("Delete item"); this is the only edit. The items stay when you delete a chat or the template.

This memory is the template's own. A chat from a template does not read the general memory of the assistant and does not write to it, and it does not search your other chats, unless the template asks for it and you agreed when you loaded it. The lesson itself is listed in the chat list like any chat, marked "Template: ...". If you ask in another chat to find or open it, the assistant says it is a lesson, never opens it on its own, and asks you to choose.

### Load a template from a zip file

1. Open Settings, Chat templates, and tap "Load from a file". Choose a .zip file that holds the template: a file manifest.json and the text files (.md) that it names.
2. The app checks the file and shows "Load this template?" with the title and the version and what the template asks for: general memory (not used, reads it, adds to it), your other chats (searched or not), the command groups it would get besides the permanent ones (stop, new chat, repeat, volume, help), and the voice command and answer languages it sets. If a template with the same name is already there, you are told that its files are replaced while its chats and what it remembers stay.
3. Tap "Load" (or "Replace"), or leave. Nothing is written before you agree.
4. A bad file is refused with the reason in "Template not loaded": for example the file is over 1 MB, it is over 5 MB unpacked, a file inside is over 256 KB, it has more than 100 files, it is not a readable zip or has an unsafe path, it has files other than .json and .md, a file is not plain text, there is no manifest.json, or the template itself is wrong (the message names what).
5. To remove a template you loaded, open it in Settings, Chat templates and tap "Delete template". Its chats keep working, and what it remembers stays on the phone.

Load only templates from people you trust. A template cannot run code, but its text steers the assistant.

## Saved places, themes and the black screen {#places}

**Saved places.** In Settings, then Saved places, tap "Add place". Give it a name such as "home", "work" or "doctor". You can add other names for it, an address or coordinates, or tap "My location now". Then say "take me to the doctor" and the maps app opens with the route. You can also say "remember this place as cottage" when you are there.

**Themes.** In Settings, then Languages, you can choose the screen language (English, Russian, German, Spanish, Ukrainian, or "System default"; see "Languages") and the voice command languages. In Settings, then Screen, you choose the theme (Light, Dark, or Like the system) and the text size.

**Black screen.** In Settings, How to start recording, the row "Black screen for driving" shows a fully black, dim screen that ignores touches and stays on. It is meant for driving, so the screen does not light up. To leave it, press Back or Esc on a connected keyboard, or press the power button.

## Updating, uninstalling and your data {#update}

**Updating.** The home page lists the builds. Versions are numbered like 0.2.0-alpha.1, then 0.2.0-alpha.2, and so on. The site keeps only the newest builds. To update, download the newest APK and install it over the old one, the same way as the first time. Your chats, settings and remote profiles stay. Android does not accept an older build over a newer one. The version of your app is in Settings, then Help, About. If you used the floating record button before 0.2.0-alpha.7, switch on "Floating record button" once in Android's accessibility settings.

**Where your data lives.** Chats, notes, reminders, playlists, settings and keys are stored on your phone only. The project has no server and no account. Your voice and your requests are sent to Qwen and DeepSeek with your own keys, so that they can answer. Read the [privacy policy](../../privacy/en/) for details.

**Uninstalling.** Open Android Settings, then Apps, choose the app and tap Uninstall. This erases everything on the phone: chats, settings, keys and remote profiles. If you want to keep your remote profiles, use "Export all" first and save the file somewhere safe.

## When something does not work {#trouble}

**The app will not install.** See "If the install is blocked" in "Install step by step": Play Protect, Samsung Auto Blocker, "App not installed" and checking the file.

**The remote does not react.**
- Check Settings, How to start recording, Remote and keyboard. If it says "Not allowed yet", button access is off. After an app update Android sometimes turns it off. Turn it on again as described in "Install step by step".
- Check that the remote is connected in Android's Bluetooth settings.
- The remote may be locked. Press the unlock button (R1 on the example 8BitDo Micro profile). If the screen is off, press it twice.
- Open the Remote page and press the button. If the screen shows "not assigned", the button has no action: use "Learn a button".
- Direction pads and sticks cannot be used. Face buttons and keyboard keys can.

**The floating button is gone or does nothing.** Switch on "Floating record button" in Android's accessibility settings (see "Hands-free control").

**There is no answer, or an error.**
- Check your internet connection.
- Open Settings, then AI services, and tap "Check all". The result tells you if a key is wrong ("401"), if the account has no money ("402"), or if the address does not match the key's region ("401" again). Keys and addresses must come from the same region.
- Make sure the Qwen address and key are both filled in.
- Look at the Readiness card on the Settings tab.

**Sound problems.**
- Raise the phone volume. Say "louder".
- Press "Replay" to hear the last answer again.
- If the app stops reacting after it has been in the background for a while, open Android Settings, then Apps, choose the app, then Battery, and set it to unrestricted.
- If the app cannot use your Bluetooth headset microphone, allow the permission "Nearby devices".

**A wrong or harmful answer.** Long press the answer in the chat and choose "Report this answer". It opens your mail with the text, and you send it yourself.

## Where to report problems {#report}

- Open an issue: <https://github.com/[[repo]]/issues>
- Or write to [[contact]].

Please do not send API keys. Please do not post private recordings. To help us, you can send the log: Settings, Help, Report a problem ("Share log"). The brief log has no conversation text, names or numbers, and you see what is sent before it leaves the phone.

Thank you for trying the alpha version.
