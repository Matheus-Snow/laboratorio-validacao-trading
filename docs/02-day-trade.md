# Day trade — o que os testes mostraram

Resumo honesto: **nenhum setup de day trade testado mostrou edge
comprovado.** Custos e ruído intradiário comem a maioria das ideias
antes que qualquer vantagem apareça.

## ORB — rompimento da faixa de abertura

Setup clássico: faixa dos primeiros 15 minutos, entrada no
rompimento, stop no meio da faixa, alvos de 1R e 2R, só comprado,
máximo de 3 operações/dia, risco de 1%.

- **EUA, 10 large caps, 2 anos (barras de 1h):** 1.017 operações,
  acerto de 47,8%, R médio −0,002 (IC 95% de −0,044 a +0,041),
  −1,54% no período, drawdown de 19,1%. Com custo de US$ 0,02/ação,
  o resultado piora para cerca de −10%. O sinal troca conforme o
  alvo (1R positivo, 2R negativo): é ruído em torno de zero.
- **EUA, 60 dias exatos (5min):** 164 operações, acerto de 36,6%,
  R médio −0,142, −22,84%. Com filtro diário de scanner: 60
  operações, R médio −0,177. O filtro não cria edge.
- **B3, 10 large caps, 60 pregões:** 170 operações, acerto de 33,5%,
  R médio −0,123, −20,83% sem custos. Com a taxa oficial de day
  trade da B3 (0,0230%/lado): **−32,15%**, drawdown de 49,9%.
  A primeira versão do teste usava taxa 4,6x menor que a oficial —
  corrigir a taxa piorou tudo, como sempre.

**Veredito:** não automatizar ORB puro, nos EUA nem na B3, com ou sem
filtro. A literatura só encontra efeito robusto de ORB com filtro de
volume relativo ("stocks in play"), que não foi o que testamos.

## Setups de cursos (mini-índice e minidólar)

Testados com proxies gratuitos (^BVSP para WIN, USDBRL=X para WDO),
1 contrato, taxa oficial como sensibilidade. Amostras limitadas pelo
histórico intradiário gratuito do Yahoo.

| Setup | Ops | Acerto | R médio | P&L/contrato | Veredito |
|---|---|---|---|---|---|
| HiLo 15min | 55 | 20,0% | −0,107 | −R$ 589 | Sem edge; proteções vazam |
| HiLo 1h, 2 anos | 69 | 18,8% | −0,257 (IC todo abaixo de zero) | −R$ 1.775 | Fechado nas duas granularidades |
| Inside Candle 4min, alvo 400 | 60 | 43,3% | +0,455 (IC +0,022 a +0,887) | +R$ 901 | Único positivo; frágil |
| Inside Candle, alvo 1.000 | 43 | 14,0% | +0,070 | −R$ 61 | Alvo fora da distribuição real |
| Scalp 1min | 13 | 69,2% | +0,202 | +R$ 42 | Inconclusivo por construção |
| VWAP minidólar | 222 | 15,3% | −0,264 | −R$ 2.897 | Stop dentro do ruído do candle |
| VWAP com metas ±10 pts | 89 | 29,2% | −0,142 | +R$ 35 antes de custos | Negativo após custos |

### Diagnóstico e variações

Diagnosticamos onde cada setup falha e testamos 5 variações
pré-registradas, uma mudança por vez. **Só 1 de 5 sobreviveu à metade
de validação:**

- **Inside Candle alvo 400 apenas das 12h às 13h59:** 38 operações
  em 31 pregões, +R$ 1.046 sem custos, **+R$ 448,80 líquidos** da
  taxa oficial. Metade de validação com R médio +1,043. Ressalva
  central: 17/21 operações por metade é amostra pequena; validação
  de verdade exige janela nova de dados ou simulador.
- HiLo sem proteções de zero a zero: melhora, mas continua negativo.
- Inside com alvo 300: pior nas duas metades.
- VWAP com stop maior ou sem a primeira hora: não validou.

## Fimathe — ouro, ciclo semanal

Método de análise de fluxo/preço no XAUUSD, testado em dados spot
(Histdata, M1 agregado a M15 alinhado ao horário de Brasília),
2023–2026, papel de US$ 10 mil, risco de 1%:

- **181 operações. Alvo T1: +13,73%. Alvo T2: +17,51%** no período
  (com spread de US$ 0,30/operação, T2 cai para cerca de +10%).
  Drawdown combinado de 7,7% no T2.
- Por ano (T2): 2023 +US$ 591, 2024 −US$ 87, 2025 +US$ 1.400,
  2026 (jan–nov) −US$ 153. **Anos bons e ruins alternam**; em 2026 o
  método andou de lado/negativo, com média mensal negativa.
- Cuidado metodológico: testes antigos com o futuro GC=F inflavam o
  resultado (contango mantém o futuro acima do spot). No mesmo
  instrumento spot, o total de 4 anos é +17,51%, não os +33,95% da
  conta que misturava instrumentos.

**Veredito:** segura-se parcialmente no longo prazo, mas não é renda
estável nem automatizável com confiança. E forex de varejo não tem
instituição autorizada pela CVM no Brasil.

## Lição do capítulo

Day trade concentra os três inimigos ao mesmo tempo: custo por
operação alto em relação ao alvo, ruído maior que o sinal e amostra
que demora a ficar estatisticamente séria. Nada aqui autoriza
dinheiro real.
