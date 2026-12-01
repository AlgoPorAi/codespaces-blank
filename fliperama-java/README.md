# Fliperama em Java (MeuApp v5.0)

## O que e
O fliperama e um projeto que fazemos desde o segundo trimestre 
do ano de 2026, comecamos nelo com o python e fomos passando 
para C, C++ e Java.

## Como compilar e rodar
javac Fliperama.java
java Fliperama

## Arquivos
- Fliperama.java: O codigo todo do fliperama, desde o nome do 
dono ate os jogos.
- jogadores.csv: O arquivo que guarda os jogadores, cada linha 
guarda o apelido e as partidas jogadas separadas por uma "," 
(apelido,partidas).

## C++ x Java: o que mudou
| O que | No fliperama.cpp (linha) | No Fliperama.java (linha) |
| --- | --- | --- |
| guardar um jogador | apelidos.push_back(novo) (linha 91) | jogadores.add(novo) (linha 115) |
| comparar apelidos | == (linha 115) | .equals(...) (linha 66) |
| a funcao que cadastra | void cadastrar(... &apelidos, ...) (linha 85) | static void cadastrar(ArrayList<Jogador> jogadores) (linha 105) |

## O que o Java deciciu por mim
Em C++ eu precisava, por exemplo utilizar & sempre antes dos 
apelidos e partidas, coisa que me java nao acontece mais

## Autoavaliacao
| Criterio | Conceito que espero | Onde se prova (arquivo e linha) |
| --- | --- | --- |
| 1. Estrutura, compilacao e Git | C | Fliperama.java linhas 1 a 6 |
| 2. Cadastro: fichas e lista | C | Fliperama.java linhas 62 a 71 e 105 a 131 |
| 3. Jogos e partidas | C | Fliperama.java linhas 133 a 219 |
| 4. Persistencia | C | Fliperama.java linhas 73 a 103 e jogadores.csv linhas 1 a 3 |
| 5. Documentacao e comparacao | C | README.md linhas 1 a 37 |