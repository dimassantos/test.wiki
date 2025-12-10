# Exemplos de Payloads e cURL

Substitua `{BASE_URL}` pelo host da API (ex.: `https://api.example.com`), `{TOKEN}` pelo token de autenticação e `:userId` / `:dosageId` pelos IDs reais.

Observações:
- Use header `Authorization: Bearer {TOKEN}` quando autenticado.
- Content-Type: application/json.

----------------------------------------------------------------
1) Marshall — Listar dosagens do usuário
GET {BASE_URL}/asphalt/dosages/marshall/all/:userId

cURL:
```
curl -X GET "{BASE_URL}/asphalt/dosages/marshall/all/USER_ID" \
  -H "Authorization: Bearer {TOKEN}"
```

Resposta (exemplo):
{
  "dosages": [
    { "id": "abc123", "name": "Projeto A", "step": 4, "updatedAt": "2025-12-01T12:00:00Z" }
  ]
}

----------------------------------------------------------------
2) Marshall — Verificar inicialização
POST {BASE_URL}/asphalt/dosages/marshall/verify-init/:userId

Payload:
{
  "name": "Projeto A",
  "materials": ["matId1", "matId2"]
}

cURL:
```
curl -X POST "{BASE_URL}/asphalt/dosages/marshall/verify-init/USER_ID" \
  -H "Authorization: Bearer {TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{"name":"Projeto A","materials":["matId1","matId2"]}'
```

Resposta esperada:
{ "canStart": true, "message": "OK" }

----------------------------------------------------------------
3) Marshall — Calcular granulometria
POST {BASE_URL}/asphalt/dosages/marshall/calculate-granulometry

Payload (exemplo):
{
  "materialMass": 5000,
  "sieveResults": [
    { "sieveName": "19mm", "openingMm": 19, "massRetained": 1200 },
    { "sieveName": "12.5mm", "openingMm": 12.5, "massRetained": 800 },
    { "sieveName": "4.75mm", "openingMm": 4.75, "massRetained": 3000 }
  ],
  "rotationalViscosity": 120
}

cURL:
```
curl -X POST "{BASE_URL}/asphalt/dosages/marshall/calculate-granulometry" \
  -H "Authorization: Bearer {TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "materialMass":5000,
    "sieveResults":[
      {"sieveName":"19mm","openingMm":19,"massRetained":1200},
      {"sieveName":"12.5mm","openingMm":12.5,"massRetained":800},
      {"sieveName":"4.75mm","openingMm":4.75,"massRetained":3000}
    ],
    "rotationalViscosity":120
  }'
```

Resposta (exemplo resumido):
{
  "curve": [{"opening":19,"percentPassing":76},{"opening":12.5,"percentPassing":60},...],
  "percentRetained": [...],
  "notes": "calculation successful"
}

----------------------------------------------------------------
4) Marshall — Salvar dosagem completa
POST {BASE_URL}/asphalt/dosages/marshall/save-marshall-dosage/:userId

Payload (exemplo simplificado):
{
  "name": "Projeto A",
  "userId": "USER_ID",
  "steps": {
    "materials": [...],
    "granulometry": { ... },
    "binderTrial": { ... },
    "volumetrics": { ... },
    "optimumBinder": { ... }
  }
}

cURL:
```
curl -X POST "{BASE_URL}/asphalt/dosages/marshall/save-marshall-dosage/USER_ID" \
  -H "Authorization: Bearer {TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{ "name":"Projeto A","userId":"USER_ID","steps":{ /* ... */ } }'
```

----------------------------------------------------------------
5) Marshall — Excluir dosagem
DELETE {BASE_URL}/asphalt/dosages/marshall/:dosageId

cURL:
```
curl -X DELETE "{BASE_URL}/asphalt/dosages/marshall/DOSAGE_ID" \
  -H "Authorization: Bearer {TOKEN}"
```

----------------------------------------------------------------
6) Superpave — Verificar inicialização
POST {BASE_URL}/asphalt/dosages/superpave/verify-init/:userId

Payload (exemplo):
{ "name": "Projeto Super", "userId": "USER_ID" }

cURL:
```
curl -X POST "{BASE_URL}/asphalt/dosages/superpave/verify-init/USER_ID" \
  -H "Authorization: Bearer {TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{"name":"Projeto Super","userId":"USER_ID"}'
```

----------------------------------------------------------------
7) Superpave — Calcular ensaio de granulometria (step)
POST {BASE_URL}/asphalt/dosages/superpave/calculate-granulometry-essay-data

Payload (Calc_Superpave_GranulometryEssay_Dto exemplo):
{
  "materialMass": 5000,
  "tableData": [
    { "sieveName": "19mm", "openingMm": 19, "percentPassed": 76, "percentRetained": 24 },
    { "sieveName": "12.5mm", "openingMm": 12.5, "percentPassed": 60, "percentRetained": 40 }
  ],
  "bottom": 0.5
}

cURL:
```
curl -X POST "{BASE_URL}/asphalt/dosages/superpave/calculate-granulometry-essay-data" \
  -H "Authorization: Bearer {TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "materialMass":5000,
    "tableData":[
      {"sieveName":"19mm","openingMm":19,"percentPassed":76,"percentRetained":24},
      {"sieveName":"12.5mm","openingMm":12.5,"percentPassed":60,"percentRetained":40}
    ],
    "bottom":0.5
  }'
```

Resposta (exemplo):
{
  "granulometricCurve": [...],
  "viscosity": 115,
  "validation": { "ok": true }
}

----------------------------------------------------------------
8) Superpave — Salvar granulometria
POST {BASE_URL}/asphalt/dosages/superpave/save-granulometry-essay-data/:userId

Payload:
{
  "userId":"USER_ID",
  "granulometryResult": { /* resultado retornado do cálculo */ },
  "rawData": { /* tableData e demais inputs */ }
}

cURL:
```
curl -X POST "{BASE_URL}/asphalt/dosages/superpave/save-granulometry-essay-data/USER_ID" \
  -H "Authorization: Bearer {TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{ "userId":"USER_ID","granulometryResult":{/*...*/},"rawData":{/*...*/} }'
```

----------------------------------------------------------------
9) Superpave — Obter composição granulométrica
POST {BASE_URL}/asphalt/dosages/superpave/get-granulometric-composition-data

Payload (exemplo):
{
  "dnitBand": "DNIT-1",
  "aggregates": [
    {"id":"agg1","percentage":50},
    {"id":"agg2","percentage":50}
  ],
  "granulometryCurve": [ /* from previous step */ ]
}

cURL:
```
curl -X POST "{BASE_URL}/asphalt/dosages/superpave/get-granulometric-composition-data" \
  -H "Authorization: Bearer {TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{ "dnitBand":"DNIT-1","aggregates":[{"id":"agg1","percentage":50},{"id":"agg2","percentage":50}],"granulometryCurve":[/*...*/] }'
```

Resposta (exemplo):
{
  "composition": [ { "aggregateId":"agg1", "percent":50 }, ... ],
  "consolidatedCurve": [...]
}

----------------------------------------------------------------
10) Superpave — Salvar dosagem final
POST {BASE_URL}/asphalt/dosages/superpave/save-superpave-dosage/:userId

Payload (resumo):
{
  "name":"Projeto Super",
  "userId":"USER_ID",
  "steps": { /* todos os passos consolidados */ }
}

cURL:
```
curl -X POST "{BASE_URL}/asphalt/dosages/superpave/save-superpave-dosage/USER_ID" \
  -H "Authorization: Bearer {TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{ "name":"Projeto Super","userId":"USER_ID","steps":{/*...*/}}'
```

----------------------------------------------------------------
Dicas rápidas
- Teste endpoints de cálculo com datasets pequenos antes de usar dados reais.
- Versões dos endpoints podem exigir outros campos; se houver DTOs no backend, siga-os estritamente.
- Para debug, salve requisições/respostas completas (payloads e headers) e envie para logs.

Se quiser, eu:
- adapto esses exemplos para Postman (collection JSON),
- gero arquivos WIKI/Marshall.md, WIKI/Superpave.md e WIKI/Examples.md prontos para commit (posso apresentar o conteúdo como aqui e, se autorizado, tentar criar os arquivos no repositório novamente).  
Diga qual formato prefere (Postman/Insomnia JSON, ou eu tento criar os arquivos no repo).