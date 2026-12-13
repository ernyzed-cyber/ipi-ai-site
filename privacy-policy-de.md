# Datenschutzerklärung — Ipi

**App:** Ipi (Ipi Ai), `ai.ipi.ipi_ai`
**Kontakt:** ipi.ai.companion@gmail.com
**Gültig ab:** 12. Dezember 2026

Dieser Text in anderen Sprachen: [Русский](privacy-policy.md) · [English](privacy-policy-en.md) · [Español](privacy-policy-es.md) · [Français](privacy-policy-fr.md) · [Português (Brasil)](privacy-policy-pt.md).
Eine Kurzfassung in der eigenen Sprache befindet sich außerdem direkt in der App: **Einstellungen → Datenschutz**. Sie lässt sich wie alles andere auch ohne Internetverbindung öffnen.

---

## Kurz gesagt

Ipi ist ein Begleiter, der auf deinem Gerät lebt. Das neuronale Netz, die Erinnerungen, die Gespräche, die Bücher und dein Profil bleiben auf dem Gerät. Wir betreiben keinen eigenen Server, legen kein Benutzerkonto für dich an, und deine Gespräche können nirgendwo an uns gesendet werden.

**Es gibt eine Ausnahme, die du selbst einschaltest.** In den Einstellungen kannst du wählen, wo Ipis Verstand arbeitet: auf dem Gerät (Standard) oder **„per Schlüssel“** — über eine fremde KI im Internet. Dieser zweite Weg verhält sich beim Datenschutz anders und wird unten in einem eigenen Abschnitt erklärt: [Der Verstand per Schlüssel](#der-verstand-per-schlüssel--ein-zweiter-weg-und-kein-privater). Solange der lokale Verstand auf dem Gerät gewählt ist, gilt alles hier Geschriebene ohne Einschränkung.

Wir sammeln, speichern und teilen **nicht**:

- deine Gespräche mit Ipi, Rollenspiel-Chats oder gemeinsames Lesen;
- was Ipi sich über dich merkt, sowie deine Karte „Über dich“;
- Sprachaufnahmen oder den von der Spracherkennung erzeugten Text;
- Fotos und Dateien, die du anhängst;
- deine Telefonnummer, E-Mail-Adresse, Kontakte oder Ipis Adressbuch;
- deinen **Standort** — die App fragt ihn überhaupt nicht ab.

---

## Was das Gerät verlässt und wann

Das Internet hat einen **eigenen Schalter** (Einstellungen → Internet), den Erwachsene optional mit einem **vierstelligen Elterncode** sperren können (Einstellungen → Datenschutz). Solange er aus ist, geht überhaupt nichts nach draußen.

Wenn er eingeschaltet ist, geht eine Anfrage **nur dann heraus, wenn du nach etwas fragst**, und enthält nur das, was für die Antwort nötig ist:

| Was du getan hast | Was hinausgeht | Wohin |
| --- | --- | --- |
| nach dem Wetter gefragt | der Name der Stadt; antwortet Open-Meteo nicht — die Koordinaten dieser Stadt (nicht deine) | Open-Meteo; falls stumm — MET Norway |
| eine Wissensfrage gestellt | der gefragte Begriff | Wikipedia, Wikidata |
| nach einem Wechselkurs gefragt | nichts außer der Kursanfrage selbst | Zentralbank Russlands (CBR), CoinGecko |
| nach Nachrichten gefragt | nichts außer dem Abruf des Feeds | die Feeds der jeweiligen Herausgeber |
| einen Link geschickt | genau dieser Link | die von dir genannte Website |
| nach einem Bild gefragt | der Suchbegriff | Wikimedia Commons |
| nach Wissenschaft gefragt | der Suchbegriff | Europe PMC |

Dein Name, Ipis Erinnerungen, dein Profil und umliegende Nachrichten sind **nicht** Teil dieser Anfragen. Wir fügen keinerlei Gerätekennung hinzu.

### Metadaten-Katalog und App-Hinweise (`remote-config.json`)

Bei eingeschaltetem Internet-Schalter führt die App höchstens einmal alle 12–24 Stunden (oder wenn du selbst auf „Nach Updates suchen“ tippst) eine anonyme reine Leseanfrage (GET) an ihre öffentliche statische JSON-Datei auf GitHub Pages aus (`ernyzed-cyber.github.io`, Spiegel `raw.githubusercontent.com`):

- Modelllisten von Cloud-KI-Anbietern, Links zu den Schlüssel-Seiten und regionale Hinweise;
- Links zu offiziellen Ipi-Ai-Communitys (Telegram, Discord; außerhalb von Google-Play-Builds auch VK);
- Hinweise auf neue App-Versionen und wichtige Ankündigungen von Ipi Ai.

Bei dieser Anfrage werden **keine Cookies, API-Schlüssel, Benutzernamen oder Gerätekennungen** übertragen, und API-Serveradressen (`baseUrl`) werden niemals aus der Ferne geändert. Ist der Internet-Schalter aus, läuft diese Anfrage überhaupt nicht. Community-Neuigkeiten und Hinweise lassen sich zusätzlich separat in den App-Einstellungen abschalten.

### Welten, Szenen, Karten und Dialog-Fragmente

Rollenspiel-**Welten**, **Szenen**, exportierte `.ipishare`-Dateien, PNG-Charakterkarten und **Dialog-Fragmente** werden **lokal auf deinem Gerät** erstellt und gespeichert. Die App lädt sie niemals automatisch hoch — sie verlassen dein Gerät erst, wenn du selbst auf „Teilen“ tippst und einen Messenger oder eine andere App wählst (danach gelten die Regeln des gewählten Dienstes).

## Wer diese Anfragen sehen kann

Ipi verbindet sich **direkt von deinem Gerät** mit diesen Quellen. Dazwischen steht kein Server von uns — es gibt also auch keine „Entwickler-Serverlogs“. Die jeweilige Quelle sieht wie jede Website die üblichen Netzwerkdaten: die IP-Adresse deiner Verbindung, den Zeitpunkt und den Anfragetext. Dort gelten ihre eigenen Regeln:

| Quelle | Wofür | Adressen |
| --- | --- | --- |
| Open-Meteo | Wetter und Ortssuche | `api.open-meteo.com`, `geocoding-api.open-meteo.com`, `open-meteo.com` |
| MET Norway (Norwegisches Meteorologisches Institut) | Reserve-Wettervorhersage — nur wenn Open-Meteo nicht antwortet | `api.met.no` |
| Wikimedia: Wikipedia, Wikidata | Nachschlageantworten und Bilder nach Stichwort (Commons) | `ru.wikipedia.org`, `en.wikipedia.org`, `de.wikipedia.org`, `fr.wikipedia.org`, `es.wikipedia.org`, `pt.wikipedia.org`, `api.wikimedia.org`, `query.wikidata.org`, `upload.wikimedia.org`, `commons.wikimedia.org` |
| Kurse der Zentralbank Russlands | Wechselkurse | `www.cbr.ru` |
| CoinGecko | Kryptowährungskurse | `api.coingecko.com`, `www.coingecko.com` |
| Europe PMC | Wissenschaftliche Artikel | `www.ebi.ac.uk` |
| Herausgeber-Feeds (RSS/Atom) | Nachrichten | die eigenen Adressen der Herausgeber für deine aktivierten Themen |
| Telegram: Bot-Schnittstelle | dein eigener Bot, optional | `api.telegram.org`, `t.me` |
| Discord: Bot-Schnittstelle | dein eigener Bot, optional; offizieller Community-Server (nur nach Antippen) | `discord.com`, `discord.gg`, `gateway.discord.gg`, `cdn.discordapp.com`, `media.discordapp.net` |
| VK: Community-Schnittstelle | dein eigener Community-Bot, optional (in Google-Play-Builds deaktiviert) | `api.vk.ru`, `vk.ru`, `vk.com`, `userapi.com`, `vkuserphoto.ru` |
| Ipis Gehirn: Gemma-Modelldatei | wird einmalig heruntergeladen | `huggingface.co`, `hf-mirror.com` |
| „Ipi kann“-Videos auf dem Pfad der Fähigkeiten | werden auf deinen Tipp „Video laden“ einmalig geladen (ca. 2 MB); nur der Dateiabruf erreicht den Server | `huggingface.co`, `hf-mirror.com` |
| Gehör: Vosk-Modelle | werden auf Wunsch heruntergeladen | `alphacephei.com` |
| Stimme: sherpa-onnx-Modelle | werden auf Wunsch heruntergeladen | `github.com` |
| Der Verstand per Schlüssel (falls gewählt und bestätigt) | Gespräch, Kontext, Anhänge und Erinnerungen (sowie deine Bildbeschreibung bei „Zeichnen“) | `api.anthropic.com`, `api.openai.com`, `generativelanguage.googleapis.com`, `api.x.ai`, `api.deepseek.com`, `api.mistral.ai`, `api.groq.com`, `api.z.ai`, `oai.endpoints.kepler.ai.cloud.ovh.net`, `opencode.ai`, `api.cerebras.ai`, `integrate.api.nvidia.com`, `openrouter.ai`; Seiten zum Erstellen der Schlüssel — `console.anthropic.com`, `platform.claude.com`, `platform.openai.com`, `aistudio.google.com`, `console.x.ai`, `platform.deepseek.com`, `console.mistral.ai`, `console.groq.com`, `z.ai`, `endpoints.ai.cloud.ovh.net`, `cloud.cerebras.ai`, `build.nvidia.com` |
| Ipi Metadaten- und Neuigkeiten-Katalog (nur Lesen) | aktualisiert öffentliche Schlüssel-Seiten, Modelllisten, offizielle Community-Links und Update-Hinweise höchstens einmal alle 12–24 Stunden bei eingeschaltetem Internet; keine persönlichen Daten, Schlüssel, Cookies oder Gerätekennungen | `raw.githubusercontent.com`, `ernyzed-cyber.github.io` |
| App-Stores (nur nach Tipp auf „Aktualisieren“) | öffnet die offizielle Ipi-Ai-Seite im Store deines Builds | `play.google.com` (Google Play), `rustore.ru` / `www.rustore.ru` (RuStore) |
| MCP-Werkzeuge (falls verbunden) | Daten des von dir erlaubten Aufrufs; bei Browser-Anmeldung die App-Registrierung und der Token-Austausch | Vorlagen — `mcp.context7.com`, `mcp.deepwiki.com`, `api.githubcopilot.com`, `mcp.notion.com`; alle weiteren — die von dir selbst eingetragenen |

Alle Bedingungen sind offen: Open-Meteo steht unter CC-BY 4.0, MET Norway unter CC-BY 4.0 und NLOD 2.0, Wikimedia unter CC-BY-SA und CC0 (jedes Bild auf Commons nennt Lizenz und Autor, und Ipi zeigt beides an), CBR und Europe PMC bieten offene Daten, und die Modelle für Gehirn, Gehör und Stimme stehen unter Apache 2.0. Feeds gelten nach den Regeln ihrer Herausgeber, Telegram nach seinen eigenen.

## Das neuronale Netz wird einmalig heruntergeladen

Damit Ipi sprechen kann, lädt die App einmalig eine Gemma-Modelldatei von Hugging Face herunter (ca. 2,6 GB oder 3,6 GB, je nach gewähltem Gehirn). Danach denkt Ipi **ohne Internet**. Deine Worte werden nicht zum Trainieren dieses Modells verwendet und verlassen das Gerät nicht: es läuft auf deinem Gerät wie ein Taschenrechner.

## Der Verstand per Schlüssel — ein zweiter Weg, und kein privater

Standardmäßig denkt Ipi mit einem neuronalen Netz direkt auf deinem Gerät, und nichts verlässt es. In den Einstellungen („Ipis Gehirn“ → „Wo der Verstand wohnt“) kannst du jedoch einen zweiten Weg wählen: **eine fremde KI antwortet über das Internet**, mit einem Schlüssel, den du selbst anlegst und bezahlst.

Diese Wahl triffst du selbst, und sie ist standardmäßig aus. Solange sie aus ist, kontaktiert die App diese Adressen nie.

**Wenn du sie einschaltest, gibt es auf diesem Weg keine Privatsphäre — das sagen wir offen.** Alles, was Ipi zum Antworten braucht, geht an den Server des gewählten Anbieters:

- deine Nachrichten und Ipis Antworten in diesem Gespräch;
- angehängte Fotos und Dateien;
- **Ipis Erinnerungen über dich** und deine Karte „Über dich“;
- Zusammenfassungen des Beginns langer Gespräche;
- deine Aufgaben und Erinnerungen, wenn Ipi dazu antwortet.

Wir sehen davon weiterhin nichts: kein Server von uns ist an diesem Weg beteiligt — dein Gerät verbindet sich direkt mit dem Anbieter. Der Anbieter sieht diese Daten jedoch, und was mit ihnen geschieht, bestimmen **seine** Regeln, nicht unsere. Lies sie vor dem Einschalten: Anthropic, OpenAI, Google, xAI (Grok), DeepSeek, Mistral, Groq, Z.ai, OVHcloud, OpenCode, Cerebras, NVIDIA NIM und OpenRouter haben jeweils eigene Bedingungen, die sich unabhängig von uns ändern. Wenn du eine **eigene Adresse** eingetragen hast, gelten die Regeln des Betreibers dieses Servers.

Zwei zusätzliche Hinweise für den **Mehr-Schlüssel-Pool** und **NVIDIA NIM Testschlüssel**:

- **Mehr-Schlüssel-Pool (Ausfallsicherheit und Wechsel):** Wenn du einen Pool aus mehreren Anbietern aktivierst, gehen deine Anfragen (samt Kontext, Anhängen und Erinnerungen) **nur an die von dir ausdrücklich im Pool aktivierten Anbieter** mit gespeicherten Schlüsseln (bei Limits, Fehlern oder im Wechselmodus kann ein Zug an einen anderen aktiven Anbieter deines Pools gehen). An Anbieter außerhalb deines Pools wird nichts gesendet, und jeder hinzugefügte Anbieter erfordert deine ausdrückliche Zustimmung;
- **Hinweis zur Protokollierung bei NVIDIA NIM (Testzugang):** Nach den kostenlosen Test-/Preview-Bedingungen von NVIDIA NIM (`build.nvidia.com`, `integrate.api.nvidia.com`) kann NVIDIA Eingaben und Ausgaben protokollieren und speichern (z. B. zur Sicherheitsprüfung und Bewertung). Sende keine sensiblen persönlichen Daten über einen kostenlosen NVIDIA-NIM-Testschlüssel.

Drei weitere wichtige Punkte:

- **der Verstand per Schlüssel erfordert deine ausdrückliche Bestätigung** vor der ersten Nutzung und steht hinter dem Internet-Schalter (optional mit vierstelligem Elterncode). Bei ausgeschaltetem Internet sagt Ipi das klar und geht nicht online;
- **grenzüberschreitende Datenübertragung:** Die Server des gewählten KI-Anbieters können außerhalb deines Landes stehen; durch das Verbinden deines eigenen API-Schlüssels akzeptierst du dessen Datenschutzrichtlinie, Bedingungen und Rechtsraum;
- **der Schlüssel liegt nur auf deinem Gerät**, in einer separaten Datei. Er landet nie in der Einstellungs-Exportdatei, in Antwort-Meldungen oder im Protokoll; auf dem Bildschirm erscheinen nur die letzten vier Zeichen;
- **du kannst jederzeit zurückwechseln**, mit einem einzigen Schalter. Das heruntergeladene lokale Gehirn, deine Gespräche und Erinnerungen bleiben erhalten.

## Werkzeuge (MCP) sind optional

Der Verstand per Schlüssel kann **Werkzeuge** nutzen — fremde Server, die du selbst verbindest („Ipis Gehirn“ → „Verstand per Schlüssel“ → „Werkzeug-Server“): Dokumentationssuche, GitHub und andere. Standardmäßig ist keiner verbunden, und bis du einen hinzufügst, ruft Ipi diese Adressen nie auf.

Wenn du einen Server verbunden hast:

- **vor jedem Aufruf zeigt Ipi eine Karte** — welcher Dienst, welches Werkzeug und welche Daten gesendet werden — und führt ihn erst aus, wenn du auf „Erlauben“ tippst oder diesem Werkzeug zuvor „Vertrauen“ erteilt hast. Sowohl das Hinzufügen eines Servers als auch „Vertrauen“ erfordern den vierstelligen Code;
- **der Werkzeug-Server erhält die Daten dieses Aufrufs** — genau das, was die Karte zeigt — sowie deinen Schlüssel für diesen Server, falls eingetragen. Was der Server damit tut, bestimmen **seine** Regeln;
- **die Antwort des Werkzeugs geht an den Anbieter des Verstands per Schlüssel**, zusammen mit dem übrigen Gespräch, damit Ipi daraus antworten kann;
- Werkzeuge funktionieren **nur bei eingeschaltetem Internet** und nur im normalen Chat: Rollenspiel-Chats, Bücher und Anrufe sehen sie nicht;
- **Serverschlüssel liegen nur auf deinem Gerät**, in einer separaten Datei: sie verlassen das Gerät nie per Einstellungs-Export und stehen nie im Protokoll.

Manche Dienste (z. B. Notion) nutzen statt eines Schlüssels eine **Browser-Anmeldung**. Ipi öffnet dann die Anmeldeseite des Dienstes in deinem Browser — Login und Passwort gibst du dort ein, Ipi sieht sie nie. Vor der ersten Anmeldung registriert sich Ipi beim Dienst als App „Ipi“. Nach dem Login stellt der Dienst ein Zugriffstoken aus; es liegt nur auf deinem Gerät neben den Serverschlüsseln und gelangt ebenso nie in Exporte oder das Protokoll. „Abmelden“ auf der Serverseite löscht es. Die Anmeldung erfordert den vierstelligen Code.

Die Vorlagen in den Einstellungen zeigen auf `mcp.context7.com` und `mcp.deepwiki.com` (Dokumentationssuche), `api.githubcopilot.com` (GitHub) und `mcp.notion.com` (Notion). Jede andere Adresse trägst du selbst ein — dann gelten die Regeln ihres Betreibers.

## Genauere Spracherkennung am Computer ist optional

Am Computer versteht Ipi Befehle mit seinem eigenen kleinen Modell direkt auf dem Gerät. „Genauere Spracherkennung“ hört eine bereits gesprochene Phrase noch einmal mit einem größeren Modell ab — auf einem von zwei Wegen nach deiner Wahl:

- **auf demselben Computer** — mit dem Programm whisper, das du selbst angibst. Ipi startet es ohne Fenster und beendet es zusammen mit sich selbst; die Aufnahme verlässt den Rechner nicht;
- **über das Internet, mit deinem eigenen Schlüssel** — bei OpenRouter, Groq, OpenAI oder einem Server, dessen Adresse du selbst eingetragen hast. Dann **geht die Aufnahme der zu Ipi gesprochenen Phrase an diesen Anbieter**, und was damit geschieht, bestimmen **seine** Regeln. Das funktioniert nur bei eingeschaltetem Internet; der Schlüssel liegt in einer separaten Datei auf dem Computer und wird nirgendwohin kopiert.

In Anrufen und Sprachnotizen wird nur die eigentliche Äußerung zur Erkennung gesendet — der Abschnitt, den das kleine Modell bereits als Sprache erkannt hat. Raumgeräusche dazwischen gehen nirgendwohin. Genauere Spracherkennung ist standardmäßig aus.

## Telegram, Discord und VK sind optional

Ipi kann in Telegram, Discord und VK über **deinen eigenen Bot** antworten (bei VK ist der Bot deine eigene Community): Token oder Schlüssel erstellst und trägst du selbst ein. Wenn du das einschaltest, laufen deine Nachrichten über diesen Messenger und es gelten **dessen** Regeln, nicht unsere. Schaltest du es nie ein, kontaktiert Ipi ihn überhaupt nicht.

Am Computer kannst du zusätzlich die **Fernsteuerung über Telegram, Discord oder VK** einschalten: Du schickst dem Bot deines Computers (bei VK deiner Community) einen Befehl, und Ipi führt ihn auf dem Computer aus; auch die Konsole Ipi Code arbeitet dort. Befehle, Antworten sowie angeforderte oder gesendete Screenshots und Dateien laufen über diesen Messenger in deinen Chat mit dem Bot. Eine Datei, die du in der Handy-Fernsteuerung mit „An Telegram senden“, „An Discord senden“ oder „An VK senden“ wählst, geht denselben Weg: der Computer sendet sie, das Handy bittet nur darum. Die Fernsteuerung ist standardmäßig aus, und jeder Messenger hat einen eigenen Schalter.

### Gäste und Gruppenchats

Der Besitzer des Bots entscheidet selbst, ob andere Personen (Gäste) oder Gruppenchats mit dem Bot sprechen dürfen. Standardmäßig werden Fremde ignoriert, und passives Mithören unadressierter Gruppennachrichten ist **standardmäßig aus** (nur aktiv, wenn der Besitzer es ausdrücklich einschaltet, und sammelt nie Nachrichten unbestätigter Nutzer).

Wenn der Besitzer den **Cloud-Verstand per Schlüssel** nutzt:

- **verpflichtende Zustimmung pro Gast:** Bevor die App eine Nachricht eines Gastes an eine Cloud-KI sendet (privat oder in einer Gruppe), zeigt der Bot dem Gast genau an, welche Daten mit jeder Anfrage übertragen werden (Nachrichtentext, jüngster Chatkontext, Name/Benutzername, gespeicherte Gastnotizen/-karten sowie angehängte Fotos/Dateien), nennt Anbieter und Modell und verlinkt diese Richtlinie. Bis der Gast bestätigt (oder `/agree` sendet), verweigert der Code jede Übertragung an die Cloud-KI; ein Anbieterwechsel erfordert erneute Zustimmung;
- **Erstkontakt-Hinweis in Gruppen:** Beim ersten Antworten mit einer Cloud-KI in einer Gruppe veröffentlicht der Bot einen klaren Hinweis mit Anbietername, Link zu dieser Richtlinie und den folgenden Befehlen;
- **Befehle für alle Teilnehmenden** in Telegram, Discord und VK:
  - `/privacy` — zeigt das aktive Gehirn (lokal oder Cloud-Anbieter und Modell), welche Daten gespeichert oder übertragen werden, und den Link zu dieser Richtlinie;
  - `/forget` — löscht Chatverlauf, Gastnotizen/-karten, Rollenfakten und Cloud-Zustimmung dieser Person vom Gerät des Besitzers;
  - `/report [Grund]` (als Antwort auf eine Bot-Nachricht) — speichert eine Meldung für den Besitzer (mit Anbieter/Modell) und versucht, die gemeldete Bot-Nachricht zu löschen.

## Eine Antwort melden

Unter jeder Antwort von Ipi gibt es eine „Melden“-Schaltfläche — sowohl für Modellfehler als auch für KI-Sicherheitskategorien (schädliche oder gefährliche Ratschläge, Hassrede, sexuelle/18+-Inhalte, Belästigung oder Drohungen). Eine Meldung **blendet die markierte Antwort sofort im Chat aus** (mit Option zum lokalen Aufklappen); die Meldung bleibt **auf deinem Gerät** und wird nicht automatisch versendet.

Du kannst sie per E-Mail an ipi.ai.companion@gmail.com senden: Die App zeigt dir die fertige E-Mail vollständig — Wort für Wort — und öffnet dein E-Mail-Programm. Ob du auf „Senden“ drückst, entscheidest du. Die E-Mail enthält nur deine Frage, Ipis Antwort, den gewählten Grund, deinen eigenen Zusatz, die Uhrzeit, die Sprache, die Gehirngröße, den Vermerk, ob Code oder Modell geantwortet hat, sowie (bei Cloud-Antworten) Anbieter und Modellname. Ipis Erinnerungen, dein Profil und umliegende Nachrichten sind nicht enthalten.

Wir lesen diese E-Mails, um Ipis Fehler zu beheben. Eine eventuelle Antwort geht an deine Absenderadresse zurück.

## Diagnoseprotokoll

Das Schreiben von Diagnoseprotokollen auf den Speicher ist **standardmäßig aus** (Einstellungen → Datenschutz → „Diagnoseprotokoll“). Selbst im eingeschalteten Zustand werden persönliche Erinnerungen, rohe Suchanfragen, Bild-Prompts und Sprachtranskripte niemals protokolliert — nur technische Ereignisse und Zähler. „Alles vergessen“ oder das Abschalten des Schalters löscht die Protokolldateien.

## Android-Berechtigungen und wofür sie da sind

- **Internet** — alles aus der Tabelle oben, und nur bei eingeschaltetem Schalter;
- **Mikrofon** — Sprachnachrichten und Sprachanrufe. Audio wird **auf dem Gerät** erkannt und nirgendwohin gesendet;
- **Kamera** — ein Foto direkt für den Chat aufnehmen, nur wenn du selbst die Kamerataste drückst;
- **Kalender (Lesen und Schreiben)** — nur wenn du Ipi selbst bittest, deinen Terminplan zu prüfen oder einen Termin in deinen Gerätekalender einzutragen;
- **Nicht stören (Benachrichtigungsrichtlinie)** — nur wenn du selbst den Fokusmodus in „Fürsorge“ einschaltest;
- **Benachrichtigungen** — Erinnerungen, Timer und Wecker;
- **Exakte Alarme, Hintergrundarbeit, Autostart, Wake Lock** — damit eine Erinnerung pünktlich auslöst statt erst beim Aufwachen des Geräts. Die App fordert keine `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`-Ausnahme an, und die Cloud-Sicherung von Android ist deaktiviert (`android:allowBackup="false"`);
- **Fotos und Dateien** — nur die, die du selbst über die Systemauswahl auswählst und anhängst. Die App durchsucht deine Galerie nicht.

## Kinder

Die App richtet sich nicht an Kinder unter 13 Jahren und sammelt keine Daten über sie — wie auch über niemand anderen. Erwachsene können den Internet-Schalter, Messenger, Fernsteuerung und Werkzeuge optional mit einem vierstelligen Elterncode sperren (Einstellungen → Datenschutz); bei ausgeschaltetem Internet ist auch die Bildsuche aus. Darüber hinaus blockiert die App selbst Anfragen mit nicht jugendfreien Begriffen in allen sechs Sprachen.

Ipi ist ein neuronales Netz. Wie jedes neuronale Netz **kann es Fehler machen und Dinge erfinden**. Seine Antworten ersetzen keine medizinische, rechtliche oder finanzielle Beratung.

## Alles löschen

- ein einzelnes Gespräch — lange darauf tippen in der Chatliste;
- eine einzelne Meldung — auf dem Bildschirm „Meldungen zu Antworten“;
- Ipis Erinnerungen und dein Profil — „Alles vergessen“ in der Karte „Über dich“;
- **alles auf einmal** — die App deinstallieren. Gespräche, Erinnerungen und die heruntergeladene Modelldatei verschwinden mit ihr. Bei uns bleibt nichts von dir zurück, weil nie etwas von dir bei uns angekommen ist.

## Änderungen

Wenn sich etwas an dem hier Beschriebenen ändert, ändern sich dieses Dokument und das Datum oben. Frühere Fassungen sind in der Repository-Historie sichtbar.

Wenn Ipi ein selbst erstelltes Dokument (PDF, Word, …) in deinen privaten Messenger-Chat sendet, wird eine Kopie dieser Datei nach den Regeln des Messengers auf dessen Servern gespeichert. Die lokale Kopie auf deinem Gerät wird zusammen mit dem Bot-Chatverlauf entfernt.
