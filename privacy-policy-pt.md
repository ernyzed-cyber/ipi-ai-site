# Política de Privacidade — Ipi

**Aplicativo:** Ipi (Ipi Ai), `ai.ipi.ipi_ai`
**Contato:** ipi.ai.companion@gmail.com
**Em vigor desde:** 12 de dezembro de 2026

Este mesmo texto em outros idiomas: [Русский](privacy-policy.md) · [English](privacy-policy-en.md) · [Deutsch](privacy-policy-de.md) · [Español](privacy-policy-es.md) · [Français](privacy-policy-fr.md).
Uma versão resumida no seu idioma também vive dentro do aplicativo: **Configurações → Privacidade**. Ela abre sem internet, como todo o resto.

---

## Em resumo

O Ipi é um companheiro que vive no seu celular. A rede neural, a memória, as conversas, os livros e o seu perfil ficam no aparelho. Não mantemos servidor próprio, não criamos conta para você e não existe lugar algum para onde suas conversas sejam enviadas.

**Há uma única exceção, e é você quem liga.** Nas configurações você pode escolher onde vive a mente do Ipi: no celular (o padrão) ou **«por chave»** — uma rede neural de terceiros pela internet. Esse segundo caminho funciona de outro jeito em tudo o que diz respeito à privacidade e tem sua própria seção abaixo: [A mente por chave](#a-mente-por-chave--um-segundo-caminho-e-não-é-privado). Enquanto a mente no celular estiver escolhida, tudo o que está escrito aqui vale sem ressalvas.

Nós **não** coletamos, armazenamos nem compartilhamos:

- suas conversas com o Ipi, chats de interpretação de papéis ou leitura compartilhada;
- o que o Ipi lembra sobre você nem o seu cartão «Sobre você»;
- gravações de voz nem o texto gerado pelo reconhecimento de fala;
- fotos e arquivos que você anexar;
- seu número de telefone, e-mail, contatos nem a agenda do Ipi;
- sua **localização** — o aplicativo nunca pede acesso a ela.

---

## O que sai do aparelho e quando

A internet tem um **interruptor próprio** (Configurações → Internet) que um adulto pode opcionalmente trancar com um **código parental de quatro dígitos** (Configurações → Privacidade). Enquanto estiver desligado, nada sai do aparelho.

Quando está ligado, uma solicitação só sai **quando você pede algo**, e leva apenas o necessário para responder:

| O que você fez | O que sai | Para onde |
| --- | --- | --- |
| perguntou a previsão do tempo | o nome da cidade; se o Open-Meteo não responder — as coordenadas dessa cidade (não as suas) | Open-Meteo; se ficar em silêncio — MET Norway |
| fez uma pergunta factual | o termo consultado | Wikipédia, Wikidata |
| pediu uma cotação | nada além da própria consulta de câmbio | CBR (Banco Central da Rússia), CoinGecko |
| pediu notícias | nada além da leitura do feed | os feeds dos próprios veículos |
| enviou um link | esse link | o site que você informou |
| pediu uma imagem | a palavra de busca | Wikimedia Commons |
| perguntou sobre ciência | a palavra de busca | Europe PMC |

Seu nome, a memória do Ipi, seu perfil e as mensagens vizinhas **não** entram nessas solicitações. Não adicionamos nenhum identificador de dispositivo.

### Catálogo de metadados e novidades do aplicativo (`remote-config.json`)

Com o interruptor de internet ligado, o aplicativo faz uma solicitação GET anônima somente leitura no máximo uma vez a cada 12–24 horas (ou quando você toca em «Verificar atualizações») para o seu arquivo JSON estático público no GitHub Pages (`ernyzed-cyber.github.io`, espelho `raw.githubusercontent.com`):

- listas de modelos de provedores de IA na nuvem, links das páginas de chaves e avisos regionais;
- links para as comunidades oficiais do Ipi Ai (Telegram, Discord; e VK fora das compilações do Google Play);
- avisos de novas versões do aplicativo e comunicados importantes do Ipi Ai.

Nenhum cookie, chave de API, nome de usuário ou identificador de dispositivo é transmitido nessa solicitação, e endereços de servidores de API (`baseUrl`) nunca são alterados remotamente. Quando o interruptor de internet está desligado, essa solicitação nem sequer é executada. Novidades e dicas da comunidade também podem ser desligadas separadamente nas configurações.

### Mundos, cenas, cartões e fragmentos de diálogo

**Mundos** de interpretação de papéis, **Cenas**, arquivos `.ipishare` exportados, cartões PNG de personagens e **Fragmentos de diálogo** são criados e salvos **localmente no seu aparelho**. O aplicativo nunca faz envio automático deles — eles só saem do seu aparelho quando você toca em «Compartilhar» e escolhe um mensageiro ou outro aplicativo (a partir daí valem as regras daquele serviço).

## Quem pode ver essas solicitações

O Ipi fala com essas fontes **diretamente do seu celular**. Não existe servidor nosso no meio — portanto também não existem «logs no servidor do desenvolvedor». A própria fonte, como qualquer site, vê os dados normais da rede: o endereço IP da sua conexão, o horário e o texto da solicitação. Valem as regras próprias de cada fonte:

| Fonte | Para quê | Endereços |
| --- | --- | --- |
| Open-Meteo | clima e busca de cidades | `api.open-meteo.com`, `geocoding-api.open-meteo.com`, `open-meteo.com` |
| MET Norway (Instituto Meteorológico da Noruega) | previsão reserva — apenas quando o Open-Meteo não responde | `api.met.no` |
| Wikimedia: Wikipédia, Wikidata | respostas de referência e imagens por palavra (Commons) | `ru.wikipedia.org`, `en.wikipedia.org`, `de.wikipedia.org`, `fr.wikipedia.org`, `es.wikipedia.org`, `pt.wikipedia.org`, `api.wikimedia.org`, `query.wikidata.org`, `upload.wikimedia.org`, `commons.wikimedia.org` |
| Cotações do Banco Central da Rússia | taxas de câmbio | `www.cbr.ru` |
| CoinGecko | cotações de criptomoedas | `api.coingecko.com`, `www.coingecko.com` |
| Europe PMC | artigos científicos | `www.ebi.ac.uk` |
| Feeds de veículos (RSS/Atom) | notícias | os endereços dos próprios veículos, para os temas que você ativou |
| Telegram: interface de bots | seu próprio bot, opcional | `api.telegram.org`, `t.me` |
| Discord: interface de bots | seu próprio bot, opcional; servidor oficial da comunidade (apenas se você tocar) | `discord.com`, `discord.gg`, `gateway.discord.gg`, `cdn.discordapp.com`, `media.discordapp.net` |
| VK: interface de comunidades | seu próprio bot de comunidade, opcional (desativado nas compilações do Google Play) | `api.vk.ru`, `vk.ru`, `vk.com`, `userapi.com`, `vkuserphoto.ru` |
| Cérebro do Ipi: arquivo do modelo Gemma | baixado uma única vez | `huggingface.co`, `hf-mirror.com` |
| Vídeos «O Ipi sabe fazer» da trilha de recursos | baixados quando você toca em «Baixar vídeo», uma vez cada (cerca de 2 MB); apenas o pedido do arquivo chega ao servidor | `huggingface.co`, `hf-mirror.com` |
| Audição: modelos Vosk | baixados sob demanda | `alphacephei.com` |
| Voz: modelos sherpa-onnx | baixados sob demanda | `github.com` |
| A mente por chave (se você escolheu e concordou) | a conversa, contexto, anexos e memória (mais sua descrição de imagem ao tocar em «Desenhar») | `api.anthropic.com`, `api.openai.com`, `generativelanguage.googleapis.com`, `api.x.ai`, `api.deepseek.com`, `api.mistral.ai`, `api.groq.com`, `api.z.ai`, `oai.endpoints.kepler.ai.cloud.ovh.net`, `opencode.ai`, `api.cerebras.ai`, `integrate.api.nvidia.com`, `openrouter.ai`; páginas onde as chaves são criadas — `console.anthropic.com`, `platform.claude.com`, `platform.openai.com`, `aistudio.google.com`, `console.x.ai`, `platform.deepseek.com`, `console.mistral.ai`, `console.groq.com`, `z.ai`, `endpoints.ai.cloud.ovh.net`, `cloud.cerebras.ai`, `build.nvidia.com` |
| Catálogo de metadados e novidades do Ipi (somente leitura) | atualiza links públicos de chaves, listas de modelos, links oficiais da comunidade e avisos de atualização no máximo uma vez a cada 12–24 h, somente com internet ligada; nenhum dado pessoal, chave, cookie ou identificador é enviado | `raw.githubusercontent.com`, `ernyzed-cyber.github.io` |
| Lojas de aplicativos (somente ao tocar em «Atualizar») | abre a página oficial do Ipi Ai na loja da sua compilação | `play.google.com` (Google Play), `rustore.ru` / `www.rustore.ru` (RuStore) |
| Ferramentas MCP (se você conectou alguma) | os dados da chamada que você permitiu; com login no navegador, o registro do aplicativo e a troca de token de acesso | modelos prontos — `mcp.context7.com`, `mcp.deepwiki.com`, `api.githubcopilot.com`, `mcp.notion.com`; quaisquer outros — os que você digitou por conta própria |

As licenças variam e são todas abertas: Open-Meteo é CC-BY 4.0, MET Norway é CC-BY 4.0 e NLOD 2.0, Wikimedia é CC-BY-SA e CC0 (cada imagem no Commons traz sua própria licença e autor, e o Ipi mostra ambos), CBR e Europe PMC publicam dados abertos, e os modelos de cérebro, audição e voz usam Apache 2.0. Os feeds seguem as regras de seus veículos e o Telegram segue as próprias.

## A rede neural é baixada uma única vez

Para que o Ipi possa falar, o aplicativo baixa uma única vez um arquivo de modelo Gemma do Hugging Face (cerca de 2,6 GB ou 3,6 GB, dependendo do cérebro escolhido). Depois disso ele pensa **sem internet**. Suas palavras não são usadas para treinar esse modelo e nunca saem do aparelho: ele roda no seu celular do mesmo jeito que uma calculadora.

## A mente por chave — um segundo caminho, e não é privado

Por padrão, o Ipi pensa com uma rede neural que fica no seu celular, e nada sai do aparelho. Mas nas configurações («Cérebro do Ipi» → «Onde vive a mente») você pode escolher um segundo caminho: **uma rede neural de terceiros responde pela internet**, usando uma chave que você obtém e paga por conta própria.

Essa escolha é sua e vem desligada por padrão. Enquanto estiver desligada, o aplicativo nunca entra em contato com esses endereços.

**Se você ligar, não existe privacidade nesse caminho — e falamos isso de forma direta.** Tudo de que o Ipi precisa para responder vai para o servidor do provedor escolhido:

- suas mensagens e as respostas do Ipi nessa conversa;
- fotos e arquivos que você anexou;
- **a memória do Ipi sobre você** e o seu cartão «Sobre você»;
- os resumos do começo de conversas longas;
- suas tarefas e lembretes, quando o Ipi responde sobre eles.

Nós continuamos sem ver nada disso: nenhum servidor nosso participa desse trajeto — o celular se conecta diretamente ao provedor. Mas o provedor vê esses dados, e o que acontece com eles é decidido pelas regras **dele**, não pelas nossas. Leia antes de ativar: Anthropic, OpenAI, Google, xAI (Grok), DeepSeek, Mistral, Groq, Z.ai, OVHcloud, OpenCode, Cerebras, NVIDIA NIM e OpenRouter têm cada um as próprias regras, que mudam independentemente de nós. Se você digitou **o seu próprio endereço**, valem as regras de quem administra esse servidor.

Duas notas extras para o **Pool de múltiplas chaves** e **chaves de teste NVIDIA NIM**:

- **Pool de múltiplas chaves (reserva e rodízio):** se você ativar um pool com vários provedores, suas solicitações (incluindo contexto da conversa, anexos e memória do Ipi) são enviadas **apenas aos provedores que você ativou explicitamente no pool** com chaves salvas (em caso de limite, erro ou no modo rodízio, um turno pode ir para outro provedor ativado no pool). Nada é enviado a provedores fora do seu pool, e cada provedor adicionado exige sua confirmação expressa;
- **Aviso de registro de teste NVIDIA NIM:** nos termos gratuitos de teste / preview do NVIDIA NIM (`build.nvidia.com`, `integrate.api.nvidia.com`), a NVIDIA pode registrar e reter prompts e respostas (por exemplo, para monitoramento de segurança e avaliação do serviço). Não envie informações pessoais sensíveis usando uma chave gratuita de teste do NVIDIA NIM.

Mais três pontos importantes:

- **a mente por chave exige sua confirmação expressa** antes do primeiro uso e fica atrás do interruptor de internet (opcionalmente trancado com o código parental de quatro dígitos). Com a internet desligada, o Ipi avisa por escrito e não sai para a rede;
- **transferência internacional de dados:** os servidores do provedor de IA escolhido podem estar fora do seu país; ao conectar sua própria chave de API, você aceita a política de privacidade, os termos e a jurisdição desse provedor;
- **a chave fica salva só no seu celular**, em um arquivo separado. Ela nunca entra no arquivo de exportação de configurações, em denúncias de resposta nem no diário; na tela aparecem apenas os últimos quatro caracteres;
- **você pode voltar atrás a qualquer momento**, com um único interruptor. O cérebro baixado continua onde está, assim como suas conversas e sua memória.

## Ferramentas (MCP) são opcionais

A mente por chave pode usar **ferramentas** — servidores externos que você conecta por conta própria («Cérebro do Ipi» → «Mente por chave» → «Servidores de ferramentas»): busca em documentação, GitHub e outros. Nenhum vem conectado por padrão e, até que você adicione um, o Ipi nunca acessa esses endereços.

Se você conectou um servidor:

- **antes de cada chamada o Ipi mostra um cartão** — qual serviço, qual ferramenta e quais dados vão sair — e só faz a chamada quando você toca em «Permitir», ou se marcou antes essa ferramenta como «Confiar». Tanto adicionar um servidor quanto marcar «Confiar» exigem o código de quatro dígitos;
- **o servidor da ferramenta recebe os dados dessa chamada** — exatamente o que aparece no cartão — e sua chave desse servidor, se você informou uma. O que o servidor faz com isso é decidido pelas regras **dele**;
- **a resposta da ferramenta vai para o provedor da mente por chave**, junto com o restante da conversa, para que o Ipi consiga responder com base nela;
- as ferramentas funcionam **apenas com a internet ligada** e somente no chat comum: chats de papel, o livro e ligações não têm acesso a elas;
- **as chaves de servidores ficam salvas somente no seu aparelho**, em um arquivo separado: nunca saem na exportação de configurações e nunca são gravadas no diário.

Alguns serviços (como o Notion) não usam chave, mas **login pelo navegador**. O Ipi abre então a página de login do próprio serviço no seu navegador — você digita seu usuário e senha lá e o Ipi nunca os vê. Antes do primeiro login, o Ipi se registra no serviço como o aplicativo «Ipi». Depois do login, o serviço emite um token de acesso; ele fica salvo só no seu aparelho, junto às chaves de servidores, e da mesma forma nunca entra em exportações nem no diário. «Sair» na página do servidor apaga o token. Fazer login exige o código de quatro dígitos.

Os modelos prontos nas configurações apontam para `mcp.context7.com` e `mcp.deepwiki.com` (busca de documentação), `api.githubcopilot.com` (GitHub) e `mcp.notion.com` (Notion). Qualquer outro endereço é digitado por você — e então valem as regras de quem opera esse servidor.

## Reconhecimento de fala preciso no computador é opcional

No computador, o Ipi ouve comandos com seu próprio modelo pequeno, direto na máquina. O «reconhecimento de fala preciso» ouve de novo com um modelo maior uma frase que você já disse, de dois jeitos à sua escolha:

- **neste mesmo computador** — com o programa whisper que você mesmo indica. O Ipi abre o programa sem janelas e fecha junto consigo; a gravação não sai do computador;
- **pela internet, com a sua própria chave** — no OpenRouter, Groq, OpenAI ou em um servidor cujo endereço você mesmo digitou. Nesse caso **a gravação da frase dita ao Ipi vai para esse provedor**, e o que acontece com ela depende das regras **dele**. Funciona apenas com internet ligada; a chave fica salva em um arquivo separado no computador e não vai para lugar nenhum.

Em ligações e notas de voz, apenas a fala em si vai para transcrição — o trecho que o modelo pequeno já marcou como voz. O som ambiente entre as falas não vai para lugar nenhum. O reconhecimento de fala preciso vem desligado por padrão.

## Telegram, Discord e VK são opcionais

O Ipi pode responder no Telegram, Discord e VK por meio do **seu próprio bot** (no VK, o bot é a sua própria comunidade): você cria o token ou a chave e digita por conta própria. Se você ligar isso, suas mensagens passam por esse mensageiro e valem as regras **dele**, não as nossas. Se você nunca ligar, o Ipi nem entra em contato com ele.

No computador você pode ligar separadamente o **controle remoto via Telegram, Discord ou VK**: você envia um comando ao bot do seu computador (no VK, à comunidade do seu computador) e o Ipi executa no computador; o console Ipi Code também funciona ali. Comandos, respostas e quaisquer capturas de tela ou arquivos que você pedir ou enviar passam por esse mensageiro na sua conversa com o bot. Um arquivo que você escolhe no controle remoto do celular com «Enviar ao Telegram», «Enviar ao Discord» ou «Enviar ao VK» faz o mesmo caminho: o computador envia, o celular só pede. O controle remoto vem desligado por padrão e cada mensageiro tem seu próprio interruptor.

### Convidados e chats em grupo

O dono do bot decide se permite que outras pessoas (convidados) ou grupos conversem com seu bot. Por padrão desconhecidos são ignorados, e a escuta passiva de conversas em grupo não direcionadas ao bot fica **desligada por padrão** (só liga se o dono ativar explicitamente, e nunca coleta mensagens de usuários não aprovados).

Quando o dono usa uma **mente na nuvem por chave**:

- **consentimento obrigatório por convidado:** antes de o aplicativo enviar qualquer mensagem de um convidado para a IA na nuvem (no privado ou em grupo), o bot mostra exatamente os dados enviados a cada solicitação (texto da mensagem, contexto recente do chat, nome/nome de usuário, notas ou cartões salvos do convidado e fotos/arquivos anexados), o provedor e o nome do modelo, além de um link para esta política. Até o convidado tocar no botão de confirmação (ou enviar `/agree`), o código se recusa a enviar suas mensagens à IA na nuvem; trocar de provedor exige novo consentimento;
- **aviso de primeiro contato em grupos:** na primeira vez que o bot responde em um grupo usando IA na nuvem, ele publica um aviso claro informando o provedor, o link para esta política e os comandos abaixo;
- **comandos disponíveis para qualquer participante** no Telegram, Discord e VK:
  - `/privacy` — mostra qual cérebro está ativo (local ou provedor e modelo na nuvem), quais dados são salvos ou transmitidos e o link para esta política;
  - `/forget` — apaga do aparelho do dono o histórico do chat, notas/cartões de convidado, fatos de papéis e consentimento na nuvem daquele participante;
  - `/report [motivo]` (em resposta a uma mensagem do bot) — registra uma denúncia para o dono (com provedor/modelo) e tenta apagar a mensagem denunciada do bot.

## Denunciar uma resposta

Abaixo de cada resposta do Ipi há um botão «denunciar» — cobrindo tanto erros do modelo quanto categorias de segurança de IA (conselhos prejudiciais ou perigosos, discurso de ódio, conteúdo sexual/18+, assédio ou ameaças). Ao enviar uma denúncia, **a resposta marcada é ocultada imediatamente** no chat (com opção de exibir localmente); a denúncia fica salva **no seu celular** e não é enviada sozinha a lugar algum.

Você pode enviá-la por e-mail para ipi.ai.companion@gmail.com: o aplicativo mostra o e-mail pronto por inteiro — palavra por palavra — e abre o seu aplicativo de e-mail com ele. Tocar em «enviar» depende de você. O e-mail contém apenas sua pergunta, a resposta do Ipi, o motivo escolhido, o que você escreveu com suas palavras, o horário, o idioma, o tamanho do cérebro, uma nota indicando se a resposta foi montada por código ou escrita pelo modelo e (em respostas na nuvem) o provedor e nome do modelo. A memória do Ipi, o seu perfil e as mensagens vizinhas não vão nele.

Lemos esses e-mails para corrigir os erros do Ipi. Qualquer resposta volta para o endereço de onde você escreveu.

## Diário de diagnóstico

Gravar logs de diagnóstico no disco fica **desligado por padrão** (Configurações → Privacidade → «Diário de diagnóstico»). Mesmo ligado, fatos da memória pessoal, buscas brutas, prompts de imagem e transcrições de fala nunca são gravados — apenas eventos técnicos e contadores. Usar «Esquecer tudo» ou desligar o interruptor apaga os arquivos de diagnóstico.

## Permissões do Android e por quê

- **Internet** — tudo o que está na tabela acima, e somente enquanto o interruptor estiver ligado;
- **Microfone** — mensagens de voz e conversa por voz. O áudio é reconhecido **no aparelho** e não vai para lugar nenhum;
- **Câmera** — tirar uma foto para anexar ao chat, apenas quando você mesmo toca no botão de câmera;
- **Agenda (leitura e escrita)** — apenas quando você pede ao Ipi para consultar seus compromissos ou adicionar um evento na agenda do aparelho;
- **Não perturbe (Política de notificações)** — apenas quando você ativa o modo Foco em Cuidado;
- **Notificações** — lembretes, temporizadores e alarmes;
- **Alarmes exatos, trabalho em segundo plano, iniciar ao ligar, bloqueio de tela ativa** — para que um lembrete toque na hora certa em vez de esperar o celular acordar. O aplicativo não solicita `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`, e o backup em nuvem do sistema está desativado (`android:allowBackup="false"`);
- **Fotos e arquivos** — apenas os que você mesmo escolheu e anexou pelo seletor do sistema. O aplicativo não vasculha sua galeria.

## Crianças

O aplicativo não é voltado a crianças menores de 13 anos e não coleta dados sobre elas — nem sobre ninguém. Um adulto pode trancar opcionalmente o interruptor de internet, os mensageiros, o controle remoto e as ferramentas com um código parental de quatro dígitos (Configurações → Privacidade); com a internet desligada, a busca de imagens também fica desligada. Além disso, o próprio aplicativo recusa enviar buscas com palavras adultas nos seus seis idiomas.

O Ipi é uma rede neural. Como toda rede neural, ele **pode errar e inventar coisas**. Suas respostas não devem ser tomadas como aconselhamento médico, jurídico ou financeiro.

## Como apagar tudo

- uma conversa — mantenha pressionada na lista de chats;
- uma denúncia — na tela «Denúncias sobre respostas»;
- a memória do Ipi e seu perfil — «Esquecer tudo» no cartão «Sobre você»;
- **tudo de uma vez** — desinstale o aplicativo. As conversas, a memória e o arquivo do modelo baixado vão embora junto com ele. Nada seu fica conosco, porque nada seu jamais chegou até nós.

## Alterações

Se algo do que está escrito aqui mudar, este documento e a data no topo mudam junto. As revisões anteriores ficam visíveis no histórico do repositório.

Quando o Ipi envia um documento criado por ele (PDF, Word, …) em um chat privado de mensageiro, uma cópia desse arquivo fica armazenada nos servidores do mensageiro segundo as regras dele. A cópia local no seu aparelho é removida junto com o histórico do bot.
