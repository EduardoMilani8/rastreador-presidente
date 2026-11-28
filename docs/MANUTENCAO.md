# Manutenção

Guia para quem mantém o repositório e a publicação do site. Para entender o projeto ou contribuir, comece pelo
[README](../README.md) e pelo [CONTRIBUTING](../CONTRIBUTING.md).

## Configuração no GitHub (uma vez, feita pelo dono)

1. Crie um repositório **público** e envie este código para o ramo `main`.
2. Em **Settings → Pages**, escolha **Source: GitHub Actions**.
3. Pronto. Não é preciso mudar as permissões gerais do repositório em Settings → Actions: o workflow declara as
   permissões de que precisa (`contents: write` só no job que grava `data/`, e `pages: write` no de publicação).
4. Só um segredo: `FACTCHECK_API_KEY`, a chave da Fact Check API usada pelas frases checadas automáticas (ver
   "Frases checadas automáticas" abaixo). Sem ele, o resto funciona e o site avisa que essa fonte está sem atualizar.
   O `CONTATO_URL` (endereço que vai no User-Agent das requisições,
   para as fontes saberem quem está consultando) é definido pelo próprio workflow com a URL do repositório. Não o
   defina à mão e não coloque e-mail pessoal em lugar nenhum.

O primeiro `push` já dispara a coleta e a publicação. O endereço do site aparece no resumo do job "publicar".

## O que significam os e-mails de falha

O GitHub avisa por e-mail quando uma execução do workflow falha. Aqui isso acontece em dois casos:

- **Uma fonte está fora do ar há mais de 6 horas.** O log do passo "Coletar fontes" mostra o erro de cada fonte nessa
  execução (`Falha em dou: ...`) e diz quais passaram do limite (`Fontes com falha há mais de 6 horas: agenda, dou...`);
  `data/status.json` guarda o motivo da primeira falha. Falhas mais curtas só aparecem como aviso no site, sem e-mail.
  **Exceções: o DOU, os Comunicados do Planalto e as Frases checadas (Fact Check API).** O DOU por ser instável, o
  Planalto por decisão do mantenedor (os e-mails só inundavam a caixa) e a Fact Check API por ser uma API "alpha" do
  Google: os três só avisam (site, log e rotina de verificação) e nunca derrubam o
  workflow; a lista está em `FONTES_QUE_SO_AVISAM`, em `src/pipeline/run.ts`. Por isso, **olhe o aviso do site ou
  `data/status.json` de vez em quando**: se um deles ficar fora por dias, nenhum e-mail vai avisar. Passado o limite, nas outras fontes, enquanto a fonte continuar fora do ar, **chega um e-mail a cada 10 minutos**; eles param sozinhos
  quando ela volta. Os dados já
  publicados continuam no ar e o site mostra um aviso com o nome da fonte.
  - `páginas de agenda pediram login`: dois ou mais dias da agenda passaram a exigir login. Em geral é o site do
    Planalto bloqueando o acesso. Se forem mesmo dois dias não públicos, os avisos só param quando um deles sair da
    janela de coleta — e, como a janela recua enquanto a fonte está em falha, isso pode levar **até 14 dias**.
  - `coleta interrompida depois de 2 falhas de rede seguidas`: a fonte não respondeu; a execução desiste dela para
    não estourar o tempo do job e tenta de novo na próxima.
  - Comunicados do Planalto. Desde 28/10/2026 vêm da lista da página de notícias
    (`URL_PAGINA_PLANALTO` em `src/collectors/planalto.ts`), porque o feed parou em 27/09/2026 e o Planalto não tem
    outro. Mensagens:
    - `Lista parada: a notícia mais recente é de DD/MM/AAAA`: a página responde, mas nada novo há mais de 10 dias.
    - `não tem a lista "ul.listagem-noticias-com-foto"`, `nenhum tem link https...` ou `foi redirecionada para...`:
      o visual ou o endereço da página mudou (ou ela passou a pedir login). Para corrigir: **Actions → Capturar página
      para teste → Run workflow** com o endereço da página; o HTML chega numa branch `captura/<execução>`. Troque a
      fixture `tests/fixtures/planalto/noticias-2026-10-27.html` pelo trecho novo, ajuste o seletor e apague a branch.
    - Notícias publicadas até 27/09/2026 não entram (`INICIO_PAGINA_PLANALTO`): até ali os comunicados vieram do
      feed, quase sempre como avisos de pauta, e a notícia do mesmo evento repetiria o registro.
  - `HTTP 404` no DOU ou `Redirecionamento inesperado`: o endereço da fonte mudou; é preciso ajustar o coletor.
    Fora do Actions o CDN do in.gov.br costuma bloquear o acesso (403): para ver a página, use **Actions → Capturar
    página para teste** com `https://www.in.gov.br/leiturajornal?data=DD-MM-AAAA&secao=do1` (ou `do1e`, ou a capa
    `https://www.in.gov.br/`); a captura grava também os cabeçalhos da resposta. Caso aberto em 28/11/2026:
    [notas/2026-11-28-dou-404.md](notas/2026-11-28-dou-404.md).
- **Não há mandato configurado para a data de hoje** (ver abaixo). A coleta para por completo até a configuração ser
  atualizada; depois de 24 horas sem mudança nos dados, o site passa a mostrar "Última alteração nos dados: ...".
- **A publicação falhou** (job "publicar", passo `deploy-pages`, mensagem `No artifacts named "github-pages"`). É uma
  demora do GitHub em listar o pacote recém-enviado; o workflow já tenta de novo sozinho depois de 30 segundos. Os
  dados continuam gravados e a próxima coleta com novidade publica tudo. **Não use "Re-run"**: a reexecução parte do
  commit antigo e falha por outro motivo. Para publicar na hora, use **Run workflow**.

Se os e-mails incomodarem durante uma falha longa, desative o workflow em **Actions → Atualizar dados e publicar →
Disable workflow** e reative depois; na volta, a coleta recua até 14 dias para recuperar o período (para mais do que
isso, use `npm run backfill`).

Para recoletar agenda e Diário Oficial de um período sem ligar o PC: **Actions → Atualizar dados e publicar → Run
workflow**, preenchendo "Recoletar a partir de" e "Recoletar até" (AAAA-MM-DD). É o mesmo `npm run backfill`, com uma
requisição por segundo; use intervalos curtos (o job tem 15 minutos). Se algum dia falhar, a execução fica vermelha e o
log diz quais dias repetir. O log da coleta normal também mostra quantas notícias a página do Planalto trouxe, a data da
mais recente e quantas citam o presidente.

## Troca de mandato (posse em 5 de janeiro)

`config/mandatos.json` diz qual presidente o site acompanha em cada período e onde fica a agenda dele. Pela Emenda
Constitucional 111/2021, o presidente eleito em 2026 toma posse em 5 de janeiro de 2027 (e não mais em 1º de janeiro):
o mandato 2023 termina em `2027-01-04`.

**Já configurado (28/10/2026):** Lula foi reeleito, e o mandato `2027-01-05` a `2031-01-04` foi acrescentado com o
**mesmo endereço de agenda** de 2023–2026. O Planalto pode trocar esse endereço na posse. Se trocar, a agenda nova responde
404 no endereço antigo, e 404 é "dia sem agenda": **ninguém é avisado**. Por isso, **em 05/01/2027 (ou no primeiro dia útil
depois):**

1. Abra a agenda do dia no site do Planalto e compare o endereço com `agendaBase` (tudo antes de `/AAAA-MM-DD`).
2. Confira na capa do rastreador se os compromissos do dia apareceram. A rotina de verificação também acusa, em dia útil
   depois das 12h, se não houver agenda de hoje nem de ontem.
3. Se o endereço mudou, corrija `agendaBase` do mandato 2027 e rode **Actions → Atualizar dados e publicar → Run
   workflow** com "Recoletar a partir de" `2027-01-05` para recuperar os dias perdidos.

Na posse seguinte (`2031-01-05`) a coleta falha de propósito, com a mensagem `Nenhum mandato configurado cobre
2031-01-05. Atualize config/mandatos.json...`, em vez de continuar lendo a agenda errada em silêncio.

Para trocar, acrescente um item à lista (mantendo os anteriores, que continuam valendo para o histórico):

```json
{
  "presidente": "Nome completo",
  "nomes": ["Nome usado na imprensa"],
  "inicio": "2031-01-05",
  "fim": "2035-01-04",
  "agendaBase": "https://www.gov.br/planalto/pt-br/acompanhe-o-planalto/agenda-do-presidente-da-republica-.../agenda-do-presidente-da-republica"
}
```

- `agendaBase` é o endereço da agenda **sem** a data no fim; abra a agenda de um dia no site do Planalto e copie o
  endereço até antes de `/AAAA-MM-DD`. Confira mesmo que o presidente seja o mesmo: o endereço pode mudar.
- `nomes` é usado para buscar notícias e reconhecer comunicados que citam o presidente.
- Depois do commit, rode o workflow à mão (**Actions → Run workflow**) e confira se a agenda do dia apareceu.
- Revise também `site/sobre.html` se o texto citar algo específico do mandato anterior.

## Aviso da eleição na capa

A capa mostra, como primeiro aviso, o resultado do 2º turno de 2026 com o link para o TSE (`site/src/eleicao.ts`). Ele
some sozinho na posse, em 05/01/2027.

**Situação em 28/10/2026:** `RESULTADO` já está preenchido (Lula reeleito), com o link da notícia do TSE que declara o
resultado. Antes disso, com `RESULTADO` igual a `null`, o aviso só dava a data do 2º turno e remetia ao TSE, sem dizer
quem ganhou. Para uma próxima eleição, o mesmo arquivo serve de modelo: o nome só aparece com um endereço `https`
oficial que o comprove:

```ts
export const RESULTADO: ResultadoEleicao | null = { eleito: 'Nome', fonteUrl: 'https://...' };
```

Depois de mudar, rode `npm test`, faça o commit e confira o site.

## Falas checadas: acrescentar uma checagem

A página "Falas checadas" mostra o que está em `config/checagens.json`. A lista é conferida à mão: o robô não procura
checagens sozinho.

**O que entra:** matéria de uma agência listada em `config/agencias.json` em que ela transcreveu e checou falas do
**próprio presidente** num evento (entrevista, podcast, discurso, debate, coletiva ou pronunciamento). **Não entra:**
checagem de boato, montagem ou frase falsa atribuída ao presidente ("é falso que Lula disse..."). Na dúvida, não
acrescente.

1. No GitHub, abra `config/checagens.json` → ícone de lápis.
2. Acrescente um item (a ordem no arquivo não importa; o site ordena pela data da fala):

   ```json
   {
     "id": "2026-03-12-aos-fatos-entrevista-radio",
     "data": "2026-03-12",
     "tipo": "entrevista",
     "evento": "Entrevista à Rádio Exemplo",
     "agencia": "aos-fatos",
     "titulo": "Título exatamente como a agência publicou",
     "url": "https://www.aosfatos.org/noticias/endereco-da-materia/",
     "publicadaEm": "2026-03-13",
     "vereditos": [{ "rotulo": "Falso", "frases": 3 }, { "rotulo": "Verdadeiro", "frases": 5 }]
   }
   ```

   - `id`: a data da fala, a agência e duas ou três palavras do evento, em minúsculas e com hífens. Não pode repetir.
   - `data` é o dia da fala; `publicadaEm`, o dia em que a agência publicou a checagem.
   - `tipo`: `entrevista`, `podcast`, `discurso`, `debate`, `coletiva` ou `pronunciamento`.
   - `vereditos` é opcional. Copie os rótulos com as palavras da agência e conte as frases de cada um. Se a matéria não
     deixar claro, apague o campo.
   - Se a agência corrigir a matéria depois, acrescente `"errata": { "data": "AAAA-MM-DD", "texto": "..." }`.
3. Faça o commit com uma mensagem como `checagens: entrevista de 12/03/2026 (Aos Fatos)`.

O CI confere o arquivo. A próxima coleta valida de novo e publica em poucos minutos. Se algo estiver errado (agência
fora da lista, link que não é da agência, id repetido, data no futuro...), **a lista nova não é publicada**: o site
continua com a anterior, mostra o aviso "Lista de falas checadas" e o motivo fica em `data/status.json`. Se o erro
não for corrigido em 6 horas, o workflow passa a falhar e chegam os e-mails.

**Agências:** só entram signatárias verificadas da IFCN. Confira o status antes de incluir: a lista pública
`https://github.com/IFCN/verified-signatories` pode estar incompleta (em 27/10/2026 não trazia a Lupa, cuja
verificação foi confirmada à parte em 28/10/2026). Para acrescentar uma, inclua em `config/agencias.json` o `id`, o
`nome` e os `prefixos` (o começo dos endereços das matérias de checagem, terminando em `/`), atualize a seção "Falas
checadas" de `site/sobre.html` e o teste de `tests/pipeline/falas.test.ts`.

## Frases checadas automáticas (Fact Check API)

A parte de cima da página "Falas checadas" vem sozinha da **Fact Check Tools API** do Google, que reúne as marcações
ClaimReview que as agências publicam. Uma vez por hora (na primeira coleta da hora), o robô busca as checagens do
último mês de cada agência de `config/agencias.json` (na primeira vez, quando ainda não há
`data/frases-checadas.json`, faz a carga completa), fica só com as frases que a **própria agência** atribui ao
presidente pelo nome e acumula em `data/frases-checadas.json`.
As regras estão em `src/pipeline/frases.ts` e na página Sobre.

**A chave.** Fica no segredo `FACTCHECK_API_KEY` (Settings → Secrets and variables → Actions), criado com uma chave de
API do Google Cloud com a Fact Check Tools API ativada e restrita a ela. O workflow a passa só ao passo "Coletar
fontes", ela vai no cabeçalho das requisições (nunca no endereço) e é apagada de qualquer mensagem de erro. Em
execução local sem a chave, a fonte é simplesmente pulada.

**Avisos que podem aparecer** (site e `data/status.json`, fonte `frases`; nunca mandam e-mail):

- `falta o segredo FACTCHECK_API_KEY`: o segredo foi apagado ou renomeado.
- `chave da Fact Check API recusada; confira o segredo FACTCHECK_API_KEY`: a chave expirou, foi apagada no Google
  Cloud ou perdeu a restrição certa. Crie outra e troque o segredo.
- `503 UNAVAILABLE` e parecidos: a API do Google está fora. Ela responde 503 em rajadas curtas, então a agência que
  falha é tentada de novo no fim da mesma rodada; o aviso só aparece se falhar também nessa segunda vez. A hora
  seguinte tenta outra vez, e nada já publicado some.

**Tirar uma frase marcada errado.** Se uma agência atribuir ao presidente uma frase que não é dele, ache o `id` do
item em `data/frases-checadas.json` e acrescente em `config/frases-excluidas.json`:

```json
[{ "id": "aos-fatos-0123456789ab", "motivo": "A agência atribuiu ao presidente uma frase de outra pessoa." }]
```

Na próxima consulta à API (em até uma hora) o item sai do arquivo e do site. Não apague o item de `data/` à mão.

**Testar a API sem mexer em nada:** **Actions → Testar Fact Check API → Run workflow**. Ele só lê e mostra, por
agência, quantas checagens aparecem, como cada uma preenche "quem disse" e alguns exemplos. A opção "bruto" imprime
um recorte literal da resposta, para virar fixture de teste em `tests/fixtures/factcheck/`.

## Prévia de link (imagem e texto ao compartilhar)

As cinco páginas trazem marcações Open Graph com o endereço completo do site (`https://rastreadordopresidente.com.br/`),
porque quem monta a prévia lê a página de fora e não resolve caminho relativo. Se o domínio mudar, troque o endereço
nas cinco páginas de `site/` e em `tests/site/paginas.test.ts`.

A imagem é `site/public/capa-social.png` (1200 × 630). Para refazê-la depois de mudar fontes ou cores:
`python3 scripts/gerar-capa-social.py` (precisa do Pillow).

## Atualizar as GitHub Actions

Os workflows usam cada action fixada pelo SHA do commit, com a versão em comentário
(`actions/checkout@3d3c42e... # v7.0.1`): uma tag pode ser movida para outro código, um SHA não. Para atualizar, pegue
o SHA da versão nova (`git ls-remote --tags https://github.com/actions/checkout`), troque o SHA e o comentário juntos e
rode `npm test` (o teste `tests/workflows.test.ts` recusa action sem SHA, `${{ }}` dentro de comando de shell e
checkout que guarda o token fora dos jobs que fazem push: o que grava os dados e o de captura de páginas).
