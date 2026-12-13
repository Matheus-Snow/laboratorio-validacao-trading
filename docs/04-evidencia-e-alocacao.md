# Sistemas da literatura, alocação e o exercício das 44 estratégias

A evidência acadêmica mais forte em trading sistemático é
**trend following diversificado em muitos mercados** — não setup em
ativo único. Testamos os três candidatos que a literatura sugere,
com configurações pré-registradas e sem ajuste depois do resultado.

## Os três candidatos

### 1. Trend diversificado multi-ativo

10 large caps + ouro (GC=F) + dólar (USDBRL=X), só comprado/caixa,
sinais de tendência de 3/6/12 meses, pesos inversos à volatilidade,
meta de volatilidade de 10% a.a., rebalanceamento mensal,
28/12/2012–11/12/2026.

- **+176,5% (7,7% a.a.), Sharpe 0,57, drawdown de −23,9%, 57,7% de
  meses positivos.** Ibovespa no mesmo período: +171,0% com
  drawdown de −46,8%. Mesmo retorno, metade do drawdown: funcionou
  como redutor de risco, não como fonte superior de retorno.
- Segunda metade bem mais fraca (Sharpe 0,25 contra 0,94 na
  primeira). Defeito de dados declarado: SUZB3 congelada no Yahoo
  até 2017 agiu como caixa disfarçado na primeira metade.

### 2. Momentum cross-sectional B3

Top-20 por momentum 12−1 com filtro de MM200, ~40 ações líquidas
(lista de hoje, viés de sobrevivência declarado), peso igual,
rebalanceamento mensal, 02/01/2013–11/12/2026.

- **+252,1% (9,45% a.a.), Sharpe 0,55, drawdown de −44,5%, 59,9% de
  meses positivos.** Mas a segunda metade rendeu só +2,5% em ~7
  anos, contra +43,5% do Ibovespa: ganhou tudo na primeira metade e
  achatou na segunda. Turnover de 18,2%/mês, com vendas médias
  acima da isenção de IR.

### 3. Donchian 55/20 diversificado

Mesmo universo do trend, só comprado, risco de 0,5% por mercado,
stop de 2×ATR20, 27/02/2012–11/12/2026.

- **399 operações, acerto de 36,8%, R médio +0,486 (IC 95% de +0,197
  a +0,775)** — único sistema com IC acima de zero nas duas metades
  (validação com limite inferior de +0,013, perto de zero).
- **+146,7% (6,3% a.a.), Sharpe 0,60, drawdown de −21,8%, só 49,2%
  de meses positivos**, 6 anos negativos em 15.
- Ressalvas: exposição bruta acima de 100% em 5,9% dos dias
  (alavancagem implícita sem custo de financiamento) e ouro+dólar
  respondendo por 28,7% do lucro, a perna menos fiel ao que é
  operável daqui.

**Leitura conjunta:** Sharpe de 0,55–0,60, retorno de 6–9,5% a.a.
antes de IR, drawdowns de 22–45% e 40–51% de meses negativos —
exatamente o perfil que a literatura prevê. Nenhum bateu o Ibovespa
de forma convincente na segunda metade. **Edge comprovado: não.**

## Maior período possível e combinação de estratégias

Reexecução das melhores estratégias com regras idênticas no maior
período dos dados gratuitos, com limpeza declarada de preços
congelados do Yahoo. Viés de sobrevivência forte (universo de hoje
desde 2000): números são teto otimista. Sharpe com rf=0.

| Estratégia | Período | Retorno | a.a. | Sharpe | Drawdown | Meses + |
|---|---|---|---|---|---|---|
| Donchian 55/20 | 2000–2026 | +1.009% | 9,42% | 0,88 | −21,8% | 53,0% |
| Pivô zero a zero | 2000–2026 | +338% | 5,64% | 0,97 | −11,9% | 57,9% |
| MM50/200 | 2000–2026 | +525% | 7,04% | 0,63 | −27,8% | 46,7% |
| Trend diversificado | 2012–2026 | +223% | 8,41% | 0,62 | −23,9% | 60,0% |
| Combinação pesos iguais | 2012–2026 | +152,5% | 6,56% | 0,73 | −14,5% | 52,6% |

Contexto: Ibovespa +842% em 2000–2026 com drawdown de −60%; CDI
perto de 10% a.a. em boa parte do período. Retorno de 5,6–9,4% a.a.
antes de IR ficou abaixo ou perto da renda fixa.

A combinação dos quatro sistemas diários com pesos iguais suavizou o
caminho (drawdown de −14,5%), mas **não superou o pivô zero a zero
sozinho** no mesmo período: as correlações mensais de 0,65–0,75
mostram que quatro tendências no mesmo universo diversificam pouco.
Diversificação de verdade pede mercados diferentes, não setups
diferentes nas mesmas ações.

## O exercício das 44 estratégias

Um repositório open source viralizou com 44 estratégias de pesquisas
publicadas. Testamos no nosso protocolo, nos últimos 3 anos
(12/12/2023–11/12/2026), reimplementando as regras — sem rodar os
backtests prontos do autor como validação nossa.

- **17 testáveis, 27 não testáveis** sem inventar regra ou dado
  (fundamentos point-in-time, earnings, opções, book/HFT,
  carry/swap, funding).
- Melhores no período: **crypto trend following +56,4%** (DD
  −32,7%, só 32,4% de meses positivos), **dual momentum +47,9%**
  (DD −18,8%), **risk parity adaptado +38,1%** (DD −6,3%, 73,0% de
  meses positivos — o caminho mais suave), **trend filter de 10
  meses +21,9%** (DD −7,2%).
- Piores: reversão de curto prazo −51,9%, momentum cross-sectional
  nas 10 large caps −23,3%, betting against beta −20,8% com
  drawdown de −61,9%.
- Na mesma janela: Ibovespa +30,1%; Donchian +28,2%; pivô zero a
  zero +25,3% com drawdown de só −6,0%; MM50/200 +25,1%.

**Aviso central:** com 17 estratégias testadas, algumas parecerem
boas é esperado por acaso. As vencedoras são hipóteses geradas, não
validação — e foram alocações em ETFs dos EUA/cripto num período
favorável, não evidência de edge em swing na B3. O risk parity, por
exemplo, fez +16,96% em 2025 com dois meses negativos pequenos, mas
só +3,48% em 2026, com 5 meses negativos: a suavidade veio do ano
bom. Tabela completa em
[`../resultados/awesome-claude-trading-44.csv`](../resultados/awesome-claude-trading-44.csv).
