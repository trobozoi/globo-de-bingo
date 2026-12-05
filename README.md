# 🎱 Globo de Bingo

Um globo de bingo completo que roda direto no navegador: sorteia os números de 1 a 75 com animação, fala as frases tradicionais com um locutor em português do Brasil, gera cartelas em PDF e confere quem gritou BINGO.

## 🌐 Acesse online

**👉 https://trobozoi.github.io/globo-de-bingo/**

Abra o link no computador, no celular ou na TV do salão. Não precisa instalar nada.

---

## Índice

- [Recursos](#recursos)
- [Como jogar](#como-jogar)
- [Regras do bingo de 75 bolas](#regras-do-bingo-de-75-bolas)
- [Locutor (voz em português do Brasil)](#locutor-voz-em-português-do-brasil)
- [Bolas especiais](#bolas-especiais)
- [Comentários sobre a sorte](#comentários-sobre-a-sorte)
- [Temas da festa](#temas-da-festa)
- [Cartelas em PDF](#cartelas-em-pdf)
- [Conferir bingo](#conferir-bingo)
- [Atalhos de teclado](#atalhos-de-teclado)
- [Dicas para usar no salão](#dicas-para-usar-no-salão)
- [Personalizar](#personalizar)
- [Rodar no seu computador](#rodar-no-seu-computador)
- [Publicar no GitHub Pages](#publicar-no-github-pages)
- [Tecnologias](#tecnologias)
- [Perguntas frequentes](#perguntas-frequentes)

---

## Recursos

| Recurso | O que faz |
|---|---|
| **Globo animado** | Começa com 75 bolinhas coloridas. A cada sorteio ele gira e desacelera até parar, e a bola sorteada sai pela saída lateral. As bolinhas restantes se acomodam no fundo, e o globo vai esvaziando. |
| **Suspense** | Em cerca de 30% dos sorteios o globo quase para, uma bolinha chega até a saída e volta ("Ops! Voltou pro globo!"). Depois o globo gira de novo e o número sai com rufar de tambores. |
| **Frase de cada número** | Antes do número aparece a frase tradicional: *"Idade de Cristo…"* → **N - 33**. |
| **Número em destaque** | Bola grande com a letra e o número, por exemplo **B - 1**, e o texto "Número 1 da letra B". |
| **Últimos 5 números** | Ficam embaixo do destaque, em tamanho menor. |
| **Painel BINGO** | Cinco colunas (B, I, N, G, O) com os 75 números. Os sorteados acendem na cor da letra. |
| **Histórico completo** | Todos os números na ordem em que saíram (1º, 2º, 3º…), com o contador "X de 75". |
| **Locutor** | Fala a frase e o número em voz alta, com vozes do português do Brasil. Liga e desliga separado dos efeitos sonoros. |
| **Efeitos sonoros** | Cliques durante o giro, acorde ao revelar o número, tambores, fanfarra e "alarme falso". Tudo é gerado no navegador, sem arquivos de áudio. |
| **Botão BINGO!** | Solta confete, toca fanfarra, pausa o jogo e abre a conferência da cartela. |
| **Bolas especiais** | Bola de ouro (prêmio) e Bola maluca (desafio para a sala). |
| **Comentários sobre a sorte** | Frases como "De novo o G? Esse globo tem preferência!" ou "Últimas 5 bolas… o coração acelera!". |
| **365 temas de festa** | Natal, Halloween, Festa Junina, Começo do Verão, Pizza, Dinossauros… Cada tema tem sua figura e muda as cores da página. |
| **Cartelas em PDF** | Gera de 1 a 1000 cartelas para imprimir, quatro por folha A4. |
| **Conferir bingo** | Confere uma cartela impressa pela série e pelo número, ou pelos números digitados à mão. |
| **Salva o jogo** | Se a página for recarregada, o sorteio continua de onde parou. |
| **Responsivo** | Funciona no computador, no tablet, no celular e na TV. |

---

## Como jogar

1. Abra o site: **https://trobozoi.github.io/globo-de-bingo/**
2. (Opcional) Clique em **Tema da festa** e escolha o tema do evento.
3. (Opcional) Clique em **Cartelas em PDF**, gere as cartelas, imprima e distribua.
4. Clique em **Sortear** ou aperte a tecla **Espaço**.
5. O globo gira, o locutor fala a frase, e depois aparecem a letra e o número.
6. Os jogadores marcam o número nas cartelas.
7. Quando alguém gritar bingo, clique em **BINGO!**, confira a cartela e depois clique em **Continuar o jogo**.
8. Para começar uma nova partida, clique em **Reiniciar**. A página pede confirmação antes de apagar.

---

## Regras do bingo de 75 bolas

Os números são divididos pelas letras da palavra **BINGO**:

| Letra | Números | Cor |
|:---:|:---:|:---:|
| **B** | 1 a 15 | 🔴 Vermelho |
| **I** | 16 a 30 | 🟠 Laranja |
| **N** | 31 a 45 | 🟡 Amarelo |
| **G** | 46 a 60 | 🟢 Verde |
| **O** | 61 a 75 | 🔵 Azul |

- Cada número sai uma única vez.
- O sorteio usa o gerador de números aleatórios criptográfico do navegador (`crypto.getRandomValues`).
- Quando os 75 números saem, aparece o aviso de **Fim de jogo**.

---

## Locutor (voz em português do Brasil)

O locutor fala:

1. a frase do número: *"Idade de Cristo…"*
2. a letra e o número: *"Na letra Ene, número trinta e três!"*
3. a bola especial e o comentário, quando houver.

**Escolher a voz:** o seletor **Voz**, ao lado do botão do locutor, lista as vozes em português do Brasil instaladas no aparelho. A escolha fica guardada. Alguns exemplos:

| Navegador / sistema | Vozes comuns |
|---|---|
| Google Chrome | Google português do Brasil |
| Microsoft Edge / Windows | Francisca, Antonio |
| Safari / Mac / iPhone | Luciana, Felipe |

**O seletor "Voz" não aparece?** Então o aparelho não tem voz brasileira instalada:

- **Windows:** Configurações → Hora e idioma → Fala → Adicionar vozes → *Português (Brasil)*
- **Mac:** Ajustes do Sistema → Acessibilidade → Conteúdo Falado → Voz do sistema → Gerenciar vozes → *Português (Brasil)*
- **iPhone/iPad:** Ajustes → Acessibilidade → Conteúdo Falado → Vozes → *Português (Brasil)*
- **Android:** Configurações → Sistema → Idiomas → Saída de conversão de texto em voz → *Português (Brasil)*

Depois de instalar, recarregue a página.

> O botão **Locutor** liga e desliga só a voz. O botão **Efeitos sonoros** liga e desliga os outros sons.

---

## Bolas especiais

A partir da 3ª bola, cerca de **1 em cada 8** sorteios vira uma bola especial. A bola ganha um brilho, solta confete, e o desafio aparece na caixa do globo.

- ⭐ **Bola de ouro:** um prêmio para quem tem o número. Ex.: *"Quem tiver esse número ganha uma salva de palmas da sala!"*
- 🤪 **Bola maluca:** um desafio divertido. Ex.: *"Quem tiver esse número imita uma galinha!"*, *"A sala inteira faz uma ola!"*

As bolas especiais ficam marcadas com **★** no painel, nos últimos números e no histórico.

---

## Comentários sobre a sorte

Depois de cada número, o site pode comentar a rodada:

| Situação | Exemplo |
|---|---|
| Primeira bola | "Primeira bola da noite! Boa sorte a todos!" |
| Mesma letra duas vezes seguidas | "De novo o G? Esse globo tem preferência!" |
| Três ou mais da mesma letra | "3 bolas seguidas da letra B! Esse globo tem um favorito." |
| Números vizinhos em sequência | "Vizinhos! O 33 e o 34 saíram em sequência." |
| Uma letra que não sai há muito tempo | "A letra O sumiu… já são 9 bolas sem ela." |
| Coluna completa | "Coluna B completa! Não sobrou nenhum B no globo." |
| Número igual à rodada | "Coincidência! A bola 7 saiu na 7ª rodada." |
| Dígitos iguais (11, 22, 33…) | "Número de dígitos iguais, que bonito!" |
| Reta final | "Só restam 10 bolas no globo!" / "Últimas 5 bolas… o coração acelera!" |

---

## Temas da festa

Clique em **Tema da festa** para abrir a lista de **365 temas**. Cada tema tem uma figura e uma categoria, e dá para buscar pelo nome ou filtrar por categoria:

| Categoria | Exemplos |
|---|---|
| Datas e festas | 🎃 Halloween, 🎅 Natal, 🌽 Festa Junina, 🎭 Carnaval, 🐰 Páscoa, 🎂 Aniversário |
| Estações e clima | ☀️ Começo do Verão, 🍂 Começo do Outono, ❄️ Começo do Inverno, 🌸 Começo da Primavera |
| Natureza | 🌊 Praia, ⛰️ Montanha, 🏕️ Acampamento, 🌻 Girassóis |
| Animais | 🐶 Cachorros, 🐱 Gatos, 🦕 Dinossauro, 🦄 Unicórnio |
| Comidas e bebidas | 🍕 Pizza, 🍦 Sorvete, 🥘 Feijoada, 🍿 Pipoca |
| Esportes | ⚽ Futebol, 🏐 Vôlei, 🏆 Copa do Mundo, ♟️ Xadrez |
| Profissões | 🚒 Bombeiros, 👩‍🚀 Astronauta, 🏫 Escola |
| Lugares e viagens | 🗼 Paris, 🎡 Parque de Diversões, 🚢 Cruzeiro |
| Música e arte | 🎸 Rock, 🪗 Forró, 🎤 Karaokê, 🎶 Samba |
| Ciência e espaço | 🪐 Planetas, 🛸 Disco Voador, 🤖 Robôs |
| Fantasia e aventura | 🧙 Magos, 🏴‍☠️ Piratas, 🦸 Super-heróis |
| Brincadeiras e hobbies | 🎲 Jogos de Tabuleiro, 🧩 Quebra-cabeça, 🎮 Videogame |

O tema escolhido:

- muda as cores do topo e do fundo da página;
- espalha a figura do tema no fundo;
- coloca a figura no confete;
- mostra o nome do tema no topo.

Para voltar ao visual padrão, escolha **Clássico**.

---

## Cartelas em PDF

1. Clique em **Cartelas em PDF**.
2. Preencha:
   - **Quantidade de cartelas:** de 1 a 1000;
   - **Série:** um número que identifica o lote (é preenchido sozinho, mas pode ser trocado);
   - **Título na cartela:** por exemplo, "Bingo da Família".
3. Clique em **Gerar PDF** e imprima o arquivo baixado.

Cada folha A4 tem **4 cartelas**. Cada cartela tem:

- o cabeçalho **B I N G O** colorido;
- 24 números e o centro **LIVRE**;
- o rodapé **Série 4821 · Cartela 001**.

> ⚠️ **Guarde o número da série.** As cartelas são calculadas a partir da série e do número da cartela, e é assim que o site confere o bingo depois.

---

## Conferir bingo

Abra a conferência pelo botão **BINGO!** (que também pausa o jogo e solta confete) ou por **Conferir bingo**, no topo.

**Aba "Cartela do PDF"**

1. Escolha a regra: **Linha, coluna ou diagonal** ou **Cartela cheia**.
2. Digite a **série** e o **número da cartela**, que estão no rodapé da cartela.
3. Clique em **Conferir**.

O site mostra a cartela com os números já sorteados marcados em verde e responde:

- ✅ **BINGO VÁLIDO!** — com confete, fanfarra e a linha vencedora destacada;
- ❌ **Alarme falso!** — com o som de trombone triste e o que ainda falta. Ex.: "na coluna N ainda faltam 31, 41".

**Aba "Digitar números"**

Use esta aba para cartelas que não foram geradas pelo site. Digite os números da linha que fechou (ou da cartela inteira), e o site diz se todos já foram sorteados.

Depois clique em **Continuar o jogo** para voltar ao sorteio.

---

## Atalhos de teclado

| Tecla | Ação |
|---|---|
| **Espaço** | Sortear o próximo número |
| **Esc** | Fechar a janela aberta |
| **Enter** (no campo do número da cartela) | Conferir |

---

## Dicas para usar no salão

- **TV ou projetor:** abra o site em tela cheia (**F11** no computador). As letras e os números foram pensados para serem lidos de longe.
- **Som:** ligue o computador numa caixa de som para o locutor e os efeitos.
- **Celular como controle:** quem sorteia pode ficar com o computador, e os jogadores acompanham na TV.
- **Antes da festa:** gere e imprima as cartelas com antecedência e anote a série.
- **Queda de energia ou recarga da página:** o jogo fica salvo no navegador e continua de onde parou.

---

## Personalizar

Tudo está em um único arquivo: [`index.html`](index.html).

### Trocar as frases dos números

Procure a lista `FRASES` no começo do `<script>`. Ela tem 75 frases, uma por número, na ordem de 1 a 75:

```js
const FRASES=["Começou o jogo!", "Patinho na lagoa", "Os três porquinhos", /* ... */ "Idade de Cristo", /* ... */];
```

As frases variam de cidade para cidade, então fique à vontade para usar os bordões da sua região.

### Trocar os desafios das bolas especiais

Edite as listas `OURO` (prêmios) e `MALUCA` (desafios).

### Trocar os comentários genéricos

Edite a lista `GENERIC`.

### Adicionar ou trocar temas

Cada tema da lista `THEMES` tem o formato `[figura, nome, categoria]`:

```js
["🎃", "Halloween", "Datas e festas"]
```

### Mudar as cores das letras

No começo do `<style>`, ajuste as variáveis `--B`, `--I`, `--N`, `--G` e `--O`. No `<script>`, ajuste também a lista `HEX`, que tem as mesmas cores.

---

## Rodar no seu computador

Não precisa de instalação nem de servidor:

1. Baixe o arquivo [`index.html`](index.html), ou clone o repositório:

   ```bash
   git clone https://github.com/trobozoi/globo-de-bingo.git
   ```

2. Dê dois cliques no `index.html` para abrir no navegador.

> A geração de PDF e as fontes precisam de internet, porque são carregadas de CDNs públicas.

---

## Publicar no GitHub Pages

O site está publicado em **https://trobozoi.github.io/globo-de-bingo/** usando o GitHub Pages. Para publicar uma cópia sua:

1. Faça um *fork* ou crie um repositório com o `index.html`.
2. Vá em **Settings → Pages**.
3. Em **Build and deployment**, escolha **Deploy from a branch**, a branch `main` e a pasta `/ (root)`.
4. Clique em **Save**. Em um ou dois minutos o site fica disponível em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

> No plano gratuito do GitHub, o GitHub Pages só funciona em repositórios **públicos**.

---

## Tecnologias

- **HTML, CSS e JavaScript puro**, tudo em um único arquivo, sem frameworks
- **SVG** para o globo e as 75 bolinhas animadas
- **Web Audio API** para todos os efeitos sonoros, sintetizados na hora
- **Web Speech API** (`speechSynthesis`) para o locutor em português do Brasil
- **Canvas** para o confete
- **[jsPDF](https://github.com/parallax/jsPDF)** para gerar as cartelas em PDF, carregado sob demanda pelo cdnjs
- **localStorage** para salvar o jogo, o tema e a voz escolhida
- **Google Fonts:** [Bungee](https://fonts.google.com/specimen/Bungee) e [Nunito](https://fonts.google.com/specimen/Nunito)

---

## Perguntas frequentes

**O sorteio é justo?**
Sim. Cada número é escolhido entre os que ainda estão no globo, usando o gerador aleatório criptográfico do navegador. As animações e o suspense são só efeito visual: o número já está definido quando o globo começa a girar.

**O locutor está com sotaque ou não fala nada.**
Escolha uma voz brasileira no seletor **Voz**. Se ele não aparecer, instale uma voz em Português (Brasil) no sistema; veja [Locutor](#locutor-voz-em-português-do-brasil). Confira também se o botão está em **Locutor: ligado**.

**Não sai som nenhum.**
Os navegadores só liberam o som depois do primeiro clique na página. Clique em **Sortear** e confira se **Efeitos sonoros** está ligado e se o volume do aparelho está alto.

**Recarreguei a página. Perdi o jogo?**
Não. O jogo fica salvo no navegador. Para zerar, use **Reiniciar**.

**Perdi o número da série das cartelas.**
A série aparece no rodapé de cada cartela impressa.

**Posso usar com bingo de 90 bolas?**
Esta versão é para o bingo americano de 75 bolas (B-I-N-G-O).

---

Feito com 🎉 para animar festas, quermesses e encontros de família.
