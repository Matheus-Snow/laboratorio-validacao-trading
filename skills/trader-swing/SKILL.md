---
name: trader-swing
description: >-
  Swing trade em papel (operações de dias a semanas, gráfico
  diário): hipóteses codificáveis extraídas de materiais de estudo
  públicos — tendência por pivôs com entrada no rompimento, filtros
  MM20/MM200, stop estrutural, alvo 2–3x o stop, bull flag diário
  com MACD e volume, pullback ao nível rompido e hipóteses de
  leitura (fechamento vs. pavio, correção profunda). Tudo rotulado
  por fonte, nada validado, sempre em simulador/paper, sem dinheiro
  real, sem promessa de lucro. Inclui os resultados dos backtests já
  executados e o estado da validação para a frente em papel.
---

# trader-swing — Swing trade em papel

Skill de estudo construída a partir de materiais públicos, filtrados
por crivo crítico. **Nada aqui é vantagem validada.** Afirmações de
resultado dos autores originais (assertividade de 88–93%, alvo acima
de 10% por operação, R de 5–15x) são afirmações de venda, sem amostra
auditável, e não devem ser repetidas como expectativa. No nosso
teste, o setup principal mediu 44,9% de acerto.

## Contexto obrigatório

- A evidência mais forte em swing/trend é **trend following
  diversificado em muitos mercados** (Sharpe realista hoje ~0,3–0,6),
  não leitura discricionária em poucas ações.
- **Meses negativos são inevitáveis:** sistema bom (Sharpe 0,5) fecha
  ~44% dos meses e ~31% dos anos no vermelho. Promessa de renda
  mensal fixa ou de quase todo mês positivo é sinal de alerta.
- Custos B3 swing: emolumentos ~0,0300%/lado e IR de 15% sobre lucro
  (isenção só para vendas de ações até R$ 20 mil/mês). Todo teste em
  papel deve incluir custos e, ao concluir, considerar o IR.
- Forex de varejo não tem instituição autorizada pela CVM no Brasil
  e o swap já foi medido como custo de primeira ordem em swing.
  Fora do escopo.

## Hipóteses codificáveis

### Estrutura e tendência

- Alta = topos e fundos ascendentes; baixa = descendentes. Estrutura
  básica: **impulsão → pullback → impulsão** (pivô).
- Contexto no **semanal**, execução no **diário**. Abaixo de 60min
  não é swing.
- Tendência intacta enquanto não houver **fechamento** além do último
  fundo/topo maior do pullback (pavio sozinho não invalida).
- **Lateralização/consolidação = não operar.** Esperar rompimento com
  confirmação.
- Filtros de média: MM20 subindo com preço acima = procurar compra;
  MM200 separa zona compradora/vendedora; preço muito afastado da
  MM20 = não entrar atrasado (distância numérica é definição a
  pré-registrar; os autores não quantificam).

### Setup A — Rompimento do pivô

- Entrada: rompimento do topo anterior (pivô) no diário; não "caçar
  fundo" do pullback.
- Stop: técnico, abaixo do último fundo do pivô. Se o stop ficar
  caro, reduzir a quantidade — nunca encurtar o stop.
- Alvo: 2–3x o stop, ou suporte/resistência seguinte.
- Ressalva: os materiais também ensinam comprar no fundo do pullback
  e no reteste, sem critério de escolha. Num teste, **uma** variante
  por vez, pré-registrada.

### Setup B — Bull flag diário

- Só comprado, ações, gráfico diário.
- Impulso: histograma do MACD 3-10-16 subindo + volume crescente.
- Pullback: candles menores, volume menor e decrescente.
- Entrada no suporte da flag após furo-e-volta com confirmação, ou
  no fechamento que rompe a máxima do impulso com spike de volume.
- Alvo **2:1** fixo; evitar divergência do MACD.
- Ressalva: limiares de "impulso forte" e "volume encolhendo" não
  são dados pelos autores; qualquer número é definição a
  pré-registrar.

### Setup C — Pullback ao nível rompido

- Tendência no diário; esperar pullback até o último nível maior
  rompido (zona, não linha); entrada após rejeição confirmada, sem
  fechamento abaixo da zona.
- Stop abaixo da mínima da rejeição, com buffer de 1xATR14. Alvo no
  topo maior anterior; pular se risco:retorno < 2:1.
- Ressalva: "nível maior" é discricionário nos materiais; codificar
  exige definição pré-registrada (ex.: pivôs fractais de N candles).

### Hipóteses de leitura

- Rompimento só conta com fechamento além do nível; varredura de
  stops (pavio além de topo/fundo óbvio sem fechamento) é cautela,
  não entrada automática.
- Entrada em correção profunda (50–85% da pernada anterior) como
  alternativa testável à entrada no rompimento.
- Zona testada várias vezes perde força.
- **Não entra:** narrativa institucional como fato, gatilhos sem
  definição codificável, forex, mesas proprietárias.

## Gestão e rotina (padrão nosso, não dos autores)

Nenhum autor dá regra numérica de sizing. Vale este padrão:

- **Risco de 1% do capital papel por operação**, tamanho pela
  distância do stop. Máximo de 5 posições simultâneas.
- Filtro de liquidez: preferir ativos com média ≥5.000 negócios/dia.
- Rotina semanal: analisar ~1h por semana, agendar entrada/alvo/stop,
  registrar tudo em diário. Nada de ficar grudado na tela.
- Validação: setup objetivo, amostra grande, acerto + payoff +
  drawdown + curva, metades de confirmação/validação, custos
  incluídos, sem ajustar parâmetro na mesma amostra.

## O que foi descartado e por quê

- Assertividades de 88–93%, alvo "acima de 10% por operação" como
  padrão, R de 5–15x como expectativa: sem amostra auditável e
  incompatíveis com a literatura.
- Forex, cripto e opções como extensão do método.
- Preço médio sem regra de tamanho: sem sizing, vira martingale
  disfarçado.
- Cursos, mentorias, comunidades e afiliados promovidos nos
  materiais: nada recomendado a partir daqui.

## Resultados dos testes já executados (papel)

Protocolo: 10 large caps da B3, diário ajustado, R$ 50 mil papel,
risco de 1%, custo de 0,0300%/lado, IR fora (declarado).

- **Setup A, alvo 2R:** 138 operações, acerto de 44,9%, R médio
  +0,338, +53,1% em ~9 anos, drawdown de −18,2%. Quatro anos
  seguidos negativos (2021–2024). Candidato, edge não comprovado.
- **Setup A + stop no zero a zero após +1R:** 142 operações, R médio
  +0,374, +64,7%, drawdown de −12,6%. Único ajuste de três que
  sobreviveu à metade de validação; carrega aviso de múltiplos
  testes. As duas versões estão em validação para a frente em papel
  com regras congeladas por no mínimo 12 meses.
- **Setup B (bull flag):** 32 operações, R médio −0,155, −5,0%.
  Sem edge demonstrado.
- **Setup C (pullback):** 2 operações em ~9 anos, ambas no stop.
  Não testável como codificado.
- **MM50/200 (referência):** 396 operações, acerto de 22,2%, R médio
  +0,153 (IC inclui zero), +71,6%, drawdown de −22,3%.
- **Donchian 55/20 diversificado:** 399 operações, R médio +0,486
  (IC acima de zero nas duas metades), +146,7%, drawdown de −21,8%.
  Sinal estatístico mais forte até aqui, ainda insuficiente.

## Limites — leia antes de operar

- **Papel/demo por padrão, sempre.** Sem ordem real, sem conexão com
  corretora para operar, sem depósito, sem movimentação de dinheiro.
- Nenhum setup desta skill tem edge comprovado.
- Resultado de swing vem em blocos: meses e anos negativos fazem
  parte mesmo se um dia houver edge. Não é salário nem renda mensal.
- Gap de abertura pode furar o stop em ações; o stop estrutural não
  garante o preço de saída.
