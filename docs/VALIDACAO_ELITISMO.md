# Validação do elitismo

A [bateria do caixeiro](../resultados/elitismo/20261205T192011_747210Z) contém 20 execuções de piloto e 60 de comparação. O [protocolo](../resultados/elitismo/20261205T192011_747210Z/protocolo.json) registra as sementes, os parâmetros, o ambiente e o alvo definido no piloto. O [resumo](../resultados/elitismo/20261205T192011_747210Z/resumo.csv) consolida os resultados por número de elites.

Em cada `resultado.json`, a rota é uma permutação dos índices de 1 a 160. O ciclo completo tem 162 posições, incluindo a origem na saída e no retorno. Seu custo é a soma das 161 distâncias euclidianas consecutivas.

A população inicial consome 100 avaliações. Cada geração avalia 100 − Ne filhos, pois as Ne elites preservam seus custos. Com 10.000 avaliações disponíveis, cabem até 99 gerações sem elites e 101 com duas elites. Esse orçamento limita a busca antes do teto nominal de 200 gerações.

A moda considera apenas a primeira geração a atingir o [alvo experimental](DECISOES_EXPERIMENTAIS_JOAO.md) em cada sucesso. Com duas elites, todas as gerações de sucesso ocorreram uma vez. O campo `sem_repeticao` identifica esse caso.
