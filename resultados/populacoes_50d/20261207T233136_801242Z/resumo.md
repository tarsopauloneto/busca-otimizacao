# Comparação entre populações do genético real

Esta bateria compara tamanhos de população. A comparação com o LRS usa `executar_comparacao_lrs_50d.py`.

Protocolo: `e6d4a5cedfe2a283c2b64a106f5943323d5f448c58cb88cf38b677f18fc2fd3b`. Rodadas por população: 30.

| População | Objetivo mediano | Desvio-padrão | Avaliações médias | Tempo médio (s) | Pico médio Python (KiB) | Sucessos |
| --- | --- | --- | --- | --- | --- | --- |
| 30 | 317.233215 | 47.110811 | 9998.00 | 0.293209 | 105.53 | 0/30 |
| 50 | 271.968472 | 52.632443 | 9986.00 | 0.304093 | 172.57 | 0/30 |
| 100 | 260.850616 | 34.614441 | 9998.00 | 0.338991 | 340.07 | 0/30 |

Objetivo menor é melhor. Erro no objetivo coincide com o valor porque o ótimo de referência é zero.
Mesmos limites de avaliações, gerações, sementes, domínio e operadores; tamanhos de população diferentes.
Gerações completas podem deixar saldo de avaliações. A parada por tolerância, quando ativa, também pode reduzir o consumo.
Curvas começam no maior custo de inicialização e carregam o último valor conhecido; não interpolam melhorias futuras.
O histórico registra gerações completas. Uma curva constante até o orçamento após parada não significa que a busca continuou.
O pareamento usa a menor população como referência. Diferença negativa favorece o objetivo da população comparada.
Tempo e memória são medições distintas. Memória é o pico rastreado pelo Python sem histórico, não o consumo total do processo.
As diferenças são descritivas, sem teste de significância. Não declarar um tamanho universalmente melhor.
