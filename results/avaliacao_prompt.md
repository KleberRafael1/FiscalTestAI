# Avaliação e Refinamento do Prompt

## 1. Objetivo da avaliação

Avaliar a qualidade dos casos de teste gerados pelo FiscalTest AI, utilizando Inteligência Artificial Generativa, e verificar se o refinamento do prompt contribuiu para melhorar a precisão, a cobertura e a executabilidade dos cenários.

## 2. Contexto do experimento

**Projeto:** FiscalTest AI  
**Funcionalidade analisada:** Importação e validação de XML de NF-e de entrada  
**Ferramenta de IA:** Google Gemini  
**Abordagem:** Engenharia de Prompt

Foram realizadas duas execuções utilizando a mesma especificação funcional, permitindo comparar os resultados antes e depois do refinamento do prompt.

## 3. Primeira execução — Prompt inicial

Na primeira execução, o prompt gerou 12 casos de teste.

### Principais resultados

- Cobertura das sete regras de negócio da especificação.
- Identificação de ambiguidades e informações ausentes.
- Diferenciação entre cenários positivos, alternativos, negativos e de borda.

### Problemas identificados

- Existência de cenários redundantes.
- Resultados esperados pouco objetivos.
- Casos dependentes de informações não documentadas apresentados como testes.
- Utilização de comportamentos condicionais para preencher lacunas.
- Testes de borda sem limites numéricos definidos.

## 4. Refinamento do prompt

Com base na avaliação da primeira execução, foram adicionadas instruções para:

- Evitar casos de teste redundantes.
- Exigir objetivos de validação distintos.
- Identificar cenários que dependem de informações ausentes.
- Diferenciar testes executáveis de cenários pendentes.
- Não inventar mensagens, códigos de erro ou comportamentos.
- Evitar valores arbitrários em testes de borda.
- Priorizar qualidade e executabilidade em vez de quantidade.

## 5. Segunda execução — Prompt refinado

Na segunda execução, utilizando a mesma especificação funcional, foram gerados 10 casos de teste.

### Principais resultados

- Cobertura das sete regras de negócio.
- Redução de cenários redundantes.
- Melhor identificação de dependências e ambiguidades.
- Reconhecimento explícito de cenários pendentes de definição.
- Maior cuidado para não estabelecer valores e comportamentos sem fundamentação.

### Pontos que ainda precisam de melhoria

- Alguns resultados esperados permanecem genéricos.
- Algumas pré-condições pressupõem informações não documentadas.
- Determinados cenários dependem de regras de negócio mais detalhadas.
- O teste de borda continua sem condições objetivas de execução.

## 6. Comparação das execuções

| Critério | Primeira execução | Segunda execução |
|---|---|---|
| Casos gerados | 12 | 10 |
| Cobertura das regras | 7/7 | 7/7 |
| Identificação de ambiguidades | Boa | Muito boa |
| Redundâncias | Identificadas | Reduzidas |
| Resultados esperados | Parcialmente objetivos | Melhor estruturados |
| Testes de borda | Incompletos | Pendentes de definição |
| Controle de suposições | Parcial | Aprimorado |

## 7. Conclusão

O refinamento do prompt apresentou evolução positiva na qualidade dos casos de teste gerados.

A redução de 12 para 10 cenários não representa perda de qualidade, pois parte da melhoria consistiu na eliminação de redundâncias e na identificação mais criteriosa de situações que dependem de esclarecimentos funcionais.

O experimento também demonstrou que a Inteligência Artificial pode auxiliar na análise de requisitos e na geração de cenários de teste, mas não substitui a validação humana.

A qualidade dos resultados depende tanto da estrutura do prompt quanto da clareza e completude da especificação funcional utilizada como entrada.

**Resultado:** o prompt refinado apresentou melhor organização, maior controle de suposições e identificação mais clara das limitações dos requisitos.

## 8. Próximas etapas

- Consolidar os casos de teste da segunda execução.
- Classificar cenários executáveis e pendentes de esclarecimento.
- Avaliar os resultados e registrar oportunidades de melhoria.
- Atualizar a documentação geral do projeto.
