# Damas

Jogo de damas para duas pessoas no mesmo computador, feito em Java Swing. O
tabuleiro destaca movimentos válidos, capturas obrigatórias e sequências de
captura; também promove peças a damas e mantém o placar das partidas na sessão.

## Requisitos

- JDK 17 ou mais recente;
- Windows, macOS ou Linux com ambiente gráfico;
- não há bibliotecas externas.

## Executar no Windows

Na pasta deste projeto, abra um terminal e rode:

```powershell
./run.bat
```

O script compila as fontes em `build/classes` e inicia o jogo. Para compilar e
executar manualmente:

```sh
javac -encoding UTF-8 -d build/classes src/Damas.java src/controller/*.java src/model/*.java src/utils/*.java src/view/*.java
java -cp build/classes Damas
```

Execute a partir da raiz do projeto para que os efeitos sonoros em `sounds/`
sejam encontrados. Se o áudio não estiver disponível, a partida continua
jogável.

## Regras e controles

Selecione uma peça do jogador da vez e, em seguida, uma casa destacada. As
capturas são obrigatórias; o destaque amarelo mostra quais peças podem capturar.
Durante uma sequência, continue movendo a mesma peça. A promoção, o fim de
partida e o placar são tratados pelo controlador. A implementação usa damas de
movimento longo para as peças promovidas e encerra por empate após vinte lances
de dama sem captura ou movimento de peão.

## Estrutura

- `src/model`: tabuleiro e movimento;
- `src/controller`: turnos, capturas e regras;
- `src/view`: tabuleiro Swing e áudio;
- `docs/uml`: diagramas de classes e casos de uso.

O estado do placar existe apenas enquanto o programa está aberto. O jogo é
local; não há partidas em rede nem persistência de partidas.
