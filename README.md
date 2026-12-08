# Busca e otimização meta-heurística

AV3 de Inteligência Artificial, Ciência da Computação, Universidade de Fortaleza.

- **Paulo de Tarso Neto (RA 2410522)** implementou as funções contínuas, HC, LRS, GRS e a têmpera simulada, e validou o LRS em 50 dimensões.
- **João Victor Martins Cid (RA 2410447)** implementou os genéticos do caixeiro e de 50 dimensões e executou as comparações de elitismo, população e LRS.

[Relatório em PDF](docs/Relatorio_Final_AV3.pdf) · [Word](docs/Relatorio_Final_AV3.docx) · [Markdown](docs/RELATORIO_FINAL_AV3.md) · [Repositório integrado](https://github.com/tarsopauloneto/busca-otimizacao)

Para editar no [modelo IEEE Conference](https://www.overleaf.com/latex/templates/ieee-conference-template/grfzhhncsfqn), use a [fonte LaTeX](docs/Relatorio_Final_AV3.tex) como documento principal e mantenha a [figura de convergência](docs/figuras/lrs_50d_convergencia.png) na subpasta `figuras/`. O PDF versionado foi exportado da versão Word em duas colunas.

## Executar

Use Python 3.12 ou superior na raiz do projeto. Os algoritmos e os testes usam a biblioteca padrão. No Windows, prefira um caminho curto para as saídas das baterias com subpastas por semente. Todos os executores aceitam `--help` e `--saida`.

Para conferir a instalação e fazer uma execução curta de cada bloco, use os comandos abaixo. No Windows, `py` também pode ser usado no lugar de `python`.

```powershell
python -m unittest discover -s tests
python -m busca_otimizacao.experimentos_continua --rodadas 2 --max-iteracoes 25
python -m busca_otimizacao.experimentos_rainhas --max-tentativas 12
python executar_caixeiro.py --otimizar --populacao 30 --geracoes 50 --torneio 3 --elites 2 --semente 42
python executar_comparacao_lrs_50d.py --sementes 42 43 --orcamento 500
```

## Reproduzir os experimentos

Cada comando cria uma pasta datada em `resultados/`. A execução completa, especialmente com medição de memória, pode levar vários minutos. As sementes permitem conferir as soluções. Os tempos e picos de memória dependem do ambiente.

| Experimento | Comando | Dados de referência |
| --- | --- | --- |
| HC, LRS e GRS | `python -m busca_otimizacao.experimentos_continua` | [Base e varreduras](resultados/continua/20261206T135422_745552Z) |
| Oito rainhas | `python -m busca_otimizacao.experimentos_rainhas` | [Tentativas e descobertas](resultados/rainhas/20261206T142117_839586Z) |
| Caixeiro 3D | `python executar_experimentos_caixeiro.py` | [Piloto e elitismo](resultados/elitismo/20261205T192011_747210Z) |
| LRS e genético real | `python executar_comparacao_lrs_50d.py` | [Comparação usada no relatório](resultados/comparacao_lrs_50d/20261207T031101Z) |
| Genético real isolado | `python executar_experimentos_50d.py --medir-memoria` | [Reexecução das 90 rodadas](resultados/populacoes_50d/20261207T233136_801242Z) |

O arquivo [CaixeiroGruposGA.csv](dados/CaixeiroGruposGA.csv) contém a origem e os 160 destinos. Para conferir a entrada, execute `python executar_caixeiro.py`. Para uma única rodada do genético real, execute `python executar_genetico_real.py`. A [validação individual do LRS](resultados/lrs_50d/20261206T192616_320761Z) usa a semente 42.

Consulte as [referências das seis funções](docs/FUNCOES_CONTINUAS.md), as [decisões experimentais de João](docs/DECISOES_EXPERIMENTAIS_JOAO.md), a [validação do elitismo](docs/VALIDACAO_ELITISMO.md) e os [comandos de geração de gráficos](docs/figuras/README.md).
