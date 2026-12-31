![Jeanne d'Arc em português do Brasil](imagens/topo.png)

*Jeanne d'Arc* de PSP, com textos, legendas e menus em português do Brasil. Agora também com os vídeos dublados.

**Tradução por [@GuhClemente](https://youtube.com/@GuhClemente)**

**Discord:** [Guh and Friends](https://discord.gg/rUDHaXDTPD), para falar das traduções, e [Karamelo Emu](https://discord.gg/tXKCvvybWq), para o emulador.

## Baixar

São três patches. **Escolha um só.**

| Patch | Vozes | Sua cópia | Download | Tamanho |
|---|---|---|---|---|
| **Dublado** | Português nos vídeos, inglês no resto | Americana (USA) | [Jeanne_dArc_PTBR_Dublado.zip](https://github.com/GuhClemente/Jeanne-dArc-PSP-PTBR/releases/latest/download/Jeanne_dArc_PTBR_Dublado.zip) | 321 MB |
| **Traduzido (USA)** | Inglês | Americana (USA) | [Jeanne_dArc_PTBR_USA.zip](https://github.com/GuhClemente/Jeanne-dArc-PSP-PTBR/releases/latest/download/Jeanne_dArc_PTBR_USA.zip) | 254 MB |
| **Traduzido (UNDUB)** | Japonês | UNDUB | [Jeanne_dArc_PTBR_UNDUB.zip](https://github.com/GuhClemente/Jeanne-dArc-PSP-PTBR/releases/latest/download/Jeanne_dArc_PTBR_UNDUB.zip) | 276 MB |

Os textos e as legendas estão em português nos três. O dublado já inclui a tradução.

[Ver todas as versões](https://github.com/GuhClemente/Jeanne-dArc-PSP-PTBR/releases)

> **O jogo não vem junto.** Você precisa da sua própria cópia: jogo de **PSP**, versão **americana (USA)**, `UCUS-98700`, ou **UNDUB**. [Veja como saber qual é a sua](#como-instalar). Guarde o seu original.

| ![](imagens/tela1.png) | ![](imagens/tela2.png) | ![](imagens/tela3.png) |
|---|---|---|

## O que foi feito

- Diálogos da história
- Legendas dos vídeos, com o tempo certo para cada versão
- Menus, itens e habilidades
- Comandos de batalha e cartões de ajuda
- Placas das fases e nomes no mapa-múndi
- No patch dublado, os 22 vídeos com fala, da abertura ao final

No dublado, as falas fora dos vídeos (durante as fases e nas cenas com os bonecos do jogo) continuam com a voz em inglês e o texto em português.

## Como instalar

### 1. Descubra qual é a sua ISO

| Sua ISO | Patches que servem | Tamanho exato |
|---|---|---|
| **Americana (USA)**, vozes em inglês | Dublado **ou** Traduzido (USA) | 1.247.412.224 bytes |
| **UNDUB**, vozes em japonês | Traduzido (UNDUB) | 1.247.401.984 bytes |

A europeia e a japonesa não servem. A UNDUB é a americana com as vozes trocadas, então o número de série é o mesmo nas duas; quem diz qual é a sua é o código do passo 2.

O patch da americana não funciona na UNDUB, e o da UNDUB não funciona na americana.

### 2. Confira se é a cópia certa

Cada arquivo tem um código próprio, como uma impressão digital. Se o código da sua ISO for igual ao da tabela, o patch vai funcionar.

| Sua ISO, antes do patch | MD5 | SHA-1 |
|---|---|---|
| Americana (USA) | `306f1eb4c983a555f3b548ad7c09386e` | `87b0e5fdbadaa0741adf5a5007d25d51639e6f9e` |
| UNDUB | `414b01ab1efd43c43399b3ce00b102e1` | `595179982015c5cd0a6b0c386bb51ef48724a5d9` |

Para ver o código no Windows:

1. Clique na ISO com o botão direito, segurando **Shift**, e escolha **Copiar como caminho**.
2. Abra o **PowerShell** pelo menu Iniciar.
3. Digite o comando abaixo, trocando o texto entre aspas pelo caminho que você copiou, e aperte Enter:

```powershell
Get-FileHash -Algorithm MD5 -LiteralPath "C:\Jogos\Jeanne.iso"
```

Espere alguns segundos e compare com a tabela. Letras maiúsculas ou minúsculas não fazem diferença. Para ver o SHA-1, troque `MD5` por `SHA1`. Basta conferir um dos dois.

### 3. Aplique o patch

1. Extraia o zip e faça uma cópia da sua ISO.
2. Abra o [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher/releases).
3. Em **Original file**, escolha a cópia. Em **XDelta patch**, escolha o patch certo.
4. Clique em **Apply patch**.

### 4. Confira o resultado (opcional)

| Patch aplicado | MD5 da ISO pronta | SHA-1 da ISO pronta |
|---|---|---|
| `Jeanne d'Arc PT-BR Dublado (USA).xdelta` | `6b13e004234fb5e524b07ddb88866041` | `932775e3bdfab7cc959dd2f0f4a12d706abbf19c` |
| `Jeanne d'Arc PT-BR (USA).xdelta` | `745974c7ded594506c84dca46c793ae3` | `69361445e9dcd5c3eaaffd231e9e39e9e5caab80` |
| `Jeanne d'Arc PT-BR (UNDUB).xdelta` | `bda79160532f444cb5d46961d3ba3482` | `a3009c2eadaabf05815cbc8deffecc40e9d2dcb4` |

### 5. Jogue

- **No PPSSPP:** clique em **Carregar** e escolha a ISO pronta.
- **No PSP com firmware desbloqueado:** copie a ISO pronta para a pasta `ISO` do cartão de memória. Ainda não testamos no aparelho de verdade.

## Deu errado?

| O que aconteceu | O que fazer |
|---|---|
| O código da sua ISO não bate | É outra versão do jogo, outra UNDUB ou uma cópia já modificada. Use uma cópia com o código da tabela. |
| Seu jogo está em `.chd` ou `.cso` | O patch só funciona em `.iso`. Converta de volta para ISO e confira o código. |
| Seu jogo está em `.zip`, `.rar` ou `.7z` | Extraia primeiro. O patch é aplicado na ISO que está dentro. |
| O Delta Patcher deu erro | Quase sempre é a ISO errada ou o patch da outra versão. Volte ao passo 1. |
| A ISO já tem uma tradução | Comece de novo, a partir da ISO original. |

## Já usa a tradução?

**Já usa a tradução e quer a dublada?** Comece de novo, a partir da ISO original. Não aplique um patch por cima do outro.

**Já usa a versão 2.0?** Ela funciona normalmente. A 2.1 só corrige o nome da Jeanne em uma legenda.

**Usa uma versão mais antiga que a 2.0?** Troque, partindo da ISO original.

## O que já foi testado

- **No emulador PPSSPP:** as cenas das 57 fases principais abriram nas duas versões, antes e depois das batalhas, sem travar por causa da tradução.
- **Final do jogo:** rodou inteiro na versão americana, da última batalha até depois dos créditos.
- **Corrigido:** o travamento na cena da Liane com o rei Carlos.
- **Vídeos:** todos vão do começo ao fim, com a mesma duração dos originais.
- **Dublagem:** a imagem e a duração dos 22 vídeos são iguais às originais. Dentro do jogo, só parte deles foi vista até agora.
- **Falta:** jogar tudo num PSP de verdade. As batalhas foram puladas no teste.

Encontrou um erro? [Conte aqui](https://github.com/GuhClemente/Jeanne-dArc-PSP-PTBR/issues), de preferência com uma foto da tela.

## Aprenda a traduzir

Este projeto ainda não tem tutorial. Para começar, veja o [curso grátis do Alisia Dragoon](https://github.com/GuhClemente/Alisia-Dragoon-MegaDrive-PTBR), com cinco aulas e os scripts.

## Outros jogos

Todas as traduções estão na [central de jogos em português](https://github.com/GuhClemente/Traducoes-PTBR).

## Créditos e avisos

- Tradução: [@GuhClemente](https://youtube.com/@GuhClemente)
- As vozes em português foram feitas com inteligência artificial.
- Obrigado a quem jogou, avisou das falhas e mandou sugestões: **@KauanPaulo-bf1nu**, **@SpaceZoomm**, **@jfcaroca1**, **@brunoschillinger2631**, **@PeterP3rfeito**, **@educhf** e **@rafaelssilva5853**.
- **Agradecimento especial** à Faith, do canal [**Chibi Quest**](https://www.youtube.com/@ChibiQuest). Ela tem um excelente canal sobre RPG, com histórias das franquias, curiosidades, entrevistas e lives, e ajuda a divulgar projetos como o nosso. Vale muito a pena conhecer e se inscrever!
- **Esquecemos de alguém?** Se você ajudou e seu nome não está aqui, fale com a gente no [Discord](https://discord.gg/rUDHaXDTPD) ou [por aqui](https://github.com/GuhClemente/Jeanne-dArc-PSP-PTBR/issues), que colocamos o seu crédito.
- Projeto de fã, grátis e sem fins comerciais. *Jeanne d'Arc*, suas imagens, músicas e marcas pertencem aos seus respectivos donos, que não têm ligação com este trabalho.

Do mesmo autor: [Karamelo Emulador](https://karamelo-emu.com), grátis.
