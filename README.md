\# Testes de API — Swagger PetStore



Projeto acadêmico de testes de API REST utilizando Postman, Newman e Newman HTML Extra.

\## Aluno(s)


Davi de Souza Santos Barbosa.



\## 1. Objetivo



Validar as operações CRUD do módulo Pet da API Swagger PetStore, verificando respostas HTTP, integridade dos dados e comportamento diante de requisições inválidas.



\## 2. Tecnologias utilizadas



\- \*\*Postman:\*\* criação e organização das requisições e asserções.

\- \*\*Newman 6.2.3:\*\* execução automatizada da coleção.

\- \*\*Newman HTML Extra 1.23.1:\*\* geração de relatórios visuais.

\- \*\*Node.js / npm:\*\* ambiente de execução e gerenciamento de dependências.



\## 3. API utilizada



\- Base URL: `https://petstore.swagger.io/v2`

\- Documentação: https://petstore.swagger.io/#/

\- Módulo: Pet.



\## 4. Casos de teste



| ID | Caso de teste | Resultado |

|---|---|---|

| CT01 | Cadastrar Pet | PASSED |

| CT02 | Consultar Pet | PASSED |

| CT03 | Atualizar Pet | PASSED |

| CT04 | Excluir Pet | PASSED |

| CT08 | Cadastrar múltiplos Pets | PASSED |

| CT05 | Consultar Pet inexistente | PASSED |

| CT06 | Consultar Pet excluído | PASSED |

| CT07 | Cadastrar dados incompletos | FAILED |



\## 5. Resultados da execução



Execução realizada pelo Newman em 17/12/2026.



\- Requisições executadas: 8

\- Total de asserções: 18

\- Asserções aprovadas: 17

\- Asserções reprovadas: 1

\- Duração total: 2,4 segundos

\- Tempo médio de resposta: 230 ms.



Taxa de aprovação das asserções: \*\*94,44%\*\*.



\### Análise da falha — CT07



O teste enviou uma requisição com dados incompletos, esperando que a API retornasse HTTP 400 ou 405.



Entretanto, a API respondeu HTTP 200 OK.



A divergência provocou a reprovação da asserção. O resultado foi mantido para documentar o comportamento observado da API em relação à expectativa definida no teste.



\## 6. Estrutura do projeto



```text

PETSTORE-POSTMAN-TESTS/

├── docs/

├── postman/

│   └── TESTES PETSTORE.postman\_collection.json

├── reports/

│   ├── relatorio.html

│   ├── resultado.json

│   └── resultado.xml

├── node\_modules/

├── package.json

├── package-lock.json

├── .gitignore

└── README.md

```



\## 7. Como executar



Instale as dependências:



```bash

npm install

```



Execute a coleção:



```bash

npx newman run "postman/TESTES PETSTORE.postman\_collection.json"

```



Gere os relatórios:



```bash

npx newman run "postman/TESTES PETSTORE.postman\_collection.json" -r cli,htmlextra,json,junit --reporter-htmlextra-export "reports/relatorio.html" --reporter-json-export "reports/resultado.json" --reporter-junit-export "reports/resultado.xml"

```



\## 8. Relatórios



Os resultados detalhados podem ser consultados na pasta `reports/`:



\- `relatorio.html`: dashboard visual da execução.

\- `resultado.json`: dados estruturados.

\- `resultado.xml`: relatório compatível com ferramentas que utilizam JUnit XML.



\## 9. Considerações finais



A atividade permitiu aplicar conceitos de testes de API REST, validação de respostas HTTP, asserções automatizadas e execução por linha de comando.



A integração entre Postman e Newman possibilitou repetir os testes e gerar evidências documentais da execução, incluindo a identificação de divergências entre o comportamento observado da API e os resultados esperados.

