# Armadilhas e lições

O que dezenas de testes ensinaram, em ordem de importância prática.

## 1. Mês negativo não é defeito, é o preço

Um sistema bom, com Sharpe 0,5, fecha cerca de **44% dos meses e 31%
dos anos no vermelho**. Com Sharpe 1,0 — melhor que quase qualquer
fundo profissional — ainda são ~39% de meses negativos. Os fundos de
trend following mais respeitados do mundo entregam algo como 5% ao
ano com drawdowns de −20% ou mais e anos de −14% no caminho.

Promessa de "quase todo mês positivo" ou de renda mensal fixa de
trading exige Sharpe acima de 4, risco de cauda escondido, amostra
selecionada ou fraude. Não há quarta opção.

## 2. A régua de retorno que quase ninguém mostra

- Renda fixa brasileira sem risco: perto de **1% ao mês** bruto
  (CDI). Investimento "seguro" rendendo 1,5% ao mês não existe de
  verdade; acima do CDI já há risco embutido.
- **2% ao mês compostos são 27% ao ano; 3% ao mês são 43% ao ano.**
  Nenhum fundo do planeta sustenta isso.
- **10% ao mês são 214% ao ano; 15% ao mês, 435% ao ano.** Quem
  promete isso está vendendo sonho — e sonho caro sai do bolso de
  quem compra.

A meta honesta de um sistema é bater renda fixa e índice com
drawdown menor, ao longo de anos. É menos empolgante que o anúncio,
e é a única meta que não termina em zero.

## 3. Alavancagem multiplica, não cria

Alavancagem multiplica o retorno que já existe, para cima e para
baixo. Um sistema de 0,5% ao mês com drawdown de −12% precisaria de
~20x para "virar" 10% ao mês — e um mês ruim normal de −6% viraria
−120%: conta zerada e ainda devendo. Não é questão de coragem, é
matemática de ruína. Tamanho de posição se define pelo risco que
você aguenta perder, nunca pela meta de ganho.

## 4. Backtest bonito costuma ser teto otimista

- **Viés de sobrevivência:** testar as large caps de hoje desde 2000
  ignora as empresas que quebraram. O retorno medido é um teto.
- **Preço congelado em dado gratuito** fabrica operação milagrosa
  (vimos um R = +481 nascer de um defeito do Yahoo). Limpar e
  declarar defeitos de dados faz parte do teste.
- **Sharpe com rf=0** num país de CDI alto superestima a qualidade
  do sistema. Compare sempre com renda fixa e com o índice.
- **Buy-and-hold é o adversário:** vários sistemas "positivos"
  renderam menos que simplesmente segurar as mesmas ações
  (+161,6% do SuperTrend contra +304,6% da cesta). Positivo não
  basta; tem que compensar risco, custo e imposto.

## 5. Acerto alto é armadilha de marketing

O MM50/200 acerta 22,2% das operações e foi positivo em 9 anos,
porque as vitórias são muito maiores que as perdas. Sistemas com
acerto de 70–90% costumam esconder perdas raras e enormes — ou
amostra pequena demais. O número que importa é o **R médio**
(expectância por unidade de risco), com custos e intervalo de
confiança. Assertividade de 88–93% anunciada por vendedor de curso
mediu 44,9% no primeiro teste honesto.

## 6. Custo é estratégia, não detalhe

- Day trade B3: trocar a taxa chutada pela oficial (0,0230%/lado)
  levou um sistema de −20,83% para −32,15%.
- Forex swing: o swap consumiu 85% do lucro bruto.
- Turnover alto (momentum com 18,2%/mês) gera custo e imposto que
  corroem o sinal; vendas acima de R$ 20 mil/mês perdem a isenção
  de IR em ações.

## 7. Ajustar na mesma amostra fabrica edge falso

Diagnosticar perdas e "corrigir" o sistema olhando os mesmos dados
sempre melhora o passado. O antídoto é disciplina: hipótese escrita
antes, um ajuste por vez, julgamento na metade que o ajuste nunca
viu. Nos nossos testes, a maioria dos ajustes morreu na metade de
validação — que é exatamente para isso que ela existe. E mesmo o
ajuste que sobrevive carrega o aviso de múltiplos testes: com
tentativas suficientes, alguma parece boa por acaso.

## 8. Resultado vem em blocos

Sistemas de tendência ganham em meses de tendência forte e pagam
perdas pequenas em meses laterais. O MM50/200 fez +13.287 reais de
papel em 2026, dos quais março e maio somaram mais que o ano
inteiro. O rompimento do pivô teve quatro anos seguidos negativos
antes de voltar a ganhar. Julgar sistema por um ou dois anos — para
o bem ou para o mal — é a forma mais rápida de abandonar o que
funciona e adotar o que só teve sorte.

## 9. O que as referências de verdade fazem

Fundos profissionais de trend following não têm setup mágico: têm
centenas de mercados, comprados e vendidos, sinais em vários
horizontes e tamanho de posição pelo risco. Um operador pequeno em
ações da B3 não replica o retorno deles; replica a engenharia:
diversificação entre muitos papéis, risco igual por posição, filtro
de regime, custos e IR dentro do teste, validação fora da amostra e
papel longo antes de qualquer dinheiro real.
