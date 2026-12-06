## Listas são tipos de dados úteis, pois permitem escrever códigos que operam sobre qualquer quantidade de valores contidos em uma única variável. Utilize estas questões para praticar o trabalho com esse tipo de dado.

# O Tipo de Dado Lista

## Uma lista contém vários valores em uma sequência ordenada. Ela tem este aspecto: ['cat', 'bat', 'rat', 'elephant']. Você pode armazenar uma lista em uma variável ou passá-la para uma função, assim como qualquer outro valor. Para acessar um item dentro de uma lista, você pode usar o seu índice numérico.

1. Qual é o primeiro índice de qualquer lista?
- O índice de valor zero.
2. Se uma variável chamada `spam` contiver `['cat', 'bat', 'rat', 'hat']`, qual é o resultado de `spam[3]`?
- 'hat'
3. Se uma variável chamada `spam` contiver `['cat', 'bat', 'rat', 'hat']`, qual é o resultado de `spam[4]`?
- O código retorna um erro de índice fora do alcance da lista
4. Todos os valores em uma lista Python precisam ser do mesmo tipo de dado?
- Não, eles podem ser diferentes, até mesmo serem outras listas
5. Se uma variável chamada `spam` contiver uma lista vazia, o que acontece ao avaliar `spam[0]`?
- É gerado um erro de índice fora do alcance da lista
6. Na expressão `spam[3]`, o `[3]` também é uma lista?
- Não, ele é apenas o índice do quarto item da lista. Ficou vago se spam está se referindo a lista dos exemplos anteriores
7. Qual índice negativo é equivalente ao índice em `spam[len(spam) - 1]`?
- [-1]
8. Qual índice negativo é equivalente ao índice em `spam[len(spam) - 3]`?
- [-4]
9. Se uma variável chamada `spam` contiver uma lista, qual é a diferença entre o comando `del spam[0]` e o comando `del spam`?
- O comando `del spam[0]` irá apagar da memória apenas o primeiro item da lista, enquanto que o comando `del spam` apagará da memória toda a lista

# Trabalhando com Listas

## O uso de uma lista é vantajoso porque organiza seus dados em uma estrutura que o seu programa consegue processar de forma muito mais flexível. Estas questões avaliam sua capacidade de trabalhar com listas utilizando laços de repetição, operadores e funções do módulo `random`.

## Para as questões de 10 a 12, determine o que o programa imprime.

10.

spam = ['cat', 'dog', 'moose']
for i in spam:
    print(i)

- cat
  dog
  moose  

11.

spam = ['cat', 'dog', 'moose']
for i in range(len(spam)):
    print(i)

- 0
  1
  2

12.

spam = ['cat', 'dog', 'moose']
for i in range(len(spam)):
    print(spam[i])

- cat
  dog
  moose

13. Se uma expressão utiliza os operadores `in` e `not in`, qual é o tipo de dado resultante da sua avaliação?
- O tipo booleano
14. Se `spam` contém a lista `['cat', 'dog', 'moose']` e o Python executa a instrução `a, b, c = spam`, o que a variável `b` contém?
- A variável b contém o valor 'dog'
15. Se o Python executa a instrução `a, b, c = 'cat'`, o que a variável `b` contém?
- A variável b receberá o valor 'a', já que ela irá iterar a string como uma lista de caracteres, e a substring 'a' é o segundo caractere, e por isso b recebe
esse valor.
16. Suponha que `spam` contenha uma lista e o Python execute a instrução `for a, b in enumerate(spam):`. Descreva os dados que as variáveis ​​`a` e `b` contêm.
- A variável a terá o item daquela posição da lista, enquanto que a variável b terá o valor do índice daquela posição da lista
17. O que a função `random.choice()` retorna?
- Um item aleatório de uma lista não vazia
18. O que a função `random.shuffle()` faz?
- Reordena os itens da lista de forma aleatória
19. Se `spam` contém a lista `['cat', 'dog', 'moose']` e o Python executa `import random` seguido de `random.shuffle(spam)`, qual é o resultado da expressão `len(spam)`?
- 3

# Operadores de Atribuição Composta

## Operadores de atribuição composta são atalhos para alterar o valor de uma variável com base em seu valor atual. Eles existem para os operadores +, -, *, / e %.

20. O que o programa a seguir imprime?
spam = 100
for i in range(5):
    spam += 1
print(spam)
- 105

## Reescreva as seguintes instruções de atribuição utilizando os operadores de atribuição composta equivalentes.

21. spam = spam * 2
- spam *= 2
22. bacon = bacon - 3
- bacon -= 3
23. eggs = eggs + bacon * 5
- eggs += (bacon * 5)
24. eggs = eggs * bacon + 5
- eggs *= (bacon + 5)
25. spam = spam + 'LastName'
- spam += 'LastName'

# Métodos
## Um método é a mesma coisa que uma função, com a diferença de que ele é chamado a partir de um valor. Cada tipo de dado possui seu próprio conjunto de métodos. O tipo de dado "lista", por exemplo, conta com vários métodos úteis para localizar, adicionar, remover e, de outras formas, manipular valores em uma lista. Classifique os itens a seguir como função ou método.

26. sort()
- Método
27. len()
- Função
28. append()
- Método
29. index()
- Método
30. print()
- Função
31. input()
- Função
32. reverse()
- Método

## Responda às seguintes perguntas sobre métodos de listas e a função sort().

33. Tanto o método de lista remove() quanto o operador del podem remover itens de uma lista. De que maneira eles funcionam de forma diferente?
- O método remove() é mais útil quando você sabe o valor a ser removido, enquanto o operador del é mais útil quando você sabe o índice do valor a ser removido
34. Se a variável spam contiver uma lista, a execução de sort(spam) resultará em uma mensagem de erro. Por quê?
- Porque sort() é um método que precisa ser chamado na própria lista, ou seja, ele não é uma função.
35. Se a variável spam contiver uma lista, qual código reorganizaria os itens em spam em ordem “ASCIIbetical” (ordem alfabética baseada na tabela ASCII)?
- spam.sort()
36. Que código poderíamos executar para que o conteúdo de spam seja classificado em ordem alfabética?
- spam.sort(key=str.lower)

## Para cada um dos exemplos de shell interativo a seguir, determine o que é exibido.
37.

>>> spam = ['cat', 'dog', 'moose']
>>> spam.sort()
>>> print(spam)

- ['cat', 'dog', 'moose']

38.

>>> spam = ['cat', 'dog', 'moose']
>>> spam.sort(reverse=True)
>>> print(spam)
- ['moose', 'dog', 'cat']

39.

>>> spam = [3, 99, 86, 42]
>>> spam.reverse()
>>> print(spam)
- [42, 86, 99, 3]

# Operadores Booleanos de Curto-Circuito
## O Python pode executar expressões com operadores booleanos de forma um pouco mais rápida ao não avaliar o lado direito do operador em determinadas circunstâncias — uma prática conhecida como *short-circuiting* (curto-circuito).

## Para cada uma das expressões a seguir, responda “Hello” se a expressão imprimir "Hello"; responda “Nothing” se ela não imprimir nada. Desconsidere o valor booleano resultante da avaliação da expressão. Você pode encontrar a resposta inserindo a expressão no *shell* interativo.

40. True and print('Hello')
- Hello
41. False and print('Hello')
- Nothing
42. True or print('Hello')
- Nothing
43. False or print('Hello')
- Hello
44. print('Hello') and True
- Hello
45. print('Hello') and False
- Hello
46. print('Hello') or True
- Hello
47. print('Hello') or False
- Hello

# Tipos de Dados Sequenciais
## Listas não são os únicos tipos de dados que representam sequências ordenadas de valores. Por exemplo, strings e listas são, na verdade, semelhantes se você considerar uma string como uma “lista” de caracteres de texto individuais.

48. Liste pelo menos dois tipos de dados de sequência diferentes em Python.
- Lista, tuplas e string
49. Por que a expressão 'Zophie'[1] não resulta em 'Z', se 'Z' é o primeiro caractere da string 'Zophie'?
- Porque o índice [1] não representa o índice do primeiro caractere da string 'Zophie', e sim o segundo caractere da string
50. Qual é o resultado da expressão 'Zophie'[-1]?
- 'e'
51. Qual é o resultado da expressão 'Zophie'[9999]?
- Um erro de índice fora de alcance da lista

# Determine o que cada um dos exemplos de shell interativo a seguir imprime.
52.

>>> for i in 'cat':
...     print(i)
...

- c
  a
  t

53.

>>> for i in [['cat', 'dog'], 'moose']:
...     print(i)
...

- ['cat', 'dog']
  moose

54.

>>> for i in 'moose'[0:3]:
...     print(i)
...
- m
  o
  o

# Referências
## Em Python, variáveis ​​nunca contêm valores. Elas contêm apenas referências a valores. O operador de atribuição `=` copia apenas referências; ele nunca copia valores. Na maior parte do tempo, você não precisa conhecer esses detalhes, mas, às vezes, essas regras simples produzem efeitos surpreendentes, e é importante entender exatamente o que o Python está fazendo. Responda às perguntas a seguir sobre referências e a cópia de objetos mutáveis.