# Modelo de solicitação de TDD

Copie o bloco, preencha e envie com o código envolvido. O que não souber pode ficar em branco.

```
PROJETO: [nome]
TIPO: [ ] Funcionalidade nova  [ ] Correção de defeito  [ ] Mudança de regra

COMPORTAMENTO DESEJADO OU DEFEITO:
[o que o sistema deve fazer, ou o que acontece hoje e o que deveria acontecer]

REGRAS E LIMITES CONHECIDOS:
[mínimos, máximos, campos obrigatórios, mensagens de erro]

LINGUAGEM E FERRAMENTA DE TESTE: [ex.: Java 14, JUnit 5 e Mockito]
CÓDIGO ENVOLVIDO: [cole ou anexe os arquivos]
TESTES QUE JÁ EXISTEM: [cole, anexe ou "nenhum"]

TÉCNICAS (marque as que quiser, ou só a primeira opção):
[ ] Não sei: sugerir as mais adequadas
Escolha dos casos:
[ ] Particionamento de equivalência  [ ] Análise de valor limite
[ ] Tabela de decisão  [ ] Transição de estado  [ ] Caso de uso  [ ] Pares (pairwise)
[ ] Cobertura de instruções  [ ] Cobertura de decisões  [ ] Cobertura de condições (MC/DC)
[ ] Suposição de erro  [ ] Checklist  [ ] Exploratório
Condução do ciclo:
[ ] Implementação óbvia  [ ] Fake it  [ ] Triangulação
[ ] Inside-out  [ ] Outside-in  [ ] ATDD / BDD  [ ] Caracterização
Reforço:
[ ] Parametrizado  [ ] Propriedades  [ ] Mutação  [ ] Regressão
NÍVEL: [ ] Unidade  [ ] Integração  [ ] API  [ ] Ponta a ponta  [ ] Sugerir

QUEM EXECUTA OS TESTES: [ ] A IA  [ ] Eu, e envio a saída
COMANDO DE EXECUÇÃO: [ex.: mvn clean test]
DATA: [dd/mm/aaaa]
```

## Exemplo preenchido

```
PROJETO: API de estoque
TIPO: [x] Correção de defeito

COMPORTAMENTO DESEJADO OU DEFEITO:
As rotas de entrada e saída de estoque aceitam quantidade negativa.
Deveriam responder com erro 400.

REGRAS E LIMITES CONHECIDOS:
Quantidade de 1 a 100, obrigatória.

LINGUAGEM E FERRAMENTA DE TESTE: Java 14, JUnit 5, Mockito e MockMvc
CÓDIGO ENVOLVIDO: QuantityDTO.java, BeerController.java
TESTES QUE JÁ EXISTEM: BeerControllerTest.java

TÉCNICAS:
[x] Análise de valor limite  [x] Suposição de erro
[x] Implementação óbvia  [x] Parametrizado  [x] Regressão
NÍVEL: [x] API

QUEM EXECUTA OS TESTES: [x] Eu, e envio a saída
COMANDO DE EXECUÇÃO: mvn clean test
DATA: 22/12/2026
```
