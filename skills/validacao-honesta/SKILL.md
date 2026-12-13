---
name: validacao-honesta
description: >-
  Protocolo reutilizável para testar estratégias de trading sem se
  enganar: regras pré-registradas, custos reais dentro do teste,
  metades de confirmação/validação, R médio com intervalo de
  confiança, aviso de múltiplos testes, diagnóstico de perdas sem
  overfitting e validação para a frente em papel com regras
  congeladas. Use ao avaliar qualquer setup, robô, curso ou
  repositório de estratégias antes de arriscar dinheiro.
---

# validacao-honesta — testar sem se enganar

A maioria dos backtests bonitos é fabricada sem má intenção: basta
ajustar o parâmetro olhando o passado, esquecer os custos e escolher
a janela certa. Esta skill é o antídoto, em forma de checklist.

## Antes de rodar

1. **Escreva as regras completas**: universo, timeframe, entrada,
   saída, stop, alvo, tamanho de posição, custos, janela. Se o autor
   do setup não quantifica um limiar, a definição é sua — rotule
   como sua.
2. **Uma variante por vez.** Material que ensina três entradas sem
   critério de escolha gera três testes declarados, não um teste com
   a melhor escolhida depois.
3. **Defina o critério de veredito antes**: o que conta como
   candidato, o que conta como fechado, e qual métrica decide.
4. **Conte as tentativas.** Cada estratégia/variação testada na mesma
   amostra entra na conta dos múltiplos testes.

## Durante o teste

5. **Custos reais dentro da conta**: taxas oficiais da bolsa por
   lado, spread, swap/financiamento quando houver, e imposto
   declarado (mesmo que fora da conta, diga quanto seria).
6. **Risco padronizado**: tamanho de posição pela distância do stop
   (ex.: 1% do capital por operação), teto de posições simultâneas.
   Sem isso, retorno total não é comparável entre sistemas.
7. **Sem olhar o futuro**: sinal no fechamento, entrada na abertura
   seguinte; indicador calculado só com dados até o sinal; universo
   de hoje olhando para trás é viés de sobrevivência — declare.
8. **Confira operações à mão** contra os dados brutos. Defeito de
   dado gratuito (preço congelado, split não ajustado) fabrica
   resultado milagroso; limpe e declare.

## Ao julgar

9. **Metades separadas**: divida a janela ao meio no tempo e reporte
   confirmação e validação lado a lado. Ajuste que só melhora a
   primeira metade é overfitting com nome bonito.
10. **R médio com IC de 95%**, não só retorno e acerto. IC incluindo
    zero = indistinguível de sorte naquela amostra. Acerto alto sem
    payoff é armadilha; acerto baixo com payoff alto pode ser sistema.
11. **Compare com o adversário certo**: buy-and-hold do mesmo
    universo, índice e renda fixa. Positivo não basta.
12. **Reporte tudo**, inclusive o que perdeu. Tabela só com
    vencedoras é marketing, não pesquisa.
13. **Aviso de múltiplos testes em destaque**: com N tentativas,
    vencedoras por acaso são esperadas. Sobrevivente em amostra vista
    é hipótese gerada, não validação.

## Diagnóstico sem overfitting

14. Diagnosticar onde as perdas se repetem (regime, ativo, tipo de
    entrada) é legítimo. Transformar cada diagnóstico em ajuste e
    julgar no mesmo dado, não.
15. Cada ajuste vira hipótese pré-registrada, testada uma por vez,
    sobrevivendo só se melhorar a metade de validação sem destruir a
    de confirmação. Não combine ajustes sem rotular como hipótese
    nova.

## Depois do backtest

16. **Validação para a frente em papel**: regras congeladas por
    escrito, só sinais novos, mínimo de 12 meses, julgamento por R
    médio líquido, acerto, P&L e drawdown. Mudou a regra, reinicia a
    contagem.
17. **Dinheiro real não é o próximo passo automático.** Mesmo um ano
    bom de papel é um passo, não prova. Tamanho de posição se define
    pelo risco tolerável, nunca pela meta de ganho — alavancagem
    multiplica o que existe, inclusive a ruína.

## Sinais de alerta em material de terceiros

- Assertividade acima de 80% sem amostra auditável.
- Promessa de renda mensal, "quase todo mês positivo" ou retorno
  acima de ~2% ao mês sustentado (2% a.m. = 27% a.a.).
- Backtest sem custos, sem drawdown, sem anos ruins.
- Urgência, vaga limitada, comunidade paga como prova social.
- Forex/CFD offshore para brasileiros (sem autorização da CVM),
  robô que opera dinheiro fora de conta regulada.
- Popularidade (estrelas, curtidas, seguidores) apresentada como
  evidência. Popularidade mede marketing, não edge.
