## Aquecimento A

Através dos experimentos, o tamanho de janela que obteve maior pontução foi a janela 12 com 12.88. Este resultado foi obtido após testar 43 tamanhos de janelas diferentes variando de 1 até 500. Geralmente, quanto maior o
tamanho da janela, maior a taxa de transferência, mas maior o atraso. A taxa de transferência média
se manteve por volta de 5 entre as janelas de 85 a 500 como podem ver nos gráficos abaixo.
r
![](https://github.com/lampier/INFO-7015---TP2/blob/master/TP2/A.png)

![](https://github.com/lampier/INFO-7015---TP2/blob/master/TP2/a2.png)

## Aquecimento B

Foi escolhido adicionar 1 à janela para cada RTT que é mais agressivo do que o controle de congestionamento TCP tradicional (que adiciona 1 à janela para cada Janela ACK ou 1 / cwnd para cada RTT). Em média, essa estratégia funcionou melhor do que o ajuste do tamanho da janela, no entanto, a melhor pontuação de AIMD foi pior do que o melhor pontuação quando ajustado o tamanho da janela.

O valor de timout foi definido como uma constante. Nos testes foram utilizados 1000 e 100 como timeout. Houve um aumento significativo no desempenho com o menor tempo limite. Utilizando um timeout de 1000 a pontuação foi de 1,09, em comparação utilizando 100, foi obtido 8,32.

## Exercício 3

Não consegui melhorar muito os resultados em tempo. O melhor resultado obtido mudando algumas configurações de RTT:

http://cs344g.keithw.org/report/?lampiaofinal-1541123289-laobaivu

Average capacity: 5.04 Mbits/s
Average throughput: 4.42 Mbits/s (87.6% utilization)
95th percentile per-packet queueing delay: 87 ms
95th percentile signal delay: 179 ms
Score: 24.69


