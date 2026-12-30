# Geração Procedural de Dungeons 2D (`GeradorDungeon2D`)

> Scripts e cenas modulares para **geração procedural de dungeons 2D** na **Godot Engine**, combinando **Fast Poisson Disk Sampling** para distribuição de salas e o **algoritmo de Prim** para conexão de corredores.

**Versão do Godot:** Godot 4.8 (`Mobile`)

![Dungeon 2D gerada proceduralmente](docs/media/dungeon.png)

## Algoritmos utilizados

- **Geração de salas:** [Fast Poisson Disk Sampling](https://www.cs.ubc.ca/~rbridson/docs/bridson-siggraph07-poissondisk.pdf) ([`Cenas/GeradorSalas/Poisson/`](Cenas/GeradorSalas/Poisson/), [`Script/GeradorSalas/Poisson/`](Script/GeradorSalas/Poisson/))
- **Geração de corredores:** Algoritmo de **Prim** (árvore geradora mínima) ([`Cenas/GeradorDeCorredor/Primm/`](Cenas/GeradorDeCorredor/Primm/), [`Script/GeradorDeCorredor/Prim/`](Script/GeradorDeCorredor/Prim/))
- **Arquitetura extensível:** as classes base [`GeradorSala.gd`](Script/GeradorSalas/GeradorSala.gd) e [`GeradorDeCorredor.gd`](Script/GeradorDeCorredor/GeradorDeCorredor.gd) permitem plugar outras estratégias de geração de salas e corredores no [`GeradorDungeon2D`](Cenas/Dungeons/GeradorDungeon2D/).

## Estrutura principal

- [`Cenas/Dungeons/GeradorDungeon2D/`](Cenas/Dungeons/GeradorDungeon2D/) e [`Script/Dungeons/`](Script/Dungeons/) — nó principal de geração de dungeons, salas e cache
- [`Cenas/GeradorSalas/`](Cenas/GeradorSalas/) e [`Script/GeradorSalas/`](Script/GeradorSalas/) — geradores de salas (Poisson)
- [`Cenas/GeradorDeCorredor/`](Cenas/GeradorDeCorredor/) e [`Script/GeradorDeCorredor/`](Script/GeradorDeCorredor/) — geradores de corredores (Prim)
- [`Teste/GeradorDungeon2D/GeradorDungeon2DTest.tscn`](Teste/GeradorDungeon2D/GeradorDungeon2DTest.tscn) — cena principal de demonstração com câmera livre ([`FreeCam.tscn`](Teste/FreeCam/FreeCam.tscn))
- [`Teste/Sala/Dungeon1.tscn`](Teste/Sala/Dungeon1.tscn) e [`Teste/Corredor/Dungeon2.tscn`](Teste/Corredor/Dungeon2.tscn) — cenas de teste isoladas
- [`Assets/`](Assets/) — tileset [Tiny Dungeon (Kenney)](https://kenney.nl/assets/tiny-dungeon)

## Controles (Cena de teste)

| Tecla | Ação |
|---|---|
| `W` `A` `S` `D` ou Setas | Mover câmera livre (`FreeCam`) |

## Como executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/GuaraProductions/geracaoprocedural2d.git
   ```
2. Abra o **Godot 4.8**, clique em **Importar** e selecione o arquivo [`project.godot`](project.godot).
3. Abra [`Teste/GeradorDungeon2D/GeradorDungeon2DTest.tscn`](Teste/GeradorDungeon2D/GeradorDungeon2DTest.tscn) e pressione `F6` para gerar e explorar uma dungeon.

## Créditos e Licença

- Arte: [Tiny Dungeon — Kenney](https://kenney.nl/assets/tiny-dungeon) (CC0).
- Código: consulte o arquivo [LICENSE](LICENSE) para mais detalhes.
