# Privacy Policy — Ipi

**App:** Ipi (Ipi Ai), `ai.ipi.ipi_ai`
**Contact:** ipi.ai.companion@gmail.com
**Effective:** 12 December 2026

The same text in other languages: [Русский](privacy-policy.md) ·
[Deutsch](privacy-policy-de.md) · [Español](privacy-policy-es.md) ·
[Français](privacy-policy-fr.md) · [Português (Brasil)](privacy-policy-pt.md). A short
version, in the user's own language, also lives inside the app:
**Settings → Privacy**. It opens without an internet connection, like
everything else here.

---

## In short

Ipi is a companion that lives on your phone. The neural network, the
memory, the conversations, the books and the profile all stay on the
device. We run no server of our own, we create no account for you, and
there is nowhere for your conversations to be sent.

**There is one exception, and you switch it on yourself.** In the settings
you can choose where Ipi's mind lives: on the phone (the default) or
**"by key"** — someone else's neural network, over the internet. That
second path behaves differently in everything to do with privacy, and it
has its own section below: [The mind by key](#the-mind-by-key--a-second-path-and-not-a-private-one).
While the mind on the phone is chosen, everything written here holds
without reservations.

We do **not** collect, store or share:

- your conversations with Ipi, roleplay chats or shared reading;
- what Ipi remembers about you, or your "About you" card;
- voice recordings, or the text the speech recogniser produced;
- photos and files you attached;
- your phone number, email, contacts, or Ipi's address book;
- your **location** — the app never asks for it at all.

---

## What leaves the device, and when

The internet is a **separate switch** (Settings → Internet) that an adult can
optionally lock behind a **four-digit parent code** (Settings → Privacy). While
it is off, nothing goes out at all.

While it is on, a request goes out **only when you ask for something**,
and it carries only what the answer needs:

| What you did | What goes out | Where |
| --- | --- | --- |
| asked about the weather | the name of the city; if the Open-Meteo forecast does not answer — that city's coordinates (not yours) | Open-Meteo; if it is silent — MET Norway |
| asked a factual question | the word you asked about | Wikipedia, Wikidata |
| asked for an exchange rate | nothing beyond the rate request itself | CBR, CoinGecko |
| asked for news | nothing beyond fetching the feed | the publishers' own feeds |
| gave a link | that link | the site you named |
| asked for a picture | the search word | Wikimedia Commons |
| asked about science | the search word | Europe PMC |

Your name, Ipi's memory, your profile and the surrounding messages are
**not** part of those requests. We add no device identifier of any kind.

### Metadata catalog and app news (`remote-config.json`)

While the internet switch is on, the app performs a plain anonymous read-only
GET request at most once every 12–24 hours (or when you explicitly tap "Check
for updates") to its public static JSON file on GitHub Pages
(`ernyzed-cyber.github.io`, mirror `raw.githubusercontent.com`):

- cloud AI provider model lists, key-page URLs, and regional availability hints;
- links to official Ipi Ai community spaces (Telegram, Discord; and VK outside
  Google Play builds);
- app update notices and important Ipi Ai announcements.

Zero cookies, API keys, usernames, or device identifiers are transmitted in
this request, and API server endpoints (`baseUrl`) are never altered remotely.
When the internet switch is off, this request does not run at all. Community
news and hints can also be switched off separately in the app settings.

### Worlds, scenes, cards and dialog fragments

Roleplay **Worlds**, **Scenes**, exported `.ipishare` files, PNG character
cards, and **Dialog Fragments** are created and stored **locally on your
device**. The app never uploads them automatically — they leave your device
only when you explicitly tap "Share" and pick a messenger or another app
(after which that service's own rules apply).

## Who can see those requests

Ipi contacts these sources **directly from your phone**. There is no
server of ours in between — so there are no "developer server logs"
either. The source itself, like any website, sees the ordinary things:
the IP address of your connection, the time, and the text of the request.
Their rules are their own:

| Source | What for | Addresses |
| --- | --- | --- |
| Open-Meteo | weather and city lookup | `api.open-meteo.com`, `geocoding-api.open-meteo.com`, `open-meteo.com` |
| MET Norway (Norwegian Meteorological Institute) | backup weather forecast — only when Open-Meteo does not answer | `api.met.no` |
| Wikimedia: Wikipedia, Wikidata | reference answers and pictures by word (Commons) | `ru.wikipedia.org`, `en.wikipedia.org`, `de.wikipedia.org`, `fr.wikipedia.org`, `es.wikipedia.org`, `pt.wikipedia.org`, `api.wikimedia.org`, `query.wikidata.org`, `upload.wikimedia.org`, `commons.wikimedia.org` |
| Central Bank of Russia rates | currency rates | `www.cbr.ru` |
| CoinGecko | cryptocurrency rates | `api.coingecko.com`, `www.coingecko.com` |
| Europe PMC | scientific articles | `www.ebi.ac.uk` |
| Publisher feeds (RSS/Atom) | news | the publishers' own addresses, for the topics you enabled |
| Telegram: bot interface | your own bot, optional | `api.telegram.org`, `t.me` |
| Discord: bot interface | your own bot, optional; official community server (only on user tap) | `discord.com`, `discord.gg`, `gateway.discord.gg`, `cdn.discordapp.com`, `media.discordapp.net` |
| VK (VKontakte): community interface | your own community bot, optional (disabled in Google Play builds) | `api.vk.ru`, `vk.ru`, `vk.com`, `userapi.com`, `vkuserphoto.ru` |
| Ipi's brain: the Gemma model file | downloaded once | `huggingface.co`, `hf-mirror.com` |
| "Ipi can" videos on the facet trail | downloaded when you press "Download the video", each one once (about 2 MB); only the file request itself reaches the server | `huggingface.co`, `hf-mirror.com` |
| Hearing: Vosk models | downloaded on request | `alphacephei.com` |
| Voice: sherpa-onnx models | downloaded on request | `github.com` |
| The mind by key (if you chose it and gave consent) | the conversation itself, context, attachments and memory (plus your picture prompt when you press "Draw") | `api.anthropic.com`, `api.openai.com`, `generativelanguage.googleapis.com`, `api.x.ai`, `api.deepseek.com`, `api.mistral.ai`, `api.groq.com`, `api.z.ai`, `oai.endpoints.kepler.ai.cloud.ovh.net`, `opencode.ai`, `api.cerebras.ai`, `integrate.api.nvidia.com`, `openrouter.ai`; the pages where keys are issued — `console.anthropic.com`, `platform.claude.com`, `platform.openai.com`, `aistudio.google.com`, `console.x.ai`, `platform.deepseek.com`, `console.mistral.ai`, `console.groq.com`, `z.ai`, `endpoints.ai.cloud.ovh.net`, `cloud.cerebras.ai`, `build.nvidia.com` |
| Ipi metadata & news catalog (read-only) | updates public key-page links, model lists, official community links and app update notices up to once every 12–24 hours, only while the internet switch is on; zero personal data, keys, cookies or device identifiers are sent | `raw.githubusercontent.com`, `ernyzed-cyber.github.io` |
| App stores (only when you tap "Update") | opens the official Ipi Ai page in your build's store | `play.google.com` (Google Play), `rustore.ru` / `www.rustore.ru` (RuStore) |
| MCP tools (if you connected any) | the data of a call you allowed; with a browser sign-in — the app registration and the access-token exchange | presets — `mcp.context7.com`, `mcp.deepwiki.com`, `api.githubcopilot.com`, `mcp.notion.com`; any others — the ones you entered yourself |

Their terms differ and all of them are open: Open-Meteo is CC-BY 4.0,
MET Norway is CC-BY 4.0 and NLOD 2.0, Wikimedia is CC-BY-SA and CC0 (every picture on Commons carries its own
licence and author, and Ipi names both), the Central Bank and Europe PMC
publish open data, and the brain, hearing and voice models are Apache 2.0.
Feeds are read under the publishers' own rules, and Telegram under its own.

## The neural network is downloaded once

To let Ipi speak, the app downloads a Gemma model file from Hugging Face
once (about 2.6 GB or 3.6 GB, depending on which brain you chose). After
that it thinks **without the internet**. Your words are not used to train
that model and they never leave the device: it runs on your phone the way
a calculator would.

## The mind by key — a second path, and not a private one

By default Ipi thinks with a neural network that sits on your phone, and
nothing leaves the device. But in the settings ("Ipi's brain" → "Where the
mind lives") you can choose a second path: **someone else's neural network
answers, over the internet**, using a key that you obtain and pay for
yourself.

That choice is yours, and it is off by default. While it is off, the app
never contacts those addresses at all.

**If you turn it on, there is no privacy on this path, and we say so
plainly.** Everything Ipi needs in order to answer goes to the provider's
server:

- your messages and Ipi's replies in that conversation;
- photos and files you attached;
- **Ipi's memory about you** and your "About you" card;
- the digests of the beginnings of long conversations;
- your tasks and reminders, when Ipi answers about them.

We still do not see any of it: no server of ours takes part in this route
— the phone connects to the provider directly. But the provider does see
it, and what happens to it is decided by **their** rules, not ours. Read
them before you switch this on: Anthropic, OpenAI, Google, xAI (Grok),
DeepSeek, Mistral, Groq, Z.ai, OVHcloud, OpenCode, Cerebras, NVIDIA NIM and
OpenRouter each have their own, and they
change independently of us. If you entered **your own address**, the
rules are those of whoever runs that server.

Two additional notes for **Multi-Key Pool** and **NVIDIA NIM trial keys**:

- **Multi-Key Pool (failover and round-robin):** if you enable a pool of
  multiple providers, your requests (including conversation context,
  attachments, and Ipi's memory) are sent **only to the providers you
  explicitly enabled in your pool** with saved keys (on rate limits, errors,
  or in round-robin mode, a turn may route to another enabled provider in
  your pool). Nothing is sent to providers outside your enabled pool, and
  each provider added to the pool requires your explicit confirmation;
- **NVIDIA NIM trial logging notice:** under NVIDIA NIM's free trial /
  preview terms (`build.nvidia.com`, `integrate.api.nvidia.com`), NVIDIA may
  log and retain prompts and outputs (for example, for safety monitoring and
  service evaluation). Do not send sensitive personal information through a
  free NVIDIA NIM trial key.

Three more things worth knowing:

- **the mind by key requires your explicit confirmation** before first use and
  lives behind the internet switch (optionally locked with a four-digit parent
  code). With the internet off, Ipi says so in words and does not go out;
- **cross-border data transfer:** your chosen AI provider's servers may be
  located outside your country; by connecting your own API key you accept that
  provider's privacy policy, terms, and jurisdiction;
- **the key is stored on your phone only**, in a separate file. It never
  travels in the settings export file, in a report about a reply, or in
  the diary; on screen only its last four characters are shown;
- **you can go back at any moment**, with a single switch. The downloaded
  brain stays where it is, and so do your conversations and memory.

## Tools (MCP) are optional

The mind by key can use **tools** — other people's servers that you
connect yourself ("Ipi's brain" → "Mind by key" → "Tool servers"):
documentation search, GitHub and others. None are connected by default,
and until you add one, Ipi never contacts those addresses.

If you have connected a server:

- **before every call Ipi shows a card** — which service, which tool and
  what data will be sent — and makes the call only when you tap "Allow",
  or if you marked that tool "Trust" in advance. Adding a server and
  marking a tool "Trust" both require the four-digit code;
- **the tool's server receives the data of that call** — exactly what the
  card shows — and your key for that server, if you entered one. What the
  server does with it is decided by **its** rules;
- **the tool's answer goes to the provider of the mind by key**, together
  with the rest of the conversation, so that Ipi can answer from it;
- tools work **only with the internet switched on**, and only in the
  ordinary chat: role-play chats, the book and calls do not see them;
- **server keys are stored on your device only**, in a separate file:
  they never travel in the settings export file and are never written to
  the diary.

Some services (Notion, for example) let you in not with a key but with a
**browser sign-in**. Ipi then opens the service's own sign-in page in your
browser — you type your login and password there, and Ipi never sees
them. Before the first sign-in, Ipi registers with the service as an app
called "Ipi". After you sign in, the service issues an access token; it is
stored on your device only, next to the server keys, and just like them
it never travels in the settings export file or into the diary. "Sign
out" on the server's page erases it. Signing in requires the four-digit
code.

The presets in the settings point to `mcp.context7.com` and
`mcp.deepwiki.com` (documentation search), to `api.githubcopilot.com`
(GitHub) and to `mcp.notion.com` (Notion). Any other address is one you
enter yourself — and then the rules are those of whoever runs that server.

## Sharper speech recognition on a computer is optional

On a computer, Ipi hears commands with its own small model, right on the
device. "Sharper speech recognition" listens once more, with a bigger
model, to a phrase you have already said, and it works in one of two ways
— you choose:

- **on this same computer** — with the whisper program, which you point
  to yourself. Ipi starts it without any windows and closes it together
  with itself; the recording goes nowhere;
- **over the internet, with your own key** — at OpenRouter, Groq, OpenAI,
  or on a server at an address you typed in yourself. Then **the recording
  of the phrase you said to Ipi goes to that provider**, and what happens
  to it is decided by **their** rules. This works only with the internet
  switched on; the key is stored in a separate file on the computer and
  never travels anywhere.

In a call and in a voice note, only the reply itself is sent for
transcription — the piece the small model has already marked as speech.
The sound of the room between replies goes nowhere. Sharper speech
recognition is off by default.

## Telegram, Discord and VK are optional

Ipi can answer in Telegram, Discord and VK through **your own bot** (on VK
the bot is your own community): you create the token or key yourself and
enter it yourself. If you turn that on, your messages travel through that
messenger, and **its** rules apply to them, not ours. If you never turn it
on, Ipi does not contact it at all.

On a computer you can separately turn on the **Telegram, Discord or VK
remote**: you send your computer's bot (on VK, your computer's community) a
command, and Ipi carries it out on the computer; the Ipi Code console works
there too. Commands, replies, and any screenshots or files you ask for or
send travel through that messenger into your chat with the bot. A file you
pick in the phone's remote with "Send to Telegram", "Send to Discord" or
"Send to VK" travels the same way: the computer sends it, the phone only
asks. The remote is off by default, and each messenger has its own
switch.

### Guests and group chats

The bot owner decides whether to allow other people (guests) or group chats to
talk to their bot. By default strangers are ignored, and passive listening to
unaddressed group chatter is **off by default** (only enabled if the owner
explicitly switches it on, and never collects messages from unapproved users).

When the owner uses a **cloud mind by key**:

- **mandatory per-guest consent:** before the app sends any guest's message to
  the cloud AI (in DM or in a group), the bot shows that guest the exact data
  sent with every request (message text, recent chat context, name/username,
  saved guest notes/cards, and attached photos/files), the provider and model
  name, and a link to this policy. Until the guest taps the confirmation button
  (or sends `/agree`), the code refuses to send their messages to the cloud AI;
  changing cloud providers requires fresh consent;
- **first-contact group notice:** the first time the bot replies in a group
  using a cloud AI, it posts a clear notice naming the provider, linking this
  policy, and listing the commands below;
- **commands available to every participant** in Telegram, Discord and VK:
  - `/privacy` — shows which brain is active (local or cloud provider and
    model), what data is stored or transmitted, and links this policy;
  - `/forget` — deletes that participant's chat history, guest notes/cards,
    role facts, and cloud consent from the owner's device;
  - `/report [reason]` (in reply to a bot message) — logs a report for the
    owner (with provider/model) and attempts to delete the reported bot message.

## Reporting a reply

Every reply from Ipi has a "report" button underneath it — covering both model
mistakes and AI safety categories (harmful or dangerous advice, hate speech,
sexual/18+ content, harassment or threats). Submitting a report **immediately
hides the flagged reply** in chat (with an option to reveal it locally); the
report is stored **on your phone** and goes nowhere on its own.

You can send it by email to ipi.ai.companion@gmail.com: the app shows you
the finished email in full — word for word what will be sent — and opens
your mail app with it. Pressing "send" is up to you. The email contains
only your question, Ipi's reply, the reason you chose, anything you added
in your own words, the time, the language, the brain size, a note saying
whether the reply was assembled by code or written by the model, and (for
cloud replies) the provider and model name. Ipi's memory, your profile and the
surrounding messages are not in it.

We read those emails in order to fix Ipi's mistakes. Any answer goes back
to the address you wrote from.

## Diagnostic diary

Writing diagnostic logs to disk is **off by default** (Settings → Privacy →
"Diagnostic diary"). Even when enabled, personal memory facts, raw search
queries, image prompts, and speech transcripts are never written — only
technical events and counters. Using "Forget everything" or turning the switch
off deletes the diagnostic files.

## Android permissions and why

- **Internet** — everything in the table above, and only while the switch
  is on;
- **Microphone** — voice messages and voice conversation. The audio is
  recognised **on the device** and is not sent anywhere;
- **Camera** — taking a photo to attach to chat, only when you press the
  camera button yourself;
- **Calendar (read and write)** — only when you ask Ipi to check your schedule
  or add an event to your device calendar;
- **Do Not Disturb (Notification Policy)** — only when you activate Focus mode
  in Care;
- **Notifications** — reminders, timers and alarms;
- **Exact alarms, background work, start on boot, wake lock** — so a
  reminder fires at its hour instead of whenever the phone wakes up. The app
  does not request `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`, and OS cloud backup
  is disabled (`android:allowBackup="false"`);
- **Photos and files** — only the ones you picked and attached yourself via
  the system picker. The app does not scan your gallery.

## Children

The app is not directed at children under 13 and collects no data about
them — or about anyone else. An adult can optionally lock the internet switch,
messengers, remote control and tools behind a four-digit parent code (Settings
→ Privacy); with the internet off, picture search is off too. On top of that,
the app itself refuses to send out requests containing adult words, in all six
of its languages.

Ipi is a neural network. Like any neural network it **can be wrong and can
make things up**. Its replies should not be taken as medical, legal or
financial advice.

## How to delete everything

- one conversation — long-press it in the chat list;
- one report — on the "Reports about replies" screen;
- Ipi's memory and your profile — "Forget everything" in the "About you"
  card;
- **all of it at once** — uninstall the app. The conversations, the
  memory and the downloaded model file go with it. Nothing of yours is
  left with us, because nothing of yours ever reached us.

## Changes

If anything written here changes, this document and the date at the top of
it change with it. Earlier revisions are visible in the repository history.

When Ipi sends a document it made (PDF, Word, …) in a messenger private chat, a copy of that file is stored on the messenger’s servers under their rules. A local copy on your device is removed with the bot chat history.
