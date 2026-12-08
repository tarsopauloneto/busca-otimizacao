# Decisões experimentais de João

## Custo aceitável do caixeiro

A regra de parada da aula usa a distância ao ótimo e uma tolerância. Para a instância fornecida, o ótimo é desconhecido. A dupla definiu um alvo empírico antes da comparação, usando a mediana de 20 custos finais do piloto, com 10 rodadas por configuração de elitismo e sementes de 10000 a 10009.

O [protocolo](../resultados/elitismo/20261205T192011_747210Z/protocolo.json) fixa o alvo em 6832,091434250673. Uma rodada tem sucesso quando o melhor custo é menor ou igual a esse limiar. As sementes de 42 a 71 ficaram reservadas à comparação. A taxa de sucesso mede o desempenho diante do piloto. A distância ao ótimo permanece desconhecida.

## Função de 50 variáveis

A dupla escolheu o intervalo de −5,12 a 5,12 para cada coordenada, pois o enunciado deixa o domínio em aberto. A função usa cos(πx), enquanto F4 usa cos(2πx). Cada parcela x² + 10(1 − cos(πx)) é não negativa e o vetor nulo atinge zero.

O [experimento integrado](../resultados/comparacao_lrs_50d/20261207T031101Z) mede o LRS e as três populações no mesmo ambiente. A [bateria isolada](../resultados/populacoes_50d/20261207T233136_801242Z) repete as 90 rodadas genéticas no Windows com Python 3.15.0. A comparação de tempo e memória do relatório usa exclusivamente a bateria integrada.
