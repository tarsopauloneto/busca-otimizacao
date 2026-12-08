# Busca e otimização meta-heurística em problemas contínuos e combinatórios

Paulo de Tarso Neto · RA 2410522<br>
João Victor Martins Cid · RA 2410447<br>
Ciência da Computação, Universidade de Fortaleza, Fortaleza, Brasil<br>
Inteligência Artificial · AV3 · Prof. Paulo Cirillo Souza Barbosa · 2026

**Resumo** — Comparamos três métodos de busca em seis funções contínuas e avaliamos a têmpera simulada e os algoritmos genéticos em problemas de diferentes dimensões. A têmpera encontrou as 92 soluções das oito rainhas em 427 tentativas. No caixeiro-viajante, 22 de 30 rodadas sem elitismo atingiram o custo aceitável, contra 13 com duas elites. Na minimização em 50 dimensões, uma população de 50 indivíduos conciliou qualidade e custo computacional.

**Palavras-chave** — Busca aleatória, têmpera simulada, algoritmos genéticos, otimização combinatória.

## I. Introdução

Investigamos como a vizinhança, o elitismo e o tamanho da população afetam a qualidade e o custo da busca nos problemas da AV3 [1]. Implementamos em Python os métodos da disciplina [2] e publicamos o código e os dados em [3].

Paulo implementou as funções contínuas, o HC, o LRS, o GRS e a têmpera simulada das oito rainhas, e validou o LRS em 50 dimensões. João implementou os algoritmos genéticos do caixeiro e de 50 dimensões e conduziu as comparações de elitismo, tamanho populacional e desempenho frente ao LRS.

## II. Metodologia

### A. Busca contínua

A Tabela I identifica as funções na ordem do enunciado. Em F2, o expoente do segundo termo é −[(x₁ − 1,7)² + (x₂ − 1,7)²], coerente com o gráfico. Em F3, a soma 20 + e fica fora da exponencial. Para as funções de maximização, estimamos as referências por refinamento numérico independente [3].

**Tabela I. Problemas, domínios e valores de referência**

| Função | Domínio | Meta | Referência |
| --- | --- | --- | --- |
| F1 Quadrática | [−100, 100]² | mín. | 0 |
| F2 Exponenciais | [−2, 4] × [−2, 5] | máx. | 2,003117 |
| F3 Ackley | [−8, 8]² | mín. | 0 |
| F4 Rastrigin | [−5,12; 5,12]² | mín. | 0 |
| F5 Cosseno e exp. | [−10, 10]² | máx. | 2,000450 |
| F6 Oscilatória | [−1, 3]² | máx. | 6,252410 |

O Hill Climbing (HC) parte dos limites inferiores e aceita a primeira melhora entre até dez vizinhos por iteração. Cada coordenada varia no máximo ε dentro do domínio. A busca aleatória local (LRS) parte de um ponto uniforme e soma ruído gaussiano independente de desvio padrão σ, limitando cada coordenada à caixa. A busca aleatória global (GRS) sorteia cada ponto uniformemente em todo o domínio. Embora o enunciado mencione σ para o GRS, o algoritmo 4 da aula [2] usa apenas os limites da caixa.

Executamos 100 rodadas por configuração, com sementes de 42 a 141. O limite foi de 1.000 iterações ou 200 sem melhora. Usamos ε = σ = 0,1 na base. Testamos separadamente 0,01, 0,025, 0,05, 0,1, 0,2 e 0,4 para ambos e ainda 0,8 para σ. Contamos como sucesso um erro absoluto de até 0,0001 no objetivo, antes do arredondamento.

### B. Oito rainhas

Cada posição do vetor indica a linha da rainha em uma coluna. Maximizamos 28 − h, em que h conta os pares em conflito por linha ou diagonal. A têmpera simulada muda a linha de uma rainha por vez, aceita melhoras e empates e admite uma piora Δ < 0 com probabilidade exp(Δ/T). A temperatura começa em 2 e é multiplicada por 0,995 a cada iteração.

Cada tentativa termina com aptidão 28 ou após 2.000 iterações. Reiniciamos a busca com sementes consecutivas a partir de 42 até obter 92 vetores distintos. Uma enumeração independente confirmou o conjunto ao final.

### C. Caixeiro-viajante tridimensional

Minimizamos a distância euclidiana total de uma rota 3D que parte da origem, visita 40 destinos por região (160 ao todo) uma vez e retorna à origem. O algoritmo genético (AG) usa 100 permutações aleatórias, torneio de três e recombinação com dois cortes. Cada filho preserva um trecho de um pai e recebe os demais destinos na ordem do outro. A mutação troca dois destinos com probabilidade de 1% por filho.

Como o ótimo da instância é desconhecido, adotamos um limiar empírico em substituição ao critério de erro em relação ao ótimo [2]. A mediana dos custos finais de 20 pilotos, dez por configuração com sementes de 10000 a 10009, fixou o alvo em 6.832,091434. Comparamos zero e duas elites nas sementes de 42 a 71. A execução para ao atingir o alvo, completar 200 gerações ou esgotar o saldo para uma geração dentro de 10.000 avaliações.

### D. Comparação em 50 dimensões

Minimizamos a função (1) em [−5,12; 5,12]⁵⁰. Cada parcela é não negativa e o vetor nulo atinge o mínimo zero.

**f(x) = ∑ᵢ₌₁⁵⁰ [xᵢ² + 10(1 − cos(πxᵢ))].   (1)**

Comparamos LRS (σ = 0,1) e AG real com 30, 50 e 100 indivíduos. O AG usa torneio de três, duas elites e cruzamento binário simulado (SBX) com η = 1. Em 1% dos filhos, a mutação gaussiana perturba todas as coordenadas com desvio padrão 0,1024. Valores fora da caixa são ajustados à fronteira.

Cada método recebeu as mesmas 30 sementes (42 a 71) e até 10.000 avaliações, incluindo a inicialização. O AG só executa gerações completas. Em Linux com Python 3.12.16, medimos o tempo com histórico e o pico de memória Python com tracemalloc em repetição sem histórico.

Na validação integrada, os 112 testes automatizados passaram, assim como as execuções curtas dos quatro blocos pelo terminal.

## III. Resultados

### A. Funções contínuas

A Tabela II apresenta as modas das 1.800 rodadas-base após arredondamento a quatro casas. A frequência entre parênteses vale para cada valor empatado. O traço indica que todos os resultados ocorreram uma única vez.

**Tabela II. Modas do valor final em 100 rodadas por método**

| Função | HC | LRS | GRS |
| --- | --- | --- | --- |
| F1 | — | 0,0000 (9) | — |
| F2 | 1,0064 (100) | 1,0064 (29) | 1,9205, 1,9804 e 1,9947 (2) |
| F3 | 15,9590 (53) | 7,1813, 10,6458, 12,6330 e 13,5977 (2) | — |
| F4 | 49,7478 (14) | 16,9529 e 24,8739 (2) | — |
| F5 | 1,4370 (96) | 0,5316 (35) | — |
| F6 | 1,0000 (100) | 1,7725, 2,2561, 2,2594, 2,2715, 2,2717, 2,6268, 3,7523 e 3,7698 (2) | — |

Na base, só o LRS atingiu a tolerância, com 13 sucessos em F1, 32 em F2 e oito em F5. Em F2, o HC convergiu nas 100 rodadas para o mesmo valor arredondado, próximo do pico local de menor altura. A moda, portanto, pode representar um ótimo local.

Nas 3.600 rodadas de HC e 4.200 de LRS da varredura, identificamos o menor parâmetro testado com pelo menos um sucesso. O HC só atingiu a meta em F1, com ε = 0,4 em 74 de 100 rodadas. Com σ = 0,01, o LRS obteve 1, 54, 10 e 1 sucessos em F1, F2, F5 e F6, respectivamente, em 100 rodadas por função. Nenhum valor testado atingiu a tolerância em F3 ou F4.

### B. Custo da busca pelas oito rainhas

Das 427 tentativas, 92 produziram soluções novas, 300 repetiram soluções e 35 terminaram sem atingir a aptidão máxima. A busca consumiu 350.979 iterações e 351.406 avaliações em 0,459 s no Windows 11 com Python 3.15.0. As primeiras 46 soluções apareceram em 65 tentativas. As 46 restantes exigiram outras 362.

### C. Efeito do elitismo na rota

A Tabela III resume as 60 rodadas do caixeiro. Sem elitismo, as modas da primeira geração a atingir o alvo foram 65, 75, 89 e 95, com duas ocorrências cada. Com duas elites, as 13 gerações de sucesso foram distintas. As outras 25 rodadas esgotaram o orçamento.

**Tabela III. Desempenho do caixeiro por número de elites**

| Medida | Sem elites | Duas elites |
| --- | --- | --- |
| Sucessos | 22/30 (73,3%) | 13/30 (43,3%) |
| Custo mediano na parada | 6.818,67 | 6.889,82 |
| Melhor custo | 6.700,01 | 6.779,38 |
| Avaliações médias | 8.690,00 | 8.848,13 |
| Tempo médio por rodada (s) | 0,4191 | 0,4188 |

A melhor rota ocorreu sem elites, com a semente 43. Nesse protocolo, preservar duas elites reduziu a taxa de sucesso em 30 pontos percentuais. A parada antecipada altera o esforço efetivo por rodada. Os custos descrevem a qualidade no instante da parada e o limiar mede o desempenho frente ao piloto. Os tempos médios de busca no Windows 11 com Python 3.15.2 foram próximos nas duas configurações.

### D. Qualidade e custo em 50 dimensões

Nas 120 rodadas da Tabela IV, nenhum método atingiu a tolerância de 10⁻⁶. O AG obteve menor valor que o LRS em 26 dos 30 pares de sementes com N = 30 e em todos os pares com N = 50 e N = 100. A Fig. 1 mostra que a mediana do AG passou a ser menor que a do LRS perto de 2.800 avaliações para N = 30 e 50, e de 4.800 para N = 100.

**Tabela IV. Qualidade final e custo médio por rodada**

| Método | Mediana | Desvio padrão | Tempo (s) | Pico (KiB) |
| --- | --- | --- | --- | --- |
| LRS | 405,56 | 35,81 | 0,259 | 8,54 |
| AG 30 | 317,23 | 47,11 | 0,343 | 106,03 |
| AG 50 | 271,97 | 52,63 | 0,359 | 173,05 |
| AG 100 | 260,85 | 34,61 | 0,397 | 340,53 |

![Fig. 1. Mediana do melhor valor por avaliação. As faixas representam os quartis de 25% a 75% entre as rodadas.](figuras/lrs_50d_convergencia.png)

Com 50 indivíduos, o AG reduziu a mediana do objetivo em 32,94% frente ao LRS. Para isso, usou em média 173,05 KiB de memória rastreada, contra 8,54 KiB do LRS. A maior população também obteve a menor dispersão, enquanto N = 50 produziu o melhor valor individual (155,83).

## IV. Conclusões

O LRS atingiu a tolerância em quatro das seis funções na varredura. Nas oito rainhas, a segunda metade das soluções exigiu mais de cinco vezes o esforço da primeira em tentativas. No caixeiro, a maior taxa de sucesso ocorreu sem elites.

Em 50 dimensões, recomendamos 50 indivíduos para equilibrar custo e qualidade. Frente a 100 indivíduos, a mediana foi 4,26% maior, com redução de 9,71% no tempo médio e de 49,18% no pico médio de memória. A população de 100 é preferível quando a prioridade é a menor mediana. O LRS teve o menor custo de tempo e memória.

## Referências

[1] P. C. S. Barbosa, “Trabalho AV3 — Busca/Otimização Meta-heurística”, Universidade de Fortaleza, 2026.

[2] P. C. S. Barbosa, “Inteligência Artificial Computacional”, Universidade de Fortaleza, slides 40–41 e 76–77, 2025.

[3] P. de Tarso Neto e J. V. M. Cid, “Busca e otimização”, código e dados experimentais, 2026. https://github.com/tarsopauloneto/busca-otimizacao
