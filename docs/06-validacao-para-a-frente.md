# Validação para a frente em papel — regras congeladas

Backtest, por mais honesto, olha para um passado que já foi visto.
O teste que realmente importa é para a frente: regras congeladas,
sinais novos, sem discricionariedade, por tempo suficiente para o
resultado significar alguma coisa.

## O que está rodando

Desde **14/12/2026**, duas versões do rompimento do pivô rodam em
paralelo em papel:

1. **Original:** compra no rompimento do topo de pivô (fractal de 5
   barras) com preço acima da MM20 subindo e acima da MM200, entrada
   na abertura do pregão seguinte ao sinal, stop no último fundo de
   pivô, alvo fixo de 2R, stop nunca se move.
2. **Zero a zero:** idêntica, com uma única diferença — se a máxima
   tocar +1R, o stop sobe para o preço de entrada a partir do
   pregão seguinte. Alvo continua 2R.

Regras comuns: 10 large caps da B3, só comprado, dados diários
ajustados, **R$ 50 mil de papel por versão**, risco de 1% por
operação, máximo de 5 posições por versão, custo de 0,0300%/lado,
IR fora da conta (declarado), stop tem prioridade sobre o alvo no
mesmo dia, gaps executam na abertura.

## Critério de julgamento (definido antes)

- **Mínimo de 12 meses** de janela, contando só sinais de
  fechamentos a partir de 14/12/2026. Nenhuma posição retroativa.
- Julgamento por **R médio líquido com intervalo de confiança**,
  taxa de acerto, P&L e drawdown máximo.
- **Nenhuma regra muda no meio.** Qualquer mudança encerra a
  validação e reinicia a contagem como hipótese nova.
- Atualização semanal após o fechamento de sexta, por re-simulação
  determinística a partir dos dados — sem decisão discricionária.

## Estado inicial

No fechamento de 11/12/2026 não havia sinal próximo: os filtros de
tendência falhavam nas 10 ações e a mais perto do topo de pivô
(ABEV3) estava cerca de 8% abaixo. As duas carteiras começaram em
caixa, com zero posições. Isso é o normal: no backtest, o sistema
gerou cerca de 15 operações por ano e passou meses em caixa.
Validação para a frente não pode ser acelerada — resultado
significativo leva meses, e julgamento sério, o ano inteiro.

## O que este teste pode e não pode provar

Pode: mostrar se o desenho se comporta fora da amostra como se
comportou dentro, com custos, sem o viés de escolher a janela.

Não pode: provar edge sozinho em 12 meses (a amostra de operações
será pequena), nem autorizar dinheiro real por si só. Mesmo um ano
bom seria um passo, não a linha de chegada — e um ano ruim não
condenaria o sistema, dado que o backtest teve blocos de quatro anos
negativos. O compromisso é com o processo: regra congelada, número
público, veredito no prazo combinado.
