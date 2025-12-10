# Marshall — Documentação do Módulo de Dosagens Marshall

Última atualização: 2025-12-10

Sumário
- Visão Geral
- Base URL
- Controller: Endpoints por Submódulo
  - Inicialização da Dosagem
  - Composição Granulométrica
  - Ensaio com Ligante
  - Massa Específica e Densidade Máxima
  - Parâmetros Volumétricos
  - Teor Ótimo de Ligante
  - Confirmação Final
  - Finalização da Dosagem
- Relação Controller ↔ Frontend
- Serviço: marshallDosageService.ts
- Observações e Próximos Passos

---

## Visão Geral
O módulo "Marshall" gerencia o fluxo de criação, verificação, cálculo e salvamento de dosagens Marshall, cobrindo desde a inicialização até a finalização e confirmação dos resultados. Cada etapa do processo possui endpoints dedicados no backend que são acionados pelo frontend conforme o usuário avança no fluxo.

## Base URL
Todos os endpoints começam com:
`/asphalt/dosages/marshall`

---

## Controller: Endpoints por Submódulo
A seguir estão os endpoints organizados por submódulo, com o método HTTP, rota e descrição resumida.

### 1. Inicialização da Dosagem
Descrição: Endpoints para listar, criar, verificar e abrir dosagens associadas ao usuário.

| Método | URL | Descrição |
|---|---:|---|
| GET | /all/:userId | Retorna todas as dosagens Marshall associadas a um usuário. |
| POST | /verify-init/:userId | Verifica se é possível iniciar uma nova dosagem com os dados enviados (pré-validações). |
| GET | /material-selection/:userId | Lista materiais do usuário que possuem os ensaios necessários para iniciar a dosagem. |
| GET | /:dosageId | Retorna os dados completos de uma dosagem pelo ID (uso para abrir/editar uma dosagem existente). |
| POST | /save-material-selection-step/:dosageId | Salva a escolha de materiais na etapa inicial da dosagem. |

### 2. Composição Granulométrica
Descrição: Endpoints para obter dados iniciais, calcular e salvar a composição granulométrica.

| Método | URL | Descrição |
|---|---:|---|
| POST | /step-3-data | Retorna os dados iniciais necessários para a etapa 3 (composição granulométrica). |
| POST | /calculate-granulometry | Calcula os dados de granulometria a partir dos insumos fornecidos. |
| POST | /save-granulometry-composition-step/:userId | Salva os resultados da etapa 3 para o usuário/dosagem. |

### 3. Ensaio com Ligante
Descrição: Cálculo e salvamento do ensaio que envolve o ligante (binder trial).

| Método | URL | Descrição |
|---|---:|---|
| POST | /calculate-step-4-data | Calcula os dados de ensaio com ligante (etapa 4). |
| POST | /save-binder-trial-step/:userId | Salva os dados da etapa de ensaio com ligante. |

### 4. Massa Específica e Densidade Máxima
Descrição: Endpoints para índices de massa específica, DMT, GMM e ensaio de Rice.

| Método | URL | Descrição |
|---|---:|---|
| POST | /get-specific-mass-indexes | Retorna índices de massa específica para os agregados utilizados. |
| POST | /calculate-step-5-dmt-data | Calcula dados de DMT (massa específica aparente da mistura). |
| POST | /calculate-step-5-gmm-data | Calcula dados de GMM (massa específica máxima teórica). |
| POST | /calculate-step-5-rice-test | Calcula o resultado do ensaio de Rice (densidade máxima da mistura). |
| POST | /save-maximum-mixture-density-step/:userId | Salva os dados da densidade máxima da mistura. |

### 5. Parâmetros Volumétricos
Descrição: Definição e persistência dos parâmetros volumétricos da mistura.

| Método | URL | Descrição |
|---|---:|---|
| POST | /set-step-6-volumetric-parameters | Define / calcula parâmetros volumétricos baseados nos dados anteriores. |
| POST | /save-volumetric-parameters-step/:userId | Salva os parâmetros volumétricos finais. |

### 6. Teor Ótimo de Ligante
Descrição: Cálculo e apresentação do teor ótimo e parâmetros esperados.

| Método | URL | Descrição |
|---|---:|---|
| POST | /set-step-7-optimum-binder | Calcula o teor ótimo de ligante. |
| POST | /step-7-plot-dosage-graph | Gera dados para o gráfico de dosagem com o ótimo teor. |
| POST | /step-7-get-expected-parameters | Retorna parâmetros esperados para comparação (critério de aceitação). |
| POST | /save-optimum-binder-content-step/:userId | Salva os dados do teor ótimo de ligante. |

### 7. Confirmação Final
Descrição: Endpoints para confirmar valores finais antes da finalização.

| Método | URL | Descrição |
|---|---:|---|
| POST | /confirm-specific-gravity | Confirma a massa específica na etapa final. |
| POST | /confirm-volumetric-parameters | Confirma os parâmetros volumétricos finais. |
| POST | /save-confirmation-compression-data-step/:userId | Salva os dados de compressão/confirmações finais. |

### 8. Finalização da Dosagem
Descrição: Persistência final e remoção de dosagens.

| Método | URL | Descrição |
|---|---:|---|
| POST | /save-marshall-dosage/:userId | Salva a dosagem Marshall completa no banco de dados. |
| DELETE | /:dosageId | Exclui uma dosagem Marshall pelo ID. |

---

## Como o Controller se relaciona com o Frontend
![url base](https://github.com/dimassantos/test/blob/main/wiki/imgs/basemarshall00.png)
- O Controller expõe os endpoints acima e delega a lógica ao Service correspondente.
- No frontend, cada etapa do fluxo (wizard/steps) chama o endpoint apropriado para obter dados, realizar cálculos ou persistir resultados.
- Exemplos de fluxo:
![url base](https://github.com/dimassantos/test/blob/main/wiki/imgs/basemarshall01.png)
  - Ao abrir a lista de dosagens, o frontend chama GET /all/:userId.
![url base](https://github.com/dimassantos/test/blob/main/wiki/imgs/basemarshall.png)
  - Ao iniciar uma nova dosagem, o frontend valida com POST /verify-init/:userId, seleciona materiais com /material-selection e salva a seleção com /save-material-selection-step/:dosageId.
  - Em cada etapa subsequente (granulometria, binder, volumetria, etc.), o frontend usa os endpoints de cálculo e gravação listados acima.
- O backend deve retornar respostas padronizadas (ex.: { success: boolean, data: any, errors?: [] }) para simplificar o tratamento no frontend.

---

## Serviço: marshallDosageService.ts
Arquivo responsável por operações simples de criação/consulta/exclusão de dosagens no backend. Métodos expostos (resumo):

- createMarshallDosage(data): cria uma nova dosagem e retorna o registro criado.
- deleteMarshallDosage(id): exclui a dosagem pelo ID.
- getMarshallDosageByUserId(userId): lista dosagens do usuário.
- getMarshallDosage(dosageId): obtém dados completos de uma dosagem pelo ID.

Observação: A lógica de etapas detalhadas (cálculos de granulometria, GMM/DMT/Rice, cálculo do teor ótimo, etc.) pode estar em serviços separados ou em módulos utilitários invocados pelo controller principal.

---

## Observações e Próximos Passos
- Revisar as respostas de API para garantir consistência (codes HTTP, payloads e tratamento de erros).
- Adicionar exemplos de payloads de request/response para cada endpoint (padrão JSON).
- Incluir testes automatizados para endpoints críticos (calcular granulometria, cálculo de teor ótimo e salvamento final).
- Se desejar, eu posso:
  - Gerar exemplos de request/response para cada rota.
  - Criar um arquivo de spec (OpenAPI/Swagger) baseado nesses endpoints.
  - Atualizar a documentação com screenshots ou mapeamento direto para o código (controllers/services) do repositório.
