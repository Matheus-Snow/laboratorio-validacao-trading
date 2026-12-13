# Swing trade em ações da B3

Protocolo comum: 10 large caps (PETR4, VALE3, ITUB4, BBDC4, ABEV3,
WEGE3, MGLU3, B3SA3, SUZB3, RENT3), gráfico diário ajustado, só
comprado, capital papel de R$ 50 mil, risco de 1% por operação,
máximo de 5 posições, custo de 0,0300%/lado, IR fora (declarado).

## MM50/200 — cruzamento de médias

Entrada na abertura seguinte ao fechamento acima da MM50 com
MM50 > MM200; saída ao fechar abaixo da MM50 ou no stop inicial de
2×ATR14.

- Janela negociável 26/09/2017–11/12/2026: **396 operações, acerto
  de 22,2%, R médio +0,153 (IC 95% de −0,027 a +0,333), +71,6% no
  período (~6,0% a.a. antes de IR), drawdown de −22,3%**, maior
  sequência de 16 perdas, permanência média de 13 pregões.
- Positivo nas duas metades (confirmação +R$ 25.028; validação
  +R$ 10.776), mas o IC do R médio inclui zero nas duas.
- Só 4,0% das saídas foram por stop; 96% por cruzamento abaixo da
  MM50. O custo do sistema é o whipsaw: muitas perdas pequenas
  (média −0,41R) contra poucas vitórias grandes (média +2,14R).
  As 5 maiores vitórias somam mais que o lucro total; sem elas, o
  resultado é negativo. 4 de 10 anos foram negativos.
- Segurar as mesmas ações rendeu cerca de +238,8% no período (com
  viés de sobrevivência severo). O sistema rendeu menos, sofrendo
  menos no caminho — perfil típico de trend following.

**Veredito:** candidato a validação para a frente, edge não
comprovado.

## Rompimento do pivô (Setup A)

Hipótese de material de estudo (tendência por topos/fundos, entrada
no rompimento do pivô, filtros MM20 subindo e preço acima de
MM20/MM200, stop no último fundo de pivô, alvo 2R). Codificação
nossa pré-registrada com fractal de 5 barras.

- **138 operações, acerto de 44,9%, R médio +0,338, +53,1% em ~9
  anos, drawdown de −18,2%.** Positivo nas duas metades, mas o IC da
  metade de validação inclui zero.
- **2021–2024 foram quatro anos seguidos negativos** (acerto de
  22–31% no bloco). PETR4 respondeu por 46% do lucro.
- O autor do material afirma assertividade de 88–93%. Medido:
  44,9%. A afirmação de venda não sobrevive ao primeiro teste.

### Diagnóstico de perdas e 3 ajustes

Onde as perdas se repetem: bloco de regime 2021–2024; papéis que não
tendem (ABEV3: acerto de 15%, −0,51R); entradas com a MM200 do ativo
ainda caindo (R médio +0,01 em 40 operações, contra +0,47R com MM200
subindo); 19 das 76 perdedoras tocaram +1R antes do stop.

Três ajustes pré-registrados, um por vez, critério de sobreviver =
melhorar a validação sem destruir a confirmação:

| Ajuste | Resultado | Destino |
|---|---|---|
| H1: filtro de inclinação da MM200 | Confirmação +0,55R, validação +0,25R (base +0,30R) | Não sobreviveu — assinatura de overfitting |
| H2: stop no zero a zero após +1R | 142 ops, R +0,374, validação +0,382R, +64,7%, DD −12,6% | **Sobreviveu** |
| H3: realização parcial em +1R | R +0,267, pior nas duas metades | Não sobreviveu |

Aviso: H2 foi selecionado sobre a mesma amostra do diagnóstico, com
3 tentativas. É candidato, não prova. As duas versões (original e
zero a zero) entraram em validação para a frente em papel — ver
[`06-validacao-para-a-frente.md`](06-validacao-para-a-frente.md).

## Bull flag (Setup B) e pullback ao nível rompido (Setup C)

- **Bull flag diário** (impulso com MACD 3-10-16 e volume, pullback
  raso, alvo 2:1): variante principal com 32 operações em ~9 anos,
  acerto de 28,1%, R médio −0,155, **−5,0%**, drawdown de −13,9%.
  A variante de entrada no suporte rendeu +0,3%, sustentada por um
  único ano. Amostra pequena demais e R médio negativo nas duas:
  **sem edge demonstrado**. Afrouxar os limiares agora seria
  overfitting.
- **Pullback ao nível rompido** (aproximação só-diária declarada):
  funil de 287 rompimentos → 92 confirmações → 90 descartadas pelo
  filtro risco:retorno ≥ 2:1 → **2 operações, ambas no stop**.
  A geometria é incompatível com o filtro: **não testável como
  codificado**, sem confirmar nem refutar a versão discricionária
  do autor.

## Indicadores populares (SuperTrend, UT Bot, MACD)

Três estratégias muito curtidas em plataformas de gráficos,
reimplementadas no nosso protocolo (2016–2026, mesmas 10 ações):

| Estratégia | Ops | Acerto | R médio | Retorno | Drawdown |
|---|---|---|---|---|---|
| SuperTrend (10, 3) | 209 | 49,8% | +0,489 (IC +0,235 a +0,743) | +161,6% (10,21% a.a.) | −11,0% |
| UT Bot (key 1, ATR10) | 1.021 | 37,3% | +0,257 | +110,7% | −32,3% |
| MACD clássico 12/26/9 | 665 | 39,4% | +0,202 | +227,0% | −22,7% |

Contexto decisivo: **segurar a cesta das mesmas 10 ações rendeu
+304,6% na mesma janela.** As três ficaram abaixo do buy-and-hold
num universo de vencedoras — mesmo padrão de todos os sistemas de
tendência testados aqui. O SuperTrend teve o caminho mais suave e é
o único candidato a uma eventual validação para a frente. Com
dezenas de estratégias já rodadas nesta amostra, IC acima de zero é
hipótese, não prova.

## Swing em forex

O mesmo sistema de tendência (MM50/200, comprado e vendido) em 7
pares principais + ouro, 3 anos, com spread e swap estimado:
170 operações, **+3,18% no total**, drawdown de −18,9%, só 11 de 36
meses positivos. Todo o lucro veio do ouro (+US$ 2.791); os pares de
moeda somaram −US$ 2.473. O swap consumiu US$ 1.756 dos US$ 2.074 de
lucro que existiria só com spread. **Swap é custo de primeira ordem
em swing de forex** — e forex de varejo não tem instituição
autorizada pela CVM no Brasil.
