# Metodologia — como cada estratégia foi testada

O objetivo deste laboratório não é achar a estratégia que "funciona"
no passado. É separar, com o máximo de honestidade que dados
gratuitos permitem, hipótese de evidência.

## Protocolo padrão

1. **Pré-registro.** Antes de rodar, as regras são escritas:
   universo, timeframe, entrada, saída, stop, alvo, tamanho de
   posição, custos e janela. Parâmetro que o autor do setup não
   quantifica vira definição nossa, rotulada como nossa.
2. **Uma variante por vez.** Quando um material ensina três entradas
   incompatíveis sem critério de escolha, testamos uma de cada vez,
   declaradas. Escolher a que rendeu mais depois é ajuste pós-hoc.
3. **Custos dentro do teste.**
   - Swing em ações B3: emolumentos de 0,0300% por lado.
   - Day trade B3: 0,0230% por lado (tabela oficial).
   - Corretagem zero, declarada. IR fora da conta, declarado
     (15% swing com isenção só para vendas de ações até
     R$ 20 mil/mês; 20% day trade).
   - Forex: spread e swap estimado incluídos quando aplicável.
4. **Capital e risco padronizados.** R$ 50 mil de papel, risco de 1%
   do capital por operação (tamanho calculado pela distância do
   stop), máximo de 5 posições simultâneas, só comprado em ações.
5. **Metades de confirmação e validação.** A janela é dividida ao
   meio no tempo e os dois resultados são reportados lado a lado.
   Diagnóstico de perdas gera hipótese; a hipótese só "sobrevive" se
   melhorar a metade de validação sem destruir a de confirmação.
6. **Métricas completas.** Nº de operações, taxa de acerto, R médio
   (resultado médio em múltiplos do risco inicial) com intervalo de
   confiança de 95%, retorno total e anualizado, drawdown máximo,
   % de meses positivos, pior ano e maior sequência de perdas.
7. **Conferência manual.** Operações de cada teste são conferidas à
   mão contra os dados brutos. Bugs encontrados no caminho são
   corrigidos e declarados (ex.: preços congelados do Yahoo —
   SUZB3 ficou anos a R$ 20,01; sem limpeza, isso fabricava uma
   operação de R = +481).

## O aviso de múltiplos testes

Testar muitas estratégias na mesma amostra e destacar as vencedoras
é mineração de dados. Com 17 tentativas, algumas parecerem boas é o
esperado por puro acaso, mesmo sem edge nenhum. Por isso:

- Reportamos **todas** as estratégias testadas, não só as vencedoras.
- Vencedora em amostra já vista é **hipótese gerada**, não validação.
- O passo seguinte de qualquer sobrevivente é validação fora da
  amostra ou para a frente em papel, com regras congeladas.

## Limitações declaradas dos dados

- **Viés de sobrevivência:** o universo é a lista de large caps de
  hoje. Empresas que quebraram ou saíram do índice não aparecem.
  Números de longo prazo são teto otimista.
- **Dados gratuitos (Yahoo Finance):** preços diários ajustados
  razoáveis para swing; intradiário limitado (5min/15min por ~60
  dias, 2min por ~31 pregões), o que limita testes de day trade.
- **Sem slippage** na maioria dos testes e sem custo de aluguel nas
  pernas vendidas, salvo quando declarado.
- **Execução idealizada:** entrada na abertura do pregão seguinte ao
  sinal; gaps podem furar o stop e são executados na abertura.
- Sharpe reportado com taxa livre de risco zero (`rf=0`), o que
  superestima o Sharpe real num país com CDI alto. Declarado sempre.

## Critério de veredito

- **Edge comprovado:** exigiria R médio líquido com IC acima de zero
  fora da amostra, em universo sem viés de sobrevivência ou em
  validação para a frente longa, com custos e IR. **Nenhuma
  estratégia deste repositório atingiu esse critério.**
- **Candidato:** resultado positivo nas duas metades e desenho
  coerente com a literatura; merece validação para a frente em papel.
- **Sem edge demonstrado / fechado:** R médio negativo, IC incluindo
  zero com amostra grande, ou falha nas duas metades.
