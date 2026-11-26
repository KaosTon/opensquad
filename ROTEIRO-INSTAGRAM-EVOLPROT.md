# Roteiro: Instagram automático da EvolProt (@evolprot)

Montado em 26/11/2026 a partir do que já funciona no Tem Descontos (repositório `KaosTon/LINKSDEAFILIADOS`:
`lib/instagram.mjs`, `lib/instagram-agenda.mjs`, fluxo 06 do n8n, `MARKETING.md`). Serve para a sessão do
Claude que cuida da EvolProt montar a mesma automação na página @evolprot.

**Regra número 1:** tudo da EvolProt fica separado do Tem Descontos e da Virtus: app, token, conta de anúncio,
variáveis e fila próprios. Nenhum token vai para o chat, para o git ou para documento.

---

## 1. O que já existe (conferido nos prints de 26/11)

| Item | Situação | Identificação |
|---|---|---|
| Portfólio empresarial "Evolprot" | existe | `2555894261601148` |
| Instagram @evolprot | no portfólio, **sem pessoas atribuídas** | `17841479858382588` |
| Conta de anúncios | existe, **ainda sem configuração para veicular** | `1117848470842332` |
| Página do Facebook da EvolProt | conferir em Contas, Páginas | |
| App no Meta for Developers | criar (passo 2) | |

## 2. Passos na Meta (o Wellington faz, uns 20 minutos)

1. **Instagram profissional ligado à Página do Facebook.** No app do Instagram: Configurações, Tipo de conta, Conta
   profissional (Empresa). Depois, na Página do Facebook da EvolProt, Configurações, Contas vinculadas,
   Instagram, conectar o @evolprot. A API só publica em conta profissional ligada a uma Página.
2. **App:** developers.facebook.com, Meus apps, Criar app, tipo **Empresa**, escolher o portfólio
   **Evolprot**. Adicionar os produtos **Instagram** (API com login do Facebook) e **Marketing API**.
3. **Usuário do sistema:** Configurações do portfólio Evolprot, Usuários, Usuários do sistema, Adicionar
   (função Administrador). Em "Atribuir ativos", dar controle total de: a Página, o Instagram @evolprot,
   a conta de anúncios `1117848470842332` e o app.
4. **Token:** no usuário do sistema, "Gerar novo token", escolher o app, validade **Nunca expira**, com as
   permissões:
   `instagram_basic`, `instagram_content_publish`, `pages_show_list`, `pages_read_engagement`,
   `business_management` e, para anúncios, `ads_management` e `ads_read`.
5. **Guardar o token só nas variáveis do servidor** (Railway/n8n da EvolProt), nunca no chat:

   | Variável | Valor |
   |---|---|
   | `META_ACCESS_TOKEN` | o token do passo 4 |
   | `META_IG_USER_ID` | `17841479858382588` |
   | `META_PAGE_ID` | id da Página da EvolProt |
   | `META_AD_ACCOUNT_ID` | `act_1117848470842332` |
   | `INSTAGRAM_FEED` | `sim` (liga a publicação) |

6. **Conta de anúncios:** no Gerenciador, "Ir para a Visão geral da conta" e completar o que falta
   (forma de pagamento, dados da empresa). Só é preciso para anúncios; o Instagram automático funciona sem.

## 3. Como a publicação funciona (Graph API, v21.0)

A API do Instagram só aceita imagem e vídeo por **URL pública** (https). Por isso as peças ficam
publicadas num endereço do site da EvolProt (ou num servidor que sirva arquivos) antes de postar.

- **Foto no feed:** `POST /{ig-user-id}/media` com `image_url` e `caption`. Esperar o `status_code` do
  contêiner ficar `FINISHED` e depois `POST /{ig-user-id}/media_publish` com `creation_id`.
- **Carrossel (2 a 10 telas):** um contêiner por tela com `is_carousel_item=true`; depois um contêiner
  `media_type=CAROUSEL` com `children` (ids separados por vírgula) e a legenda; esperar e publicar.
- **Reel:** contêiner `media_type=REELS` com `video_url`, `caption` e `share_to_feed=true`; o vídeo demora
  mais para processar (conferir o `status_code` a cada 10 a 20 s); depois publicar.
- **Story:** contêiner `media_type=STORIES` com `image_url` e publicar.

Referência pronta no repositório do Tem Descontos: `lib/instagram.mjs` (feed), `lib/instagram-agenda.mjs`
(carrossel e Reel com espera e 3 tentativas) e `infra/n8n/sdk/06-instagram-conteudo.js` (o fluxo).

## 4. O método que deu certo no Tem Descontos

1. **Agenda no repositório, nada escrito por IA na hora de postar.** Um script gera as peças (imagem,
   carrossel, vídeo) e um `agenda.json` com `data`, `id`, `imagem` (ou `imagens`/`video`) e `legenda`.
   O Wellington aprova o lote (mosaico da semana) antes de publicar.
2. **A agenda vai para o ar junto com o site** (`/instagram/agenda.json` e as imagens em `/instagram/`).
3. **Fluxo do n8n a cada 30 minutos, das 18h às 22h:** lê a agenda, pega o item de hoje que ainda não saiu,
   publica uma vez, marca como feito. Se a Meta falhar, tenta de novo nas rodadas seguintes, até 3 vezes
   no dia, e na 3ª falha avisa o Wellington no WhatsApp.
4. **Uma variável liga e desliga** (`INSTAGRAM_FEED=sim`); Reel só com `INSTAGRAM_REEL=sim`.
5. **Conferir variável sem ver o valor:** um fluxo de ensaio que devolve só "tem" ou "não tem".

## 5. Cuidados específicos da EvolProt

- **Saúde e suplemento:** nada de promessa de resultado, cura ou efeito no corpo. Seguir o que a Anvisa
  permite para creatina e suplementos; citar a fonte quando falar de estudo.
- **Uma ação por post:** link na bio ou "chama no direct"; o Instagram não deixa link clicável na legenda.
- Começar com **3 posts por semana**, conteúdo útil (dica, mito ou verdade, como usar), e no máximo 1 em
  cada 4 vendendo.

## 6. Todos os tipos de postagem (o que já rodamos aqui)

| Peça | Como sai | De onde vem |
|---|---|---|
| Post de conteúdo (dica, mito ou verdade) | feed, 18h, da agenda | gerado no repositório, aprovado em lote |
| Carrossel educativo (até 10 telas) | feed, dias marcados | script de carrossel com fundo e texto fixos da marca |
| Reel (vídeo curto) | feed + Reels, com `INSTAGRAM_REEL=sim` | vídeo montado por código (HTML ou Remotion) ou gravado |
| Story do dia (card) | story, 1 por dia | card 1080x1920 gerado no servidor |
| Card do status do WhatsApp | chega no rascunho para encaminhar | o mesmo card do story |

Formatos: feed 1080x1350, story e Reel 1080x1920, texto dentro da área segura (sem nada importante nos
250 px de cima e de baixo).

## 7. Anúncios pela API (método da Virtus e do Tem Descontos)

1. **Tudo criado pausado.** Campanha, conjunto e anúncio criados pela Marketing API com
   `status=PAUSED`; o Wellington aprova no Gerenciador antes de gastar.
2. **Objetivo pelo que importa:** se a meta é contato, otimizar por **Lead** (evento do pixel), nunca por
   visualização ou engajamento. No Tem Descontos, otimizar por visualização trouxe clique barato que não
   virava nada.
3. **Teste de criativos:** 3 a 5 anúncios, cada um no seu conjunto com a mesma verba pequena (R$ 6 a
   R$ 10 por dia), 4 a 5 dias. Pausar o que não converte; ficar com 1 ou 2 vencedores.
   Vídeo com a pessoa ou o produto de verdade ganhou de imagem pronta (31% contra 5% de clique no botão).
4. **Subir verba só com regra:** 3 dias seguidos dentro da meta de custo por lead, então +20% (10, 12,
   14, 17, 20), sempre com o ok do Wellington. Fora da meta, trocar o criativo antes de pôr mais dinheiro.
5. **Limite de gastos da conta:** conferir antes de recarregar; com o limite atingido, a Meta pausa tudo
   mesmo com saldo.
6. **Referências de criativo:** olhar a Biblioteca de Anúncios dos concorrentes e ficar com os que rodam
   há mais tempo (sinal de que dão resultado), nunca copiar.

## 8. Medição (sem isso o anúncio não aprende)

- **Pixel próprio da EvolProt** (nunca o da Virtus nem o do Tem Descontos).
- **API de Conversões:** o servidor manda o evento **Lead** quando a pessoa faz a ação de verdade
  (preenche, clica em "falar no WhatsApp"), com `fbc`/`fbp` e o id do clique, sem duplicar.
- **Página de entrada própria** para o anúncio (como o `/entrar` do Tem Descontos): botão na primeira
  tela, sem menu, e o link marcando a origem (`?de=anuncio:nome-do-criativo`) para saber qual
  criativo trouxe cada contato.
- **Relatório diário** automático (23h50) no WhatsApp: gasto, cliques, leads e custo por lead de cada
  anúncio, mais o saldo da conta.

## 9. Segurança e rotina (aprendido aqui)

- Token só em variável; para conferir, fluxo de ensaio que devolve só "tem" ou "não tem".
- Vigia: um fluxo que confere a cada 10 minutos se o que é crítico está no ar e avisa no celular (ntfy)
  quando cai e quando volta.
- Publicar sempre a partir do repositório com testes; nada vai ao ar sem prévia e ok do Wellington.
- Sem travessão nos textos, sem promessa falsa, sem urgência inventada.
- Revisão semanal do Search Console do site (impressões, cliques, páginas não indexadas) para o site
  e o Instagram puxarem um ao outro.

## 10. Ordem de trabalho para a sessão da EvolProt

1. Conferir com o Wellington os passos da seção 2 (tem ou não tem cada variável).
2. Definir onde as imagens ficam públicas (site da EvolProt ou servidor).
3. Gerar o primeiro lote de 1 semana (seção 4), mostrar o mosaico, esperar o ok.
4. Criar o fluxo de publicação no n8n da EvolProt, testar com 1 post, publicar o fluxo.
5. Stories e Reels (seção 6).
6. Pixel, API de Conversões e página de entrada (seção 8).
7. Teste de criativos com campanhas **pausadas** até o ok (seção 7) e relatório diário.
8. Vigia e revisão semanal (seção 9).

---

## Frase para colar na sessão da EvolProt (junto com este arquivo)

> Anexei o ROTEIRO-INSTAGRAM-EVOLPROT.md. Quero o Instagram @evolprot postando sozinho, do mesmo jeito que já
> funciona no Tem Descontos (repositório KaosTon/LINKSDEAFILIADOS: lib/instagram.mjs,
> lib/instagram-agenda.mjs e o fluxo 06). Leia o roteiro, me diga o que falta da parte da Meta (seção 2) e
> siga a ordem da seção 10 (Instagram, postagens, API, anúncios, medição e relatórios, do jeito que fazemos no Tem Descontos e na Virtus). Tudo separado do Tem Descontos e da Virtus, token só nas variáveis, e me mostre o
> primeiro lote de posts antes de publicar qualquer coisa.
