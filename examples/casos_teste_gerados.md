# Casos de Teste Gerados — FiscalTest AI

## 1. Identificação

| Informação | Descrição |
|---|---|
| Projeto | FiscalTest AI |
| Funcionalidade | Importação e validação de XML de NF-e de entrada |
| Ferramenta de IA | Google Gemini |
| Versão do prompt | Refinada — segunda execução |
| Total de cenários | 10 |
| Regras de negócio contempladas | RN01 a RN07 |

## 2. Classificação dos cenários

Os casos foram organizados conforme sua finalidade:

- **Executáveis em nível conceitual:** possuem uma condição de validação identificável, mas ainda podem depender de definições técnicas para execução real.
- **Pendentes de esclarecimento:** dependem de critérios, parâmetros ou comportamentos que não foram documentados.

A classificação não representa aprovação funcional dos testes.

## 3. Casos de teste

### CT-01 — Importação e validação de XML de NF-e válido

**Tipo:** Feliz

**Regra relacionada:** RN01, RN02, RN03, RN04, RN05, RN06 e RN07.

**Pré-condições:**
- XML de NF-e de entrada disponível.
- Documento com estrutura compatível com o padrão esperado.
- Chave de acesso válida.
- Autorização de uso na SEFAZ.
- Documento ainda não importado.
- Emitente cadastrado no ERP.
- Valores consistentes.
- Dados fiscais em conformidade com os parâmetros tributários.

**Passos:**
1. Disponibilizar o XML no ERP.
2. Submeter o documento ao processamento.
3. Aguardar a execução das validações previstas.
4. Verificar o resultado do processamento.

**Resultado esperado:**

O sistema deve concluir o processamento do documento quando todas as regras de negócio forem atendidas.

**Status:** Cenário candidato. A próxima etapa do processo fiscal e o comportamento final de disponibilização precisam ser confirmados.

---

### CT-02 — Documento XML já importado anteriormente

**Tipo:** Alternativo

**Regra relacionada:** RN04.

**Pré-condições:**
- Documento XML já importado anteriormente no ERP.
- Arquivo disponível para uma nova tentativa de importação.

**Passos:**
1. Disponibilizar novamente o XML no ERP.
2. Submeter o documento ao processamento.
3. Verificar a identificação de importação anterior.

**Resultado esperado:**

O sistema deve identificar que o documento já foi importado anteriormente.

**Status:** Pendente. O critério de identificação de duplicidade e o tratamento esperado precisam ser definidos.

---

### CT-03 — XML com estrutura incompatível com o padrão NF-e

**Tipo:** Erro / Validação

**Regra relacionada:** RN01.

**Pré-condições:**
- Arquivo XML disponível.
- Estrutura incompatível com o padrão NF-e esperado pelo sistema.

**Passos:**
1. Disponibilizar o arquivo XML no ERP.
2. Submeter o documento à validação.
3. Verificar o resultado da análise estrutural.

**Resultado esperado:**

O sistema deve identificar a incompatibilidade estrutural e não considerar o documento validado conforme a RN01.

**Status:** Cenário candidato. Os critérios técnicos de estrutura e compatibilidade precisam ser especificados.

---

### CT-04 — Chave de acesso com formato inválido

**Tipo:** Erro / Validação

**Regra relacionada:** RN02.

**Pré-condições:**
- XML com estrutura compatível com o padrão esperado.
- Chave de acesso em formato inválido.

**Passos:**
1. Disponibilizar o XML no ERP.
2. Submeter o documento à validação.
3. Verificar a análise da chave de acesso.

**Resultado esperado:**

O sistema deve identificar que a chave de acesso não atende aos critérios de validação definidos na RN02.

**Status:** Cenário candidato. Os critérios exatos de validação da chave precisam ser documentados.

---

### CT-05 — NF-e sem autorização de uso na SEFAZ

**Tipo:** Erro / Validação

**Regra relacionada:** RN03.

**Pré-condições:**
- XML com estrutura compatível.
- Chave de acesso válida.
- Documento sem autorização de uso na SEFAZ.

**Passos:**
1. Disponibilizar o XML no ERP.
2. Submeter o documento à validação.
3. Verificar a consulta ou verificação da autorização de uso.

**Resultado esperado:**

O sistema deve identificar a ausência de autorização de uso na SEFAZ.

**Status:** Cenário candidato. Os estados considerados válidos e o comportamento esperado diante da ausência de autorização precisam ser definidos.

---

### CT-06 — Emitente sem cadastro válido no ERP

**Tipo:** Erro / Validação

**Regra relacionada:** RN05.

**Pré-condições:**
- XML com estrutura e chave válidas.
- Documento autorizado na SEFAZ.
- Emitente sem cadastro válido no ERP.

**Passos:**
1. Disponibilizar o XML no ERP.
2. Submeter o documento à validação.
3. Verificar a situação cadastral do emitente.

**Resultado esperado:**

O sistema deve identificar que o emitente não atende aos critérios de cadastro válido definidos na RN05.

**Status:** Pendente. Os requisitos necessários para caracterizar um cadastro válido precisam ser especificados.

---

### CT-07 — Inconsistência nos valores da NF-e

**Tipo:** Erro / Validação

**Regra relacionada:** RN06.

**Pré-condições:**
- XML com estrutura e chave válidas.
- Documento autorizado na SEFAZ.
- Emitente com cadastro válido.
- Informações de valores que apresentem inconsistência conforme critérios definidos.

**Passos:**
1. Disponibilizar o XML no ERP.
2. Submeter o documento à validação.
3. Verificar a consistência dos valores.

**Resultado esperado:**

O sistema deve identificar divergências conforme os critérios de consistência definidos na RN06.

**Status:** Pendente. Os campos comparados, cálculos, arredondamentos e tolerâncias precisam ser documentados.

---

### CT-08 — Dados fiscais em desacordo com parâmetros tributários

**Tipo:** Erro / Validação

**Regra relacionada:** RN07.

**Pré-condições:**
- Parâmetros tributários previamente configurados no ERP.
- XML com dados fiscais divergentes dos critérios configurados.

**Passos:**
1. Disponibilizar o XML no ERP.
2. Submeter o documento à validação.
3. Verificar a conformidade dos dados fiscais com os parâmetros tributários.

**Resultado esperado:**

O sistema deve identificar a divergência entre os dados fiscais e os critérios tributários definidos na RN07.

**Status:** Pendente. Os parâmetros tributários e os critérios de conformidade precisam ser detalhados.

---

### CT-09 — Falha técnica durante a comunicação com a SEFAZ

**Tipo:** Erro / Falha técnica

**Regra relacionada:** RN03.

**Pré-condições:**
- XML com estrutura e chave de acesso válidas.
- Ocorrência de falha técnica durante a verificação de autorização na SEFAZ.

**Passos:**
1. Disponibilizar o XML no ERP.
2. Submeter o documento à validação.
3. Simular ou provocar uma falha de comunicação durante a consulta externa.
4. Verificar o resultado da operação.

**Resultado esperado:**

A falha de comunicação deve ser diferenciada de uma resposta que indique ausência de autorização da NF-e.

**Status:** Pendente. O comportamento de contingência, retentativa e tratamento da falha técnica precisa ser definido.

---

### CT-10 — Testes de borda para tamanho de arquivo e limites numéricos

**Tipo:** Borda

**Regras relacionadas:** RN01, RN06 e RN07.

**Pré-condições:**
- Limites mínimos e máximos de tamanho de arquivo documentados.
- Critérios de tolerância e arredondamento definidos.
- Limites numéricos aplicáveis às regras de negócio especificados.

**Passos:**
1. Identificar os limites documentados.
2. Preparar arquivos e dados nos limites estabelecidos.
3. Executar testes nos valores-limite.
4. Executar testes imediatamente abaixo e acima dos limites, quando aplicável.
5. Registrar os resultados.

**Resultado esperado:**

O sistema deve apresentar comportamento compatível com os limites e critérios formalmente definidos.

**Status:** Pendente. Não é possível estabelecer valores concretos enquanto os limites não estiverem documentados.

## 4. Considerações finais

Os dez cenários demonstram a capacidade do FiscalTest AI de transformar uma descrição funcional em uma estrutura organizada de testes, relacionando os cenários às regras de negócio identificadas.

A análise também evidencia que a geração de casos de teste não depende exclusivamente da qualidade do prompt. A clareza e a completude dos requisitos são fundamentais para que os cenários possam ser executados e validados.

Os casos apresentados são resultados de uma geração assistida por IA e devem passar por revisão humana antes de sua utilização em um ambiente real de testes.

**Observação:** este documento representa a segunda execução do experimento, utilizando o prompt refinado.