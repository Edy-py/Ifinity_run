# Corrida da Boa Alimentação

Jogo 2D de corrida infinita em Python sobre hábitos alimentares. O jogador troca de faixa para coletar alimentos saudáveis e desviar dos ultraprocessados. Projeto acadêmico desenvolvido em três entregas (sprints).

## O que faz

- Pista com três faixas, vista de cima, em tela cheia e adaptada à resolução do monitor.
- Alimento saudável soma 1 ponto e reduz o peso em 0,5 kg, até o mínimo de 70 kg.
- Alimento ultraprocessado aumenta o peso em 2,5 kg. A partida começa em 75 kg e termina em 95 kg.
- A velocidade e a frequência dos itens aumentam com os pontos e com o tempo.
- Menu inicial, pausa, reinício e tela de fim de jogo.
- Partículas, textos flutuantes, tremor de tela e fundo em parallax.

## Controles

| Tecla | Ação |
|---|---|
| Seta esquerda ou A | Faixa da esquerda |
| Seta direita ou D | Faixa da direita |
| Espaço | Inicia, retoma da pausa ou reinicia após o fim de jogo |
| Enter | Inicia no menu |
| P | Pausa e retoma |
| R / M (na pausa) | Reinicia / volta ao menu |
| Esc | Fecha o jogo |

## Tecnologias

Python, pygame-ce, PyInstaller

## Como executar

Requer Python 3.10 ou superior.

```bash
git clone https://github.com/Edy-py/Ifinity_run.git
cd Ifinity_run
pip install -r requirements.txt
python src/main.py
```

No Windows também é possível abrir `dist/CorridaBoaAlimentacao/CorridaBoaAlimentacao.exe`, sem instalar Python. Mantenha a pasta `_internal` ao lado do executável.

Os sprites já estão no repositório. Para gerá-los de novo:

```bash
python gerar_assets.py
```

## Estrutura

| Arquivo ou pasta | Conteúdo |
|---|---|
| `src/main.py` | Laço principal e desenho da pista |
| `src/config.py` | Constantes do jogo e cálculo do layout |
| `src/game_state.py` | Estados, peso, pontuação e dificuldade |
| `src/entities/` | Jogador, itens e geração de itens com colisão |
| `src/ui/` | Menu, painel de informações e efeitos visuais |
| `gerar_assets.py` | Geração dos sprites por código |
| `assets/images/` | Sprites do jogador e dos alimentos |
| `dist/` | Versão compilada para Windows |

## Limitações

- O jogo não tem som.
- A pontuação não é salva entre partidas.

## Autor

**Edílson Alves da Silva**, Ciência da Computação, Universidade Federal de Catalão (UFCAT).
