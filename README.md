# Raízes do Nordeste – Testes de QA

Projeto Multidisciplinar – Trilha Qualidade de Software

Aluna: Nadine Cirino Santos de Souza – RU: 4960058

## Conteúdo do repositório
| Arquivo | Descrição |
|---|---|
| `raizes_nordeste_testes_qa.postman_collection.json` | Coleção do Postman com 5 casos de teste |
| `CT02_item_sem_estoque.png` | Evidência – item sem estoque (HTTP 409) |
| `CT03_pagamento_aprovado.png` | Evidência – pagamento aprovado (HTTP 200) |
| `CT04_pagamento_recusado.png` | Evidência – pagamento recusado (HTTP 402) |
| `CT05_falha_gateway.png` | Evidência – falha/timeout no gateway (HTTP 504) |
| `CT08_acesso_sem_permissao.png` | Evidência – acesso negado (HTTP 403) |

## Como reproduzir os testes
1. Importe o arquivo `.json` no Postman (Import > selecione o arquivo).
2. Crie um Mock Server a partir da coleção.
3. Selecione o ambiente do mock e clique em **Send** em cada requisição.

## Observação
O gateway de pagamento é simulado (mock), conforme o escopo da atividade.
