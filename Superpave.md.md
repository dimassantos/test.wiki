# Superpave — Documentação da Dosagem

Base URL: `{BASE_URL}/asphalt/dosages/superpave`

Resumo
- Estrutura em submódulos por etapas (inicialização, granulometria, compactação, cálculos complementares, conclusão).
- Permite salvar progresso parcial (CreatePartialSuperpave / SaveStep).
- DTOs validam formato e tipos (ex.: Calc_Superpave_GranulometryEssay_Dto, SuperpaveStep3Dto).

Principais endpoints
- POST `/verify-init/:userId` — verifica possibilidade de iniciar dosagem.
- POST `/save-initial-binder-step/:userId` — salva dados iniciais do ligante.
- POST `/calculate-granulometry-essay-data` — calcula ensaio de granulometria.
- POST `/save-granulometry-essay-data/:userId` — persiste ensaio de granulometria.
- POST `/get-granulometric-composition-data` — retorna composição granulométrica.
- POST `/get-first-compression-specific-masses` — massas específicas para 1ª compactação.
- POST `/get-first-compression-parameters` — parâmetros da 1ª compactação.
- POST `/save-first-compression-step/:userId` — salva 1ª compactação.
- POST `/get-second-compression-percentage-data` — dados percentuais da 2ª compactação.
- POST `/save-second-compression-data-step/:userId` — salva 2ª compactação.
- POST `/calculate-step-5-data` — cálculos volumétricos intermediários.
- POST `/calculate-step-7-gmm` — calcula GMM.
- POST `/calculate-step-9-rice-test` — executa Rice test.
- POST `/save-superpave-dosage/:userId` — salva dosagem final.

DTOs importantes (resumo)
- Calc_Superpave_GranulometryEssay_Dto
  - materialMass: number (obrigatório)
  - tableData: array<{ sieveName, openingMm, percentPassed, percentRetained }> (obrigatório)
  - bottom: number (obrigatório)
- SuperpaveStep3Dto
  - dnitBand: string (obrigatório)
  - aggregates: array<object> (obrigatório)

Fluxo típico (exemplo)
- Step 0: submitGeneralData (cria entrada preliminar / valida duplicidade).
- Step 1: validações locais (massa, %).
- Step 1→2: calculateGranulometryEssayData (backend calcula e retorna resultados).
- Step 2: submitGranulometryEssayData (salva passo 2).
- Step 3: getGranulometricCompositionData (backend retorna composição consolidada).

Boas práticas
- Garantir correspondência de formatos entre front DTOs e backend DTOs.
- Salvar estado parcial frequentemente para evitar perda de progresso.
- Testes automatizados para os cálculos críticos.

Referência de exemplos de payload e cURL: WIKI/Examples.md