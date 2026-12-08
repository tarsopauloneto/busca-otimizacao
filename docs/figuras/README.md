# Gráficos dos experimentos

A Fig. 1 do relatório usa a [comparação integrada](../../resultados/comparacao_lrs_50d/20261207T031101Z). Para reproduzi-la e gerar os gráficos complementares, execute na raiz com Python 3.12 ou 3.13 e as dependências de visualização.

```powershell
python -m pip install -r requirements-graficos.txt
python gerar_graficos_comparacao_lrs.py --resultados resultados/comparacao_lrs_50d/20261207T031101Z --saida graficos/comparacao
python gerar_graficos.py --caixeiro resultados/elitismo/20261205T192011_747210Z --populacoes resultados/populacoes_50d/20261207T233136_801242Z --saida graficos/geneticos
```

Os geradores produzem PNG, SVG e manifestos de fontes. Os gráficos de populações isoladas podem ser gerados a partir da nova bateria. Os PNGs complementares de busca contínua e rainhas representam, respectivamente, as taxas de sucesso em [modas.csv](../../resultados/continua/20261206T135422_745552Z/modas.csv) e as descobertas acumuladas em [descobertas.csv](../../resultados/rainhas/20261206T142117_839586Z/descobertas.csv).
