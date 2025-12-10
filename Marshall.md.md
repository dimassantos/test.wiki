# Marshall — Documentação da Dosagem

Base URL: `{BASE_URL}/asphalt/dosages/marshall`

Resumo
- Fluxo composto por passos (1 a 8). Cada passo tem endpoints próprios para cálculo, validação e persistência.
- Projetado para salvar dosagens parciais e permitir retomada.
- Controller → Service → Repository (Mongoose/MongoDB).

Principais endpoints
- GET `/all/:userId` — lista todas as dosagens do usuário.
- POST `/verify-init/:userId` — verifica se é possível iniciar uma nova dosagem.
- GET `/material-selection/:userId` — lista materiais do usuário aptos (com ensaios).
- GET `/:dosageId` — obtém dos dados completos de uma dosagem.
- POST `/save-material-selection-step/:userId` — salva seleção de materiais (step).
- POST `/step-3-data` — retorna dados iniciais para etapa 3.
- POST `/calculate-granulometry` — calcula granulometria.
- POST `/save-granulometry-composition-step/:userId` — salva etapa 3.
- POST `/calculate-step-4-data` — calcula ensaio com ligante (step 4).
- POST `/save-binder-trial-step/:userId` — salva step 4.
- POST `/get-specific-mass-indexes` — índices de massa específica para agregados.
- POST `/calculate-step-5-dmt-data` — calcula DMT.
- POST `/calculate-step-5-gmm-data` — calcula GMM.
- POST `/calculate-step-5-rice-test` — calcula Rice test.
- POST `/save-maximum-mixture-density-step/:userId` — salva dados de densidade máxima.
- POST `/set-step-6-volumetric-parameters` — define parâmetros volumétricos.
- POST `/save-volumetric-parameters-step/:userId` — salva parâmetros volumétricos.
- POST `/set-step-7-optimum-binder` — calcula teor ótimo de ligante.
- POST `/step-7-plot-dosage-graph` — gera gráfico de dosagem.
- POST `/save-optimum-binder-content-step/:userId` — salva teor ótimo.
- POST `/confirm-specific-gravity` — confirma massa específica final.
- POST `/confirm-volumetric-parameters` — confirma parâmetros volumétricos finais.
- POST `/save-confirmation-compression-data-step/:userId` — salva dados de compressão final.
- POST `/save-marshall-dosage/:userId` — salva dosagem completa.
- DELETE `/:dosageId` — exclui dosagem.

Service resumido (marshallDosageService.ts)
- createMarshallDosage(data)
- deleteMarshallDosage(id)
- getMarshallDosageByUserId(userId)
- getMarshallDosage(dosageId)

Boas práticas
- Validar DTOs tanto no front quanto no backend.
- Salvar dosagens parciais (permite retomada).
- Atualizar store frontend após cada resposta de persistência.

Referência de exemplos de payload e cURL: WIKI/Examples.md