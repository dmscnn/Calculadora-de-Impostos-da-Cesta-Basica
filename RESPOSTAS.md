# Respostas — Reflexão sobre os paradigmas

**Nome: Giovanna Damasceno de Lima**
**Matrícula:2532446**

## 1. Orientação a objetos
Quais foram as vantagens e as dificuldades de resolver o problema com classes (semanas 1 e 2)?

A vantagem foi representar o problema como ele é no mundo real: um Produto e subclasses que só sobrescrevem aliquota(). O encapsulamento garantiu que o preço nunca fique negativo, e o Carrinho reaproveitou os produtos por composição. A dificuldade foi o estado mutável do carrinho, que exige validações, e o número de classes para um cálculo simples.

## 2. Programação funcional
Quais foram as vantagens e as dificuldades de resolver o problema com funções puras, sem classes e sem laços (semanas 3 e 4)?

A orientação a objetos combinou bem com o problema: o Produto representa a ideia geral e cada subclasse só muda a aliquota(). O encapsulamento também ajudou, porque o preço fica protegido e não aceita valor negativo. A dificuldade foi o carrinho, que muda a cada operação e precisa de várias validações (como lembrar que True conta como int), além de ter bastante classe para um cálculo simples.
## 3. Comparação
Se o governo criasse uma nova categoria de produto (por exemplo, "redução de 30%"), o que você precisaria mudar em cada versão? Qual delas seria mais fácil de alterar? Por quê?

Para criar a categoria "redução de 30%", na versão com objetos eu criaria uma subclasse nova que sobrescreve aliquota(), sem mexer no resto. Na funcional, eu teria que adicionar a categoria em ALIQUOTAS e também em criar_calculadora. Por isso a versão com objetos é mais fácil de alterar: dá para acrescentar sem mexer no que já funciona, enquanto na funcional é possível esquecer um dos dois lugares.

## 4. Alíquota zero
Explique, com suas palavras, por que um produto da cesta básica ainda executa o método `imposto()` em vez de "pular" o cálculo.

Porque alíquota zero não é isenção: o imposto continua existindo e sendo calculado, e o resultado é preço × 0.0 = 0.0. Se o produto pulasse o cálculo, seria uma isenção, e o carrinho precisaria de um if só para esse caso. Do jeito que está, todo produto responde ao mesmo método imposto() com a sua própria regra, e isso é o polimorfismo.
