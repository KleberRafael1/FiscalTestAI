# Metodologia — FiscalTest AI

## 1. Visão geral

O FiscalTest AI utiliza Engenharia de Prompt para orientar uma Inteligência Artificial Generativa na criação de casos de teste a partir de descrições de funcionalidades e regras de negócio.

A metodologia está organizada em etapas sequenciais, permitindo avaliar e aprimorar o prompt ao longo do desenvolvimento.

## 2. Etapas do processo

### Etapa 1 — Descrição da funcionalidade

Definir a funcionalidade que será testada, o sistema em que está inserida, o perfil do usuário e o fluxo principal de execução.

### Etapa 2 — Identificação das regras de negócio

Documentar as validações, restrições, permissões, limites e comportamentos esperados da funcionalidade.

### Etapa 3 — Construção do prompt

Consolidar as informações em instruções estruturadas, definindo os tipos de teste, a quantidade de cenários e o formato da resposta.

### Etapa 4 — Execução com Inteligência Artificial

Submeter o prompt a um modelo de IA Generativa para produzir os casos de teste.

### Etapa 5 — Avaliação dos resultados

Analisar os cenários gerados considerando:

- Cobertura das regras de negócio.
- Presença de caminhos felizes e alternativos.
- Identificação de erros e validações.
- Qualidade dos cenários de borda.
- Clareza dos passos de execução.
- Objetividade dos resultados esperados.
- Identificação de informações ambíguas.

### Etapa 6 — Refinamento do prompt

Identificar instruções insuficientes, corrigir ambiguidades e aprimorar o prompt para aumentar a consistência dos resultados.

### Etapa 7 — Documentação

Registrar a versão final do prompt, os casos gerados, os critérios de avaliação e as melhorias realizadas.

## 3. Critérios de qualidade

Os casos de teste serão avaliados considerando os seguintes critérios:

| Critério | O que avaliar |
|---|---|
| Cobertura | As regras de negócio foram contempladas? |
| Consistência | Os cenários respeitam a descrição funcional? |
| Executabilidade | Os passos permitem reproduzir o teste? |
| Verificabilidade | O resultado esperado pode ser comprovado? |
| Diversidade | Existem cenários positivos, alternativos, negativos e de borda? |
| Precisão | A IA evitou inventar regras e comportamentos? |
| Ambiguidades | As informações ausentes foram identificadas? |

## 4. Premissas e cuidados

- A qualidade dos resultados depende da qualidade das informações fornecidas.
- A IA não deve inventar regras de negócio ou critérios fiscais.
- Informações ausentes devem ser identificadas como ambiguidades.
- Os casos gerados precisam de revisão humana.
- Regras tributárias devem ser validadas por profissionais responsáveis.
- A geração de casos de teste não representa, por si só, a execução ou aprovação dos testes.

## 5. Evolução do projeto

A primeira versão será concentrada na geração de casos de teste para importação e validação de XML de NF-e de entrada.

Futuras evoluções poderão contemplar outras funcionalidades fiscais, diferentes documentos eletrônicos e, eventualmente, uma aplicação automatizada para geração e organização dos cenários.