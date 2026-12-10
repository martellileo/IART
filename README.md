# Inteligência Artificial (IART)

Repositório com implementações em **Python** desenvolvidas para a disciplina de **Inteligência Artificial**, abordando algoritmos de busca clássica (cega e heurística) e sistemas baseados em regras de produção.

![Language](https://img.shields.io/badge/Language-Python-3776AB?logo=python&logoColor=white)
![Disciplina](https://img.shields.io/badge/Disciplina-Intelig%C3%AAncia%20Artificial-8A2BE2)

## Estrutura do Repositório

| Pasta | Arquivos | Conteúdo |
| :--- | :--- | :--- |
| `busca em largura e profundidade/` | `main.py` | Implementação de busca não informada: Busca em Largura (BFS) e Busca em Profundidade (DFS). |
| `busca astar e gulosa/` | `busca.py`, `dados.py`, `main.py` | Algoritmos de busca informada/heurística: `busca_gulosa` e `busca_aestrela` (A*). |
| `regras de producao/` | `main.py` | Sistema baseado em regras de produção com prioridades em ambiente de grade (herói, vilão e *buff*). |
| `consulta-p1/` | `busca_astar_gulosa.py`, `busca_dados.py`, `busca_largura_profundidade.py`, `heroi_vilao.py` | Scripts de revisão e consulta para a P1 reunindo algoritmos de busca e o cenário herói/vilão. |
| `p1-pratica/` | `busca_astar_gulosa.py`, `busca_dados.py`, `busca_largura_profundidade.py`, `carros.py` | Avaliação prática P1 com algoritmos de busca e simulação de dois agentes (`C1` e `C2`) em tabuleiro 10x10. |

## Tecnologias Utilizadas

- **Python 3** (biblioteca padrão: `random`, `os`, estruturas de dados nativas)

## Como Executar

```bash
git clone https://github.com/martellileo/IART.git
cd IART
```

Execute qualquer script com Python 3:

```bash
python "busca astar e gulosa/main.py"
python "busca em largura e profundidade/main.py"
python "regras de producao/main.py"
python "p1-pratica/carros.py"
```
