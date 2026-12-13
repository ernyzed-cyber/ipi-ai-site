# Politique de confidentialité — Ipi

**Application :** Ipi (Ipi Ai), `ai.ipi.ipi_ai`
**Contact :** ipi.ai.companion@gmail.com
**En vigueur depuis le :** 12 décembre 2026

Ce même texte dans d’autres langues : [Русский](privacy-policy.md) · [English](privacy-policy-en.md) · [Deutsch](privacy-policy-de.md) · [Español](privacy-policy-es.md) · [Português (Brasil)](privacy-policy-pt.md).
Une version courte dans votre langue se trouve aussi directement dans l’application : **Paramètres → Confidentialité**. Elle s’ouvre sans connexion Internet, comme tout le reste.

---

## En bref

Ipi est un compagnon qui vit sur votre téléphone. Le réseau neuronal, la mémoire, les conversations, les livres et votre profil restent sur l’appareil. Nous n’exploitons aucun serveur propre, nous ne créons aucun compte pour vous et il n’existe aucun endroit où envoyer vos conversations.

**Il existe une seule exception, et c’est vous qui l’activez.** Dans les paramètres, vous pouvez choisir où vit l’esprit d’Ipi : sur le téléphone (par défaut) ou **« par clé »** — un réseau neuronal tiers via Internet. Cette seconde voie se comporte différemment sur le plan de la confidentialité et dispose de sa propre section ci-dessous : [L’esprit par clé](#lesprit-par-clé--une-seconde-voie-non-privée). Tant que l’esprit local sur le téléphone est choisi, tout ce qui est écrit ici vaut sans réserve.

Nous ne collectons, ne stockons ni ne partageons **jamais** :

- vos conversations avec Ipi, vos discussions de jeu de rôle ou vos lectures partagées ;
- ce qu’Ipi retient sur vous, ni votre fiche « À propos de vous » ;
- vos enregistrements vocaux ni le texte produit par la reconnaissance vocale ;
- les photos et fichiers que vous joignez ;
- votre numéro de téléphone, adresse e-mail, contacts ou le carnet d’adresses d’Ipi ;
- votre **localisation** — l’application ne la demande jamais.

---

## Ce qui quitte l’appareil, et quand

Internet dispose d’un **interrupteur dédié** (Paramètres → Internet) qu’un adulte peut verrouiller en option par un **code parental à quatre chiffres** (Paramètres → Confidentialité). Tant qu’il est coupé, rien ne sort de l’appareil.

Lorsqu’il est activé, une requête ne part **que lorsque vous demandez quelque chose**, et ne contient que le strict nécessaire pour répondre :

| Ce que vous avez fait | Ce qui part | Vers où |
| --- | --- | --- |
| demandé la météo | le nom de la ville ; si Open-Meteo ne répond pas — les coordonnées de cette ville (pas les vôtres) | Open-Meteo ; en secours — MET Norway |
| posé une question factuelle | le terme demandé | Wikipédia, Wikidata |
| demandé un taux de change | rien d’autre que la requête du taux | CBR (Banque centrale de Russie), CoinGecko |
| demandé les actualités | rien d’autre que la lecture du flux | les flux des éditeurs eux-mêmes |
| donné un lien | ce lien | le site que vous avez indiqué |
| demandé une image | le mot recherché | Wikimedia Commons |
| posé une question scientifique | le mot recherché | Europe PMC |

Votre nom, la mémoire d’Ipi, votre profil et les messages voisins ne font **pas** partie de ces requêtes. Nous n’ajoutons aucun identifiant d’appareil.

### Catalogue de métadonnées et actualités de l’application (`remote-config.json`)

Lorsque l’interrupteur Internet est activé, l’application effectue une simple requête GET anonyme en lecture seule au plus une fois toutes les 12 à 24 heures (ou lorsque vous appuyez volontairement sur « Vérifier les mises à jour ») vers son fichier JSON statique public sur GitHub Pages (`ernyzed-cyber.github.io`, miroir `raw.githubusercontent.com`) :

- listes de modèles des fournisseurs d’IA cloud, liens des pages de clés et indications régionales ;
- liens vers les espaces officiels de la communauté Ipi Ai (Telegram, Discord ; et VK hors versions Google Play) ;
- avis de mise à jour de l’application et annonces importantes d’Ipi Ai.

Aucun cookie, aucune clé API, aucun nom d’utilisateur ni aucun identifiant d’appareil n’est transmis dans cette requête, et les adresses de serveurs API (`baseUrl`) ne sont jamais modifiées à distance. Lorsque l’interrupteur Internet est coupé, cette requête n’est pas exécutée du tout. Les actualités et suggestions de la communauté peuvent aussi être désactivées séparément dans les paramètres.

### Mondes, scènes, fiches et fragments de dialogue

Les **Mondes** de jeu de rôle, les **Scènes**, les fichiers `.ipishare` exportés, les fiches personnages PNG et les **Fragments de dialogue** sont créés et stockés **localement sur votre appareil**. L’application ne les téléverse jamais automatiquement : ils ne quittent votre appareil que lorsque vous appuyez explicitement sur « Partager » et choisissez une messagerie ou une autre application (les règles de ce service s’appliquent alors).

## Qui peut voir ces requêtes

Ipi contacte ces sources **directement depuis votre téléphone**. Il n’y a aucun serveur intermédiaire de notre part — donc aucun « journal serveur du développeur ». La source elle-même, comme tout site web, voit les éléments réseau ordinaires : l’adresse IP de votre connexion, l’heure et le texte de la requête. Ses propres règles s’appliquent :

| Source | Pour quoi | Adresses |
| --- | --- | --- |
| Open-Meteo | météo et recherche de villes | `api.open-meteo.com`, `geocoding-api.open-meteo.com`, `open-meteo.com` |
| MET Norway (Institut météorologique norvégien) | prévision météo de secours — uniquement si Open-Meteo ne répond pas | `api.met.no` |
| Wikimedia : Wikipédia, Wikidata | réponses encyclopédiques et images par mot-clé (Commons) | `ru.wikipedia.org`, `en.wikipedia.org`, `de.wikipedia.org`, `fr.wikipedia.org`, `es.wikipedia.org`, `pt.wikipedia.org`, `api.wikimedia.org`, `query.wikidata.org`, `upload.wikimedia.org`, `commons.wikimedia.org` |
| Taux de la Banque centrale de Russie | taux de change | `www.cbr.ru` |
| CoinGecko | cours des cryptomonnaies | `api.coingecko.com`, `www.coingecko.com` |
| Europe PMC | articles scientifiques | `www.ebi.ac.uk` |
| Flux d’éditeurs (RSS/Atom) | actualités | les adresses des éditeurs eux-mêmes, pour les thèmes que vous avez activés |
| Telegram : interface de bots | votre propre bot, en option | `api.telegram.org`, `t.me` |
| Discord : interface de bots | votre propre bot, en option ; serveur officiel de la communauté (uniquement sur votre clic) | `discord.com`, `discord.gg`, `gateway.discord.gg`, `cdn.discordapp.com`, `media.discordapp.net` |
| VK : interface de communauté | votre propre bot de communauté, en option (désactivé dans les versions Google Play) | `api.vk.ru`, `vk.ru`, `vk.com`, `userapi.com`, `vkuserphoto.ru` |
| Cerveau d’Ipi : fichier du modèle Gemma | téléchargé une seule fois | `huggingface.co`, `hf-mirror.com` |
| Vidéos « Ipi sait faire » du parcours de découverte | téléchargées quand vous appuyez sur « Télécharger la vidéo », une fois chacune (environ 2 Mo) ; seule la requête du fichier atteint le serveur | `huggingface.co`, `hf-mirror.com` |
| Ouïe : modèles Vosk | téléchargés à la demande | `alphacephei.com` |
| Voix : modèles sherpa-onnx | téléchargés à la demande | `github.com` |
| L’esprit par clé (si vous l’avez choisi et accepté) | la conversation, le contexte, les pièces jointes et la mémoire (plus votre description d’image lors de « Dessiner ») | `api.anthropic.com`, `api.openai.com`, `generativelanguage.googleapis.com`, `api.x.ai`, `api.deepseek.com`, `api.mistral.ai`, `api.groq.com`, `api.z.ai`, `oai.endpoints.kepler.ai.cloud.ovh.net`, `opencode.ai`, `api.cerebras.ai`, `integrate.api.nvidia.com`, `openrouter.ai` ; pages d’obtention des clés — `console.anthropic.com`, `platform.claude.com`, `platform.openai.com`, `aistudio.google.com`, `console.x.ai`, `platform.deepseek.com`, `console.mistral.ai`, `console.groq.com`, `z.ai`, `endpoints.ai.cloud.ovh.net`, `cloud.cerebras.ai`, `build.nvidia.com` |
| Catalogue de métadonnées et actualités Ipi (lecture seule) | met à jour les pages publiques de clés, listes de modèles, liens officiels de communauté et avis de mise à jour au plus toutes les 12–24 h, uniquement avec Internet activé ; aucune donnée personnelle, clé, cookie ni identifiant transmis | `raw.githubusercontent.com`, `ernyzed-cyber.github.io` |
| Boutiques d’applications (uniquement si vous appuyez sur « Mettre à jour ») | ouvre la page officielle d’Ipi Ai dans la boutique de votre version | `play.google.com` (Google Play), `rustore.ru` / `www.rustore.ru` (RuStore) |
| Outils MCP (si vous en avez connecté) | les données de l’appel autorisé ; avec connexion navigateur, l’enregistrement de l’app et l’échange du jeton d’accès | préréglages — `mcp.context7.com`, `mcp.deepwiki.com`, `api.githubcopilot.com`, `mcp.notion.com` ; tout autre — ceux que vous avez saisis vous-même |

Leurs licences diffèrent et sont toutes ouvertes : Open-Meteo est sous CC-BY 4.0, MET Norway sous CC-BY 4.0 et NLOD 2.0, Wikimedia sous CC-BY-SA et CC0 (chaque image sur Commons porte sa propre licence et son auteur, qu’Ipi affiche), la CBR et Europe PMC publient des données ouvertes, et les modèles de cerveau, d’ouïe et de voix sont sous licence Apache 2.0. Les flux suivent les règles de leurs éditeurs, et Telegram les siennes.

## Le réseau neuronal est téléchargé une seule fois

Pour qu’Ipi puisse parler, l’application télécharge une seule fois un fichier de modèle Gemma depuis Hugging Face (environ 2,6 Go ou 3,6 Go selon le cerveau choisi). Ensuite, il réfléchit **sans Internet**. Vos mots ne servent pas à entraîner ce modèle et ne quittent jamais l’appareil : il tourne sur votre téléphone comme une calculatrice.

## L’esprit par clé — une seconde voie, non privée

Par défaut, Ipi réfléchit avec un réseau neuronal stocké sur votre téléphone et rien ne quitte l’appareil. Dans les paramètres (« Cerveau d’Ipi » → « Où vit l’esprit »), vous pouvez toutefois choisir une seconde voie : **un réseau neuronal tiers répond via Internet**, avec une clé que vous obtenez et payez vous-même.

Ce choix vous appartient et il est désactivé par défaut. Tant qu’il reste désactivé, l’application ne contacte jamais ces adresses.

**Si vous l’activez, il n’y a pas de confidentialité sur cette voie, et nous le disons clairement.** Tout ce dont Ipi a besoin pour répondre part vers le serveur du fournisseur choisi :

- vos messages et les réponses d’Ipi dans cette conversation ;
- les photos et fichiers que vous avez joints ;
- **la mémoire d’Ipi sur vous** et votre fiche « À propos de vous » ;
- les résumés du début des longues conversations ;
- vos tâches et rappels lorsqu’Ipi répond à leur sujet.

Nous ne voyons toujours rien de cela : aucun serveur à nous ne participe au trajet — le téléphone se connecte directement au fournisseur. Mais le fournisseur le voit, et ce qu’il en fait dépend de **ses** règles, pas des nôtres. Lisez-les avant d’activer : Anthropic, OpenAI, Google, xAI (Grok), DeepSeek, Mistral, Groq, Z.ai, OVHcloud, OpenCode, Cerebras, NVIDIA NIM et OpenRouter ont chacun leurs propres règles, qui évoluent indépendamment de nous. Si vous avez saisi **votre propre adresse**, les règles sont celles de l’opérateur de ce serveur.

Deux remarques supplémentaires pour le **pool multi-clés** et les **clés d’essai NVIDIA NIM** :

- **Pool multi-clés (secours et rotation) :** si vous activez un pool de plusieurs fournisseurs, vos requêtes (contexte, pièces jointes et mémoire d’Ipi inclus) sont envoyées **uniquement aux fournisseurs que vous avez explicitement activés dans votre pool** avec une clé enregistrée (en cas de quota, d’erreur ou en mode rotation, un tour peut passer vers un autre fournisseur activé de votre pool). Rien n’est envoyé aux fournisseurs hors de votre pool, et chaque fournisseur ajouté demande votre confirmation explicite ;
- **Avis de journalisation d’essai NVIDIA NIM :** selon les conditions d’essai gratuit / preview de NVIDIA NIM (`build.nvidia.com`, `integrate.api.nvidia.com`), NVIDIA peut journaliser et conserver les requêtes et réponses (par exemple pour la sécurité et l’évaluation du service). N’envoyez pas de données personnelles sensibles via une clé gratuite d’essai NVIDIA NIM.

Trois autres points importants :

- **l’esprit par clé requiert votre confirmation explicite** avant sa première utilisation et reste derrière l’interrupteur Internet (verrouillable en option par le code parental à quatre chiffres). Sans Internet, Ipi vous le dit clairement et n’envoie rien ;
- **transfert transfrontalier de données :** les serveurs du fournisseur d’IA choisi peuvent se situer hors de votre pays ; en connectant votre propre clé API, vous acceptez sa politique de confidentialité, ses conditions et sa juridiction ;
- **la clé est stockée uniquement sur votre téléphone**, dans un fichier distinct. Elle n’apparaît jamais dans le fichier d’export des paramètres, dans un signalement ni dans le journal ; seuls ses quatre derniers caractères sont affichés à l’écran ;
- **vous pouvez revenir en arrière à tout moment**, d’un simple interrupteur. Le cerveau local téléchargé reste en place, tout comme vos conversations et votre mémoire.

## Les outils (MCP) sont facultatifs

L’esprit par clé peut utiliser des **outils** — des serveurs tiers que vous connectez vous-même (« Cerveau d’Ipi » → « Esprit par clé » → « Serveurs d’outils ») : recherche de documentation, GitHub et autres. Aucun n’est connecté par défaut, et tant que vous n’en ajoutez pas, Ipi ne contacte jamais ces adresses.

Si vous avez connecté un serveur :

- **avant chaque appel, Ipi affiche une carte** — quel service, quel outil et quelles données seront envoyées — et n’effectue l’appel que si vous appuyez sur « Autoriser » ou si vous avez marqué cet outil « Faire confiance » à l’avance. Ajouter un serveur et activer « Faire confiance » exigent tous deux le code à quatre chiffres ;
- **le serveur de l’outil reçoit les données de cet appel** — exactement ce qu’affiche la carte — ainsi que votre clé pour ce serveur, si vous en avez saisi une. Ce que le serveur en fait dépend de **ses** règles ;
- **la réponse de l’outil est transmise au fournisseur de l’esprit par clé**, avec le reste de la conversation, afin qu’Ipi puisse y répondre ;
- les outils ne fonctionnent **qu’avec Internet activé** et uniquement dans le chat ordinaire : les discussions de jeu de rôle, le livre et les appels ne les voient pas ;
- **les clés des serveurs sont stockées uniquement sur votre appareil**, dans un fichier séparé : elles ne partent jamais dans l’export des paramètres et ne sont jamais écrites dans le journal.

Certains services (comme Notion) utilisent non pas une clé mais une **connexion via navigateur**. Ipi ouvre alors la page de connexion du service dans votre navigateur — vous y saisissez votre identifiant et votre mot de passe, qu’Ipi ne voit jamais. Avant la première connexion, Ipi s’enregistre auprès du service sous le nom d’application « Ipi ». Après connexion, le service délivre un jeton d’accès ; il est stocké uniquement sur votre appareil à côté des clés de serveurs et n’est jamais inclus dans les exports ni dans le journal. « Se déconnecter » sur la page du serveur l’efface. La connexion nécessite le code à quatre chiffres.

Les préréglages pointent vers `mcp.context7.com` et `mcp.deepwiki.com` (recherche de documentation), `api.githubcopilot.com` (GitHub) et `mcp.notion.com` (Notion). Toute autre adresse est saisie par vous — et relève alors des règles de son opérateur.

## La reconnaissance vocale précise sur ordinateur est facultative

Sur ordinateur, Ipi écoute les commandes grâce à son propre petit modèle local. La « reconnaissance vocale précise » réécoute une phrase déjà prononcée avec un modèle plus grand, de deux façons au choix :

- **sur ce même ordinateur** — avec le programme whisper que vous désignez vous-même. Ipi le lance sans fenêtre et le ferme en même temps que lui ; l’enregistrement ne quitte pas la machine ;
- **par Internet, avec votre propre clé** — chez OpenRouter, Groq, OpenAI ou sur un serveur dont vous avez saisi l’adresse. Alors **l’enregistrement de la phrase dite à Ipi est envoyé à ce fournisseur**, et son traitement dépend de **ses** règles. Cela ne fonctionne qu’avec Internet activé ; la clé est stockée dans un fichier séparé sur l’ordinateur et ne circule nulle part ailleurs.

Lors d’un appel ou d’une note vocale, seule la réplique elle-même est envoyée pour transcription — le segment que le petit modèle a déjà identifié comme de la parole. Le bruit ambiant entre les répliques ne part nulle part. La reconnaissance vocale précise est désactivée par défaut.

## Telegram, Discord et VK sont facultatifs

Ipi peut répondre sur Telegram, Discord et VK via **votre propre bot** (sur VK, le bot est votre propre communauté) : vous créez le jeton ou la clé et le saisissez vous-même. Si vous l’activez, vos messages transitent par cette messagerie et **ses** règles s’appliquent, pas les nôtres. Si vous ne l’activez jamais, Ipi ne la contacte pas du tout.

Sur ordinateur, vous pouvez activer séparément la **télécommande via Telegram, Discord ou VK** : vous envoyez une commande au bot de votre ordinateur (sur VK, à la communauté de votre ordinateur) et Ipi l’exécute sur l’ordinateur ; la console Ipi Code y fonctionne aussi. Les commandes, réponses ainsi que les captures d’écran ou fichiers demandés ou envoyés transitent par cette messagerie vers votre discussion avec le bot. Un fichier choisi dans la télécommande du téléphone avec « Envoyer sur Telegram », « Envoyer sur Discord » ou « Envoyer sur VK » suit exactement le même trajet : l’ordinateur l’envoie, le téléphone ne fait que le demander. La télécommande est désactivée par défaut et chaque messagerie a son propre interrupteur.

### Invités et discussions de groupe

Le propriétaire du bot décide s’il autorise d’autres personnes (invités) ou des discussions de groupe à parler à son bot. Par défaut les inconnus sont ignorés, et l’écoute passive des échanges de groupe non adressés au bot est **désactivée par défaut** (activée uniquement par choix explicite du propriétaire, et ne collecte jamais les messages d’utilisateurs non approuvés).

Lorsque le propriétaire utilise un **esprit cloud par clé** :

- **consentement obligatoire par invité :** avant d’envoyer tout message d’un invité vers l’IA cloud (en privé ou en groupe), le bot affiche exactement les données transmises à chaque requête (texte du message, contexte récent, nom/identifiant, notes ou fiches invité enregistrées et photos/fichiers joints), le fournisseur et le nom du modèle, ainsi qu’un lien vers cette politique. Tant que l’invité n’appuie pas sur le bouton de confirmation (ou n’envoie pas `/agree`), le code refuse d’envoyer ses messages à l’IA cloud ; un changement de fournisseur exige un nouveau consentement ;
- **avis de premier contact en groupe :** la première fois que le bot répond dans un groupe avec une IA cloud, il publie un avis clair mentionnant le fournisseur, le lien vers cette politique et les commandes ci-dessous ;
- **commandes accessibles à tout participant** sur Telegram, Discord et VK :
  - `/privacy` — indique quel cerveau est actif (local ou fournisseur et modèle cloud), quelles données sont stockées ou transmises et donne le lien vers cette politique ;
  - `/forget` — supprime de l’appareil du propriétaire l’historique de chat, les notes/fiches invité, les faits de rôle et le consentement cloud de ce participant ;
  - `/report [motif]` (en réponse à un message du bot) — enregistre un signalement pour le propriétaire (avec fournisseur/modèle) et tente de supprimer le message signalé du bot.

## Signaler une réponse

Sous chaque réponse d’Ipi se trouve un bouton « signaler » — couvrant à la fois les erreurs du modèle et les catégories de sécurité IA (conseils dangereux ou nuisibles, discours de haine, contenu sexuel/18+, harcèlement ou menaces). L’envoi d’un signalement **masque immédiatement la réponse signalée** dans le chat (avec possibilité de l’afficher localement) ; le signalement est enregistré **sur votre téléphone** et ne part nulle part de lui-même.

Vous pouvez l’envoyer par e-mail à ipi.ai.companion@gmail.com : l’application vous montre l’e-mail complet mot pour mot et ouvre votre messagerie avec ce texte. Appuyer sur « envoyer » dépend de vous. L’e-mail contient uniquement votre question, la réponse d’Ipi, le motif choisi, ce que vous avez ajouté vous-même, l’heure, la langue, la taille du cerveau, une mention indiquant si la réponse a été produite par du code ou par le modèle et (pour les réponses cloud) le fournisseur et le nom du modèle. La mémoire d’Ipi, votre profil et les messages voisins n’y figurent pas.

Nous lisons ces e-mails pour corriger les erreurs d’Ipi. Toute réponse revient à l’adresse depuis laquelle vous avez écrit.

## Journal de diagnostic

L’écriture de journaux de diagnostic sur le disque est **désactivée par défaut** (Paramètres → Confidentialité → « Journal de diagnostic »). Même lorsqu’il est activé, les faits de mémoire personnelle, requêtes de recherche brutes, prompts d’images et transcriptions vocales ne sont jamais écrits — uniquement des événements techniques et des compteurs. Utiliser « Tout oublier » ou couper l’interrupteur supprime les fichiers de diagnostic.

## Autorisations Android et leur rôle

- **Internet** — tout ce qui figure dans le tableau ci-dessus, uniquement lorsque l’interrupteur est activé ;
- **Microphone** — messages vocaux et appels vocaux. L’audio est reconnu **sur l’appareil** et n’est envoyé nulle part ;
- **Caméra** — prendre une photo pour la joindre au chat, uniquement lorsque vous appuyez vous-même sur le bouton caméra ;
- **Calendrier (lecture et écriture)** — uniquement lorsque vous demandez à Ipi de consulter votre agenda ou d’ajouter un événement au calendrier de l’appareil ;
- **Ne pas déranger (Politique de notifications)** — uniquement lorsque vous activez le mode Concentration dans Soin ;
- **Notifications** — rappels, minuteurs et alarmes ;
- **Alarmes exactes, travail en arrière-plan, démarrage au boot, verrouillage d’éveil** — pour qu’un rappel se déclenche à l’heure prévue plutôt qu’au réveil du téléphone. L’application ne demande pas `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` et la sauvegarde cloud Android est désactivée (`android:allowBackup="false"`) ;
- **Photos et fichiers** — uniquement ceux que vous choisissez et joignez vous-même via le sélecteur du système. L’application ne parcourt pas votre galerie.

## Enfants

L’application ne s’adresse pas aux enfants de moins de 13 ans et ne collecte aucune donnée sur eux — ni sur personne d’autre. Un adulte peut verrouiller en option l’interrupteur Internet, les messageries, la télécommande et les outils par un code parental à quatre chiffres (Paramètres → Confidentialité) ; sans Internet, la recherche d’images est également coupée. De plus, l’application bloque d’elle-même les requêtes contenant des termes pour adultes dans ses six langues.

Ipi est un réseau neuronal. Comme tout réseau neuronal, il **peut se tromper et inventer**. Ses réponses ne doivent pas être prises pour un avis médical, juridique ou financier.

## Comment tout supprimer

- une conversation — appui long dans la liste des chats ;
- un signalement — sur l’écran « Signalements de réponses » ;
- la mémoire d’Ipi et votre profil — « Tout oublier » dans la fiche « À propos de vous » ;
- **tout d’un coup** — désinstaller l’application. Les conversations, la mémoire et le fichier du modèle téléchargé disparaissent avec elle. Il ne nous reste rien de vous, car rien de vous ne nous a jamais été envoyé.

## Modifications

Si l’un des points écrits ici change, ce document et la date en tête changent avec lui. Les versions précédentes restent visibles dans l’historique du dépôt.

Lorsqu’Ipi envoie un document qu’il a créé (PDF, Word, …) dans une discussion privée d’une messagerie, une copie de ce fichier est conservée sur les serveurs de la messagerie selon ses propres règles. La copie locale sur votre appareil est supprimée avec l’historique du bot.
