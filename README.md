# Escalação do Palmeiras

Visualizador interativo de escalação do Palmeiras: escolha a formação, toque em cada posição para escalar jogadores do elenco e veja as opções do elenco por posição.

**Site:** https://danlippolis.github.io/elenco-palmeiras/

Projeto sem dependências e sem build: HTML + CSS + JavaScript puro.

| Arquivo | Para que serve |
|---|---|
| `index.html` | A página inteira (layout, estilos e código). Traz o elenco embutido como reserva. |
| `dados.json` | Elenco, formação e escalação padrão que todo mundo vê ao abrir o site. **É o jeito mais fácil de atualizar o elenco.** |
| `.nojekyll` | Faz o GitHub Pages servir os arquivos como estão. |

As fontes vêm do Google Fonts; sem internet, o navegador usa uma fonte do sistema.

## Funcionalidades

- **9 formações:** 4-3-3, 4-2-3-1, 4-4-2, 4-1-4-1, 4-1-2-1-2 (losango), 3-4-3, 3-5-2, 3-4-2-1 e 5-3-2. Ao trocar de formação, o app tenta manter cada jogador na mesma função.
- **Trocar jogador:** toque numa posição do campo. A lista separa quem joga ali de origem, quem também joga ali, os adaptados e os demais. Se o jogador escolhido já estiver no XI, os dois trocam de lugar.
- **Mudar a função de uma posição:** no mesmo painel (ex.: transformar um MC em MEI).
- **Opções por posição:** mostra até 2 reservas da função embaixo de cada titular, numerados pela ordem de reservas (ex.: "1º Fuchs").
- **Arrastar posições:** monta um desenho tático próprio; "Restaurar desenho" volta ao original.
- **Auto-escalar**, **Último XI** e **Desfazer**.
- **Incluir base:** mostra ou esconde os jogadores da base.
- **Ordenar reservas:** defina a ordem de cada posição com ↑ ↓ para saber quem é o reserva imediato. A ordem vale para as opções no campo, para a lista de escolha e para o Auto-escalar.
- **Salvar elenco e formação:** guarde com um nome uma cópia do elenco (com suas edições), da formação e dos titulares; carregue ou apague depois.
- **Jogadores sem posição:** aba fixa no rodapé com os jogadores do elenco que ainda não têm posição definida, para definir a posição ou excluir.
- **Backup em arquivo:** baixe, copie ou importe um `dados.json` com tudo (elenco editado, formações, salvamentos e ordem de reservas).
- **Elenco por posição:** lista agrupada por posição. Toque num jogador para editar número, nome, posição principal, posições secundárias, observação (lesão/suspensão) para tirá-lo da posição (ele vai para a aba **Jogadores sem posição**) ou para excluí-lo do elenco. Também dá para adicionar jogadores.

## Como abrir

**No computador:** clone o repositório e rode um servidor local. Abrir o `index.html` com duplo clique também funciona, mas aí o navegador não lê o `dados.json` e usa o elenco embutido no código.

```bash
git clone https://github.com/Danlippolis/elenco-palmeiras.git
cd elenco-palmeiras
python3 -m http.server 8000   # depois acesse http://localhost:8000
```

**Online:** o GitHub Pages já está ativo, publicando a branch `main` (pasta raiz) em https://danlippolis.github.io/elenco-palmeiras/. Cada push em `main` atualiza o site em 1–2 minutos (acompanhe na aba **Actions**). A configuração fica em **Settings → Pages**.

## Como salvar

### 1. No navegador (automático)

Tudo o que você muda na tela (formação, XI, posições arrastadas, jogadores editados) é salvo **automaticamente no navegador** (`localStorage`, chave `palmeiras-escalacao-v1`).

- Vale só para aquele navegador e aparelho. Aba anônima ou limpar os dados do site começa do zero.
- **Não altera o repositório.** Quem abrir o site em outro lugar vê o `dados.json` publicado.

### 2. Salvar elenco e formação (com nome)

Em **Salvar elenco e formação**, dê um nome e toque em **Salvar**. O app guarda uma cópia do **elenco inteiro** (com números, posições e observações editados), da **formação**, dos **titulares** e do desenho das posições, se você arrastou.

- **Carregar** volta tudo como estava naquele momento. O elenco atual é substituído pelo do salvamento; se carregou o errado, use **Desfazer**.
- **Apagar** remove o salvamento (dá para recuperar com **Desfazer**).
- Usar um nome que já existe substitui o salvamento antigo.
- Salvamentos feitos antes desta versão guardam só a escalação e aparecem como "só escalação".

### 3. Jogadores sem posição (aba no rodapé)

A aba **Jogadores sem posição**, fixa no rodapé, lista quem está no elenco mas não tem posição definida. O número ao lado do título mostra quantos são. Toque na aba para abrir.

Um jogador entra nessa aba quando:
- você toca nele em "Elenco por posição" e escolhe **Tirar da posição**. Ele sai do XI e das listas de posição, mas continua no elenco;
- você cadastra alguém com **Adicionar jogador** e deixa a posição como "Sem posição" (o padrão de um jogador novo);
- você escolhe "Sem posição" no cadastro de um jogador.

Em cada jogador da aba:
- **Definir posição** abre o cadastro para escolher a posição principal e as secundárias. Ao salvar, ele volta para "Elenco por posição".
- **Excluir** tira o jogador do elenco (dá para recuperar com **Desfazer**).

Para excluir alguém que tem posição, toque nele em "Elenco por posição" e use **Excluir do elenco**.

Jogadores sem posição ainda podem ser escalados manualmente: aparecem em "Outros" ao tocar numa posição do campo.

> Quem usou a versão anterior: os jogadores que estavam na aba "Removidos do elenco" voltam ao elenco como "sem posição", para você decidir se define a posição ou exclui.

### 4. Backup em arquivo

- **Baixar arquivo:** gera um `dados.json` com tudo.
- **Copiar dados:** copia o mesmo conteúdo como texto. Use quando o download não funcionar (por exemplo, dentro do app do Claude).
- **Importar arquivo:** carrega um `dados.json`, substituindo o que está no navegador (dá para voltar com **Desfazer**).

Serve para levar suas edições para outro aparelho ou navegador.

### 5. Publicar suas edições para todo mundo (no repositório)

1. No site, faça as edições e toque em **Baixar arquivo** (ou **Copiar dados**).
2. Substitua o `dados.json` do repositório pelo novo:
   - **Pelo site do GitHub:** abra o `dados.json` → lápis (**Edit this file**) → apague tudo e cole o conteúdo novo → **Commit changes**. Ou use **Add file → Upload files** com o arquivo baixado.
   - **Pelo terminal:**
     ```bash
     cp ~/Downloads/dados.json .
     git add dados.json
     git commit -m "Atualiza elenco"
     git push
     ```
3. Em 1–2 minutos o site mostra os novos dados para quem ainda não tem edições salvas no navegador.

> **Ordem de prioridade ao abrir a página:** dados salvos no navegador → `dados.json` → elenco embutido no `index.html`. Se você publicou um `dados.json` novo e não vê a mudança no seu navegador (porque ele já tem dados salvos), use **Importar arquivo** com esse `dados.json`, ou abra o site numa aba anônima.

## Como modificar

### Jeito fácil: pela própria página

Edite pela interface (toque num jogador no "Elenco por posição", use "Adicionar jogador" e "Função desta posição") e publique com o passo 4 de **Como salvar**.

### Editando o `dados.json` à mão

O arquivo tem:

- `f`: formação inicial (uma das chaves de `F`, ex.: `"3-4-3"`).
- `xi`: ids dos 11 titulares, na ordem das posições da formação (`null` = vazio).
- `lay`: desenhos customizados por formação. `{}` = desenho padrão.
- `pl`: o elenco. Cada jogador tem `id`, `n` (número), `name`, `s` (nome curto), `pos` (`""` = sem posição), `alt` (posições secundárias), `base` (`true`/`false`) e `obs`. Os campos significam o mesmo que na tabela abaixo.
- `saves`: salvamentos com nome (cada um com `name`, `f`, `xi`, `lay`, `pl`, `ord` e `at`).
- `ord`: ordem de reservas por posição, ex.: `{"ZAG":["gomez","murilo","barboza","fuchs"]}`. Quem não estiver na lista vai para o fim, na ordem padrão.
- `alt` / `base`: estado dos botões "Opções por posição" e "Incluir base".

Exemplo de jogador: `{"id":"flaco","n":42,"name":"Flaco López","s":"Flaco","pos":"CA","alt":[],"base":false,"obs":""}`. Confira se o JSON continua válido (vírgulas, aspas); se estiver inválido, a página ignora o arquivo e usa o elenco do código.

### Editando o código

Todo o código está no `index.html`, no bloco `<script>` do fim do arquivo. O elenco do código (`P0`) só é usado quando não existe um `dados.json` válido (por exemplo, abrindo o arquivo com duplo clique ou no artefato do Claude). Para mudar o que todo mundo vê, edite também o `dados.json`. As partes que você mais vai mexer:

### Elenco (`P0`)

Cada jogador é uma linha:

```js
// [id, número, nome, nome curto, posição, também joga, base, observação]
['flaco', 42, 'Flaco López', 'Flaco', 'CA', [], 0, ''],
['benedetti', 43, 'Benedetti', 'Benedetti', 'ZAG', ['LE'], 0, ''],
['kone', null, 'Koné', 'Koné', 'ZAG', [], 1, ''],
['piquerez', 22, 'Joaquín Piquerez', 'Piquerez', 'LE', [], 0, 'Lesão na coxa'],
```

| Campo | O que é |
|---|---|
| `id` | Identificador único, sem espaços. **Não mude o id de um jogador que já existe**: o último XI e os dados salvos no navegador usam ele. |
| `número` | Número da camisa, ou `null` se não tiver. |
| `nome` | Nome completo, usado nas listas. |
| `nome curto` | Nome exibido no campo. |
| `posição` | Posição principal (códigos abaixo). |
| `também joga` | Lista de posições secundárias, ex.: `['MEI','VOL']`. |
| `base` | `1` = jogador da base (some quando "Incluir base" está desligado), `0` = profissional. |
| `observação` | Texto livre. Se preenchido, aparece com um ponto vermelho no campo e o jogador perde prioridade no "Auto-escalar". Use `''` para nenhum. |

A ordem dentro de cada posição importa: o **Auto-escalar** prefere quem vem primeiro.

**Códigos de posição:** `GOL` goleiro · `ZAG` zagueiro · `LD` lateral/ala direito · `LE` lateral/ala esquerdo · `VOL` volante · `MC` meia central · `MEI` meia ofensivo · `PD` ponta direita · `PE` ponta esquerda · `CA` centroavante.

### Último XI (`LAST`)

```js
const LAST={f:'3-4-3',xi:['cmiguel','murilo','gomez','barboza','giay','marlon','evangelista','arthur','arias','flaco','sosa']};
```

`f` é a formação e `xi` são os ids dos 11 jogadores **na mesma ordem das posições da formação** (veja `F`). É também a escalação que aparece na primeira vez que alguém abre a página.

### Formações (`F`)

Cada formação é uma lista de 11 posições `[código, x, y]`, sempre começando pelo goleiro:

```js
'4-3-3':[['GOL',50,86],['LD',86,60],['ZAG',63,65],['ZAG',37,65],['LE',14,60],
         ['VOL',50,47],['MC',74,36],['MC',26,36],['PD',84,17],['CA',50,10],['PE',16,17]],
```

- `x`: 0 = lateral esquerda do campo, 100 = lateral direita (o time ataca para cima, então o lado direito do jogador fica à direita da tela).
- `y`: 0 = linha de fundo do adversário (topo), 100 = sua própria linha de fundo.
- Para criar uma formação nova, copie uma linha, mude o nome e as coordenadas. Ela aparece sozinha no seletor.
- Deixe cerca de 17 de diferença em `y` entre linhas próximas para os nomes não se sobreporem no celular.

### Proximidade entre posições (`NEAR`)

Define quais posições contam como "adaptado" (ex.: um lateral direito pode ser adaptado como ponta direita). Isso influencia a ordem das listas e o Auto-escalar.

### Cores e fontes

No topo do arquivo, em `:root`:

- `--g` verde Palmeiras, `--gd` verde escuro, `--acc` amarelo de destaque.
- O gramado está em `.pitch` (`repeating-linear-gradient`).
- Fontes: *Barlow Condensed* (títulos e nomes) e *Barlow* (texto), carregadas no `<link>` do Google Fonts.

### Se mudar a estrutura dos dados salvos

Se alterar o formato do estado (o objeto `S`, o mesmo do `dados.json`), troque a chave `KEY` (ex.: `palmeiras-escalacao-v2`) para que dados antigos salvos no navegador não quebrem a página.

## Ordem de reservas

Em **Elenco por posição**, toque em **Ordenar reservas** e use ↑ ↓ para mudar a ordem dentro de cada posição. Toque em **Concluir ordem** para sair.

- A lista de cada posição inclui quem joga ali de origem e quem "também joga" ali, então um volante pode ser o 1º reserva da zaga, por exemplo.
- Fora do modo de ordenação, cada jogador que não é titular mostra a etiqueta "1º reserva", "2º reserva" etc. O 1º reserva é o reserva imediato.
- **No campo**, as opções embaixo de cada titular seguem essa ordem e trazem o número. Quando há mais de uma posição igual (ex.: 3 zagueiros), os reservas são distribuídos: o 1º fica embaixo do primeiro zagueiro, o 2º embaixo do segundo, e assim por diante.
- O **Auto-escalar** escolhe na mesma ordem (pulando quem tem observação de lesão/suspensão). Por isso, quem você colocar no topo da lista passa à frente dos titulares atuais.
- Enquanto você não mexe na ordem, vale a padrão: posição principal antes de secundária, sem observação antes de com observação, profissionais antes da base.
- A ordem é salva junto com o elenco em **Salvar elenco e formação** e no `dados.json`.

## Fluxo sugerido com git

```bash
git checkout -b atualiza-elenco-2027   # crie um branch para a mudança
# edite os arquivos e teste com python3 -m http.server 8000
git add .
git commit -m "Elenco 2027: chegadas e saídas"
git push -u origin atualiza-elenco-2027
# abra um Pull Request no GitHub e faça o merge em main
```

Para mudanças pequenas, dá para commitar direto em `main`.

## Fonte dos dados

- Elenco: site oficial do Palmeiras (palmeiras.com.br/elenco) e escalações de dezembro de 2026, mais jogadores da base que atuaram no time principal (sem número informado).
- Último XI: Palmeiras x Toluca, Copa Intercontinental, 09/12/2026.
- **As posições secundárias são estimativas** e devem ser revisadas. Lesões e suspensões marcadas são do início de dezembro de 2026.

Projeto pessoal de fã, sem ligação oficial com a S.E. Palmeiras.
