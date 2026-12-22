# TDD Assistido por IA

Prompt que conduz ciclos de TDD (Test-Driven Development) e gera um documento curto ligando requisito, caso de teste e código. Serve para qualquer linguagem.

## O que é TDD

É escrever o teste antes do código, em três passos:

| Passo | O que acontece |
|---|---|
| 🔴 Vermelho | O teste é escrito e falha |
| 🟢 Verde | O código mínimo faz o teste passar |
| 🔵 Refatorar | O código melhora e os testes continuam passando |

## O que o prompt faz

1. **Entende o pedido** e escreve os requisitos (RF)
2. **Monta a lista de testes** (CT) com as técnicas adequadas, antes de qualquer código
3. **Conduz cada ciclo**, um comportamento por vez
4. **Gera o `TDD.md`** com requisitos, testes, ciclos, rastreabilidade e resultado

## Técnicas disponíveis

| Finalidade | Técnicas |
|---|---|
| **Escolher os casos** | Equivalência, valor limite, tabela de decisão, transição de estado, caso de uso, pares, cobertura de código, suposição de erro, checklist, exploratório |
| **Conduzir o ciclo** | Implementação óbvia, fake it, triangulação, inside-out, outside-in, ATDD/BDD, caracterização |
| **Isolar dependências** | Dummy, stub, mock, spy, fake |
| **Definir o nível** | Unidade, integração, API, ponta a ponta |
| **Fortalecer os testes** | Parametrizado, propriedades, mutação, regressão |

Não precisa conhecer todas: marque "Não sei" no formulário e a IA sugere as adequadas, com o motivo.

## Arquivos

```
prompt.md               # Prompt completo
modelo-solicitacao.md   # Formulário para preencher, com exemplo
README.md               # Este arquivo
```

## Como usar

1. **Cole o `prompt.md`** nas instruções de um projeto ou como primeira mensagem.
2. **Preencha o `modelo-solicitacao.md`** e envie com o código envolvido.
3. **Aprove a lista de testes.** É o momento de corrigir regras e incluir casos.
4. **Acompanhe os ciclos.** Se a IA não puder executar os testes, rode o comando e envie a saída.
5. **Peça `/doc`** para gerar o `TDD.md`.

## Comandos

| Comando | Função |
|---|---|
| `/tecnicas` | Sugere técnicas para o caso, com o motivo |
| `/lista` | Lista de testes atualizada |
| `/proximo` | Inicia o próximo ciclo |
| `/explicar` | Explica o último passo para iniciantes |
| `/doc` | Gera ou atualiza o `TDD.md` |
| `/revisar` | Aponta lacunas em testes já existentes |

## Exemplo real

Correção de um defeito em uma API de estoque, que aceitava quantidade negativa:

- [TDD.md gerado](https://github.com/Miguelee11/testes-unitarios-api-estoque/blob/master/TDD.md)
- Commits do ciclo: [🔴 vermelho](https://github.com/Miguelee11/testes-unitarios-api-estoque/commit/08cc88c), [🟢 verde](https://github.com/Miguelee11/testes-unitarios-api-estoque/commit/4e13747) e [🔵 refatorar](https://github.com/Miguelee11/testes-unitarios-api-estoque/commit/94e3558)

## Cuidados embutidos no prompt

- Não declara que um teste passou sem execução comprovada
- Não apaga nem enfraquece teste para chegar ao verde
- Marca regra deduzida como "Inferido — requer confirmação"

## Limitações

- A IA pode errar no código ou na regra: revise a lista de testes e o resultado.
- Sem acesso para executar código, o ciclo depende da saída enviada por você.
- Não envie código confidencial, senhas ou dados reais sem autorização.
