# Laboratório de Validação Honesta de Estratégias de Trading

![Robô fazendo trading em estilo animação](assets/robo-trading-post.webp)

> Testei dezenas de estratégias de day trade, swing trade e alocação
> sistemática em papel, com regras pré-registradas, custos reais e
> veredito honesto. **Nenhuma apresentou edge comprovado.** Este
> repositório documenta o método, os números e as lições — inclusive
> os resultados negativos, que são a maior parte.

**Autor:** Matheus-Snow · **Status:** estudo em papel, validação para a
frente em andamento · **Licença:** MIT

## O problema

A internet está cheia de setups com "93% de assertividade", robôs que
prometem renda mensal e backtests perfeitos. Quase ninguém mostra o
teste completo: com custos, com a metade dos dados que o ajuste nunca
viu, com os anos ruins incluídos. Este projeto nasceu de uma pergunta
simples: **o que sobra dessas estratégias quando a gente testa direito?**

## O método

Todo teste aqui segue o mesmo protocolo, detalhado em
[`docs/01-metodologia.md`](docs/01-metodologia.md):

1. **Regras pré-registradas por escrito antes de rodar.** Nada de
   ajustar parâmetro depois de ver o resultado e chamar de validação.
2. **Custos reais da B3 dentro do teste** (0,0300%/lado no swing,
   0,0230%/lado no day trade), corretagem zero declarada, IR fora da
   conta e declarado (15% swing, 20% day trade).
3. **Metades de confirmação e validação** reportadas separadamente.
   Ajuste que só melhora a primeira metade é overfitting, não edge.
4. **R médio com intervalo de confiança de 95%**, não só retorno
   total. Se o IC inclui zero, o resultado é indistinguível de sorte.
5. **Aviso de múltiplos testes:** testar 17 ou 44 estratégias e
   comemorar a vencedora é mineração de dados. Vencedora em amostra
   já vista é hipótese gerada, não prova.
6. **Papel antes de dinheiro real, sempre.** Sistema que sobrevive ao
   backtest entra em validação para a frente com regras congeladas
   por no mínimo 12 meses.

Universo padrão dos testes de swing: 10 large caps da B3 (PETR4,
VALE3, ITUB4, BBDC4, ABEV3, WEGE3, MGLU3, B3SA3, SUZB3, RENT3),
gráfico diário ajustado, capital papel de R$ 50 mil, risco de 1% por
operação, máximo de 5 posições. **Viés de sobrevivência declarado:**
é a lista de vencedoras de hoje olhando para trás, então todo número
de longo prazo aqui é um teto otimista, não uma promessa.

## O que foi testado — resumo

### Day trade (detalhes em [`docs/02-day-trade.md`](docs/02-day-trade.md))

| Estratégia | Amostra | Resultado | Veredito |
|---|---|---|---|
| ORB (rompimento da faixa de abertura) EUA | 1.017 ops, 2 anos | R médio −0,002, −1,54% | Sem edge |
| ORB B3 large caps | 170 ops, 60 pregões | −32,15% com taxa oficial | Sem edge |
| HiLo 15min / 1h | 55 / 69 ops | R médio −0,107 / −0,257 | Fechado |
| Inside Candle alvo 400 | 60 ops | R médio +0,455 | Frágil, amostra pequena |
| Inside Candle 400 só 12h–14h | 38 ops, 31 pregões | +R$ 448,80 líquidos | Único candidato; falta dado novo |
| VWAP minidólar | 222 ops | R médio −0,264 | Sem edge |
| Scalp 1min | 13 ops | Inconclusivo | Dados insuficientes |
| Fimathe (ouro, ciclo semanal) | 181 ops, 2023–2026 | +17,51% em 4 anos | Anos alternados; 2026 negativo |

### Swing e trend em ações (detalhes em [`docs/03-swing-b3.md`](docs/03-swing-b3.md))

| Estratégia | Período | Resultado | Drawdown | Veredito |
|---|---|---|---|---|
| MM50/200 | 2017–2026 | +71,6%, 396 ops, R +0,153 (IC inclui zero) | −22,3% | Candidato, não comprovado |
| Rompimento do pivô (alvo 2R) | ~9 anos | +53,1%, 138 ops, acerto 44,9% | −18,2% | Candidato; autor prometia 93% de acerto |
| Pivô + stop no zero a zero após +1R | ~9 anos | +64,7%, 142 ops, R +0,374 | −12,6% | Em validação para a frente |
| Bull flag (MACD + volume) | ~9 anos | −5,0%, 32 ops | −13,9% | Sem edge demonstrado |
| Pullback ao nível rompido | ~9 anos | 2 ops, ambas no stop | — | Não testável como codificado |
| SuperTrend (10, 3) | 2016–2026 | +161,6%, 209 ops, R +0,489 | −11,0% | Abaixo do buy-and-hold (+304,6%) |
| UT Bot / MACD clássico | 2016–2026 | +110,7% / +227,0% | −32,3% / −22,7% | Abaixo do buy-and-hold |
| Swing em forex (7 pares + ouro) | 3 anos | +3,18% | −18,9% | Lucro todo do ouro; swap comeu o resto |

### Sistemas da literatura e alocação (detalhes em [`docs/04-evidencia-e-alocacao.md`](docs/04-evidencia-e-alocacao.md))

| Sistema | Período | Resultado | Drawdown | Meses positivos |
|---|---|---|---|---|
| Donchian 55/20 diversificado | 2012–2026 | +146,7%, R +0,486 (IC acima de zero) | −21,8% | 49,2% |
| Trend diversificado multi-ativo | 2012–2026 | +176,5% (7,7% a.a.), Sharpe 0,57 | −23,9% | 57,7% |
| Momentum B3 top-20 | 2013–2026 | +252,1%, mas 2ª metade +2,5% em ~7 anos | −44,5% | 59,9% |
| 17 estratégias do awesome-claude-trading | 2023–2026 | Melhores: crypto trend +56,4%, dual momentum +47,9%, risk parity +38,1% | −32,7% / −18,8% / −6,3% | — |
| Combinação pesos iguais (4 sistemas) | 2012–2026 | +152,5%, Sharpe 0,73 | −14,5% | 52,6% |

No maior período possível (2000–2026, com limpeza declarada de preços
congelados do Yahoo e viés de sobrevivência forte): Donchian +1.009%
(9,42% a.a., DD −21,8%), pivô zero a zero +338% (5,64% a.a., DD
−11,9%, o caminho mais suave), MM50/200 +525% (7,04% a.a., DD
−27,8%). Contexto: Ibovespa +842% com drawdown de −60%, e CDI perto
de 10% ao ano em boa parte do período — ou seja, retorno de 5,6% a
9,4% ao ano antes de IR ficou abaixo ou perto da renda fixa.

### Testes de 14/12/2026 (detalhes em [`docs/07-testes-14-12-2026.md`](docs/07-testes-14-12-2026.md))

| Teste | Resultado principal | Veredito |
|---|---|---|
| Fable Strat Dia 1 (sistema de descoberta, 29 configurações em 8 cripto) | 27/29 dentro da amostra, **0/29 fora**; permutation test sem significância (melhor p = 0,061; limiar honesto p < 0,0017) | Sem edge; programa segue 14–20/12 |
| Grok Bot (6 agentes, memecoins Solana) | Alegação de 12,19x/noite implausível com posição de 8%; Monte Carlo 0,0000% de reproduzir; réplica real em papel −23,8% e −10,7% | Sem edge |
| MA9/MA21 (leitura de gráfico, interpretação pré-registrada) | +28,9% em ~10 anos de B3 contra +383,0% do buy-and-hold; fora da amostra CAGR 0,61% vs 10,14% | Sem edge |
| Kronos (modelo open source de candles, rodado localmente) | Acerto de direção ≈48,6% em 449 janelas (PETR4, VALE3, Ibovespa, BTC); faixa de incerteza mal calibrada | Sem edge |

### Fable Strat — 17 e 18/12/2026 (detalhes em [`docs/08-fable-strat-17-18-12-2026.md`](docs/08-fable-strat-17-18-12-2026.md))

Formato novo: 3 estratégias novas por dia em papel, backtest de 3 anos,
resultado mês a mês, custos de 0,15%/lado.

| Data | Estratégias | Resultado | Veredito |
|---|---|---|---|
| 17/12/2026 | Reversão cross-sectional cripto; baixa volatilidade B3; spread BTC/ETH | Fora da amostra: −51,1%; +27,2% (caiu na robustez); −53,0% | 3 descartadas; acumulado **116 testes, 0 sobreviventes** |
| 18/12/2026 | Dispersão cripto; Sharpe trailing B3; proximidade da máxima cripto | 33 configurações; fora da amostra: −52,7%; −11,2%; −55,4% | 3 descartadas; acumulado **152 testes, 0 sobreviventes**; Bonferroni 0,000329; estresse não acionado |

## Principais lições

Detalhadas em [`docs/05-armadilhas-e-licoes.md`](docs/05-armadilhas-e-licoes.md).

- **Mês negativo é inevitável.** Um sistema bom, com Sharpe 0,5, fecha
  cerca de 44% dos meses e 31% dos anos no vermelho. Mesmo com
  Sharpe 1,0, são ~39% de meses negativos. Promessa de quase todo
  mês positivo exige Sharpe acima de 4, risco escondido ou fraude.
- **Sharpe realista é 0,3–0,6.** Os fundos profissionais de trend
  following entregam algo como 5% ao ano com drawdowns de −20% ou
  mais. Quem promete 10% ao mês está vendendo sonho: 10% ao mês
  compostos são 214% ao ano.
- **Alavancagem não cria retorno, multiplica o que existe** — para
  cima e para baixo. Transformar um sistema de 0,5% ao mês em 10% ao
  mês pediria ~20x de alavancagem; um mês ruim normal zeraria a conta.
- **Backtest bonito em universo de vencedoras é teto otimista.**
  Testar as large caps de hoje desde 2000 ignora todas as empresas
  que quebraram no caminho.
- **Acerto alto não é lucro.** O MM50/200 acerta só 22,2% e foi
  positivo; o scalp acerta ~69% em amostra minúscula e não prova
  nada. O que importa é o R médio (expectância), com custos.
- **Custo é estratégia.** No day trade, a taxa oficial da B3
  transformou −20,83% em −32,15%. No forex, o swap consumiu
  US$ 1.756 de um lucro bruto de US$ 2.074.
- **Ajustar na mesma amostra fabrica edge falso.** Dos 3 ajustes
  testados no rompimento do pivô, só 1 sobreviveu à metade de
  validação — e mesmo ele carrega o aviso de múltiplos testes.

## Estado atual

Duas versões do rompimento do pivô (original e zero a zero) estão em
**validação para a frente em papel desde 14/12/2026**, com regras
congeladas, R$ 50 mil de papel cada, julgamento mínimo em 12 meses
por R médio líquido, acerto, P&L e drawdown — sem mudar regra no
meio. Detalhes em
[`docs/06-validacao-para-a-frente.md`](docs/06-validacao-para-a-frente.md).

## Estrutura do repositório

```
├── README.md                  ← você está aqui
├── docs/
│   ├── 01-metodologia.md      ← protocolo de validação
│   ├── 02-day-trade.md        ← ORB, HiLo, Inside Candle, VWAP, Fimathe
│   ├── 03-swing-b3.md         ← MM50/200, pivô, bull flag, SuperTrend...
│   ├── 04-evidencia-e-alocacao.md ← Donchian, trend, momentum, 44 estratégias
│   ├── 05-armadilhas-e-licoes.md
│   ├── 06-validacao-para-a-frente.md
│   ├── 07-testes-14-12-2026.md ← Fable Strat, Grok Bot, MA9/MA21, Kronos
│   └── 08-fable-strat-17-18-12-2026.md ← 3 estratégias/dia, mês a mês
├── skills/
│   ├── trader-swing/          ← skill de swing em papel (hipóteses rotuladas)
│   └── validacao-honesta/     ← skill reutilizável do protocolo
├── assets/                    ← imagens ilustrativas
└── resultados/                ← tabelas CSV dos principais testes
```

## Disclaimer

Material de estudo e portfólio. **Não é recomendação de
investimento.** Nenhuma estratégia aqui tem edge comprovado; todos os
testes foram em papel/simulação, com dados gratuitos e limitações
declaradas. Nada neste repositório autoriza operar com dinheiro
real. Trading envolve risco de perda, inclusive total. Forex de
varejo não tem instituição autorizada pela CVM no Brasil.
