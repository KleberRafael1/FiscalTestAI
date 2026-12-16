# FiscalTest AI

### Geração Inteligente de Casos de Teste para Sistemas Fiscais

**FiscalTest AI** é um projeto experimental de Engenharia de Prompt que utiliza Inteligência Artificial Generativa para transformar descrições de funcionalidades de sistemas fiscais em casos de teste estruturados.

A proposta é explorar a aplicação da IA na área de Quality Assurance (QA), conectando conhecimentos de processos fiscais, regras de negócio, análise de requisitos e qualidade de software.

O projeto também investiga como o refinamento de prompts pode contribuir para melhorar a precisão, a consistência e a qualidade dos cenários de teste gerados.

## Objetivo

Desenvolver, avaliar e refinar um prompt capaz de interpretar descrições funcionais e gerar casos de teste que contemplem diferentes situações de uso, validações, exceções e possíveis ambiguidades nos requisitos.

## Problema que o projeto busca resolver

A elaboração de casos de teste exige conhecimento sobre a funcionalidade, suas regras de negócio e os possíveis comportamentos do sistema.

Requisitos incompletos ou ambíguos podem comprometer a qualidade dos testes, gerar interpretações incorretas e deixar cenários importantes sem cobertura.

O FiscalTest AI explora o uso da Engenharia de Prompt para auxiliar nesse processo, buscando estruturar a identificação, a análise e a documentação dos cenários de teste, sem substituir a validação humana.

## Aplicação prática

O projeto utiliza como cenário inicial a funcionalidade de importação e validação de XML de NF-e de entrada em um sistema ERP.

A geração dos casos de teste contempla:

- Caminho feliz.
- Caminhos alternativos.
- Erros e validações.
- Situações de borda.
- Identificação de ambiguidades nas regras de negócio.
- Identificação de cenários que dependem de esclarecimentos funcionais.

## Tecnologias e conceitos

- Inteligência Artificial Generativa.
- Google Gemini.
- Engenharia de Prompt (Prompt Engineering).
- Quality Assurance (QA).
- Testes funcionais.
- Análise de requisitos e regras de negócio.
- Processos fiscais e tributários.
- Markdown e GitHub.

## Metodologia

O desenvolvimento foi organizado em etapas:

1. Definição da funcionalidade e do contexto de negócio.
2. Identificação e documentação das regras de negócio.
3. Construção do prompt inicial.
4. Primeira execução utilizando IA Generativa.
5. Avaliação crítica dos casos de teste gerados.
6. Identificação de lacunas, redundâncias e ambiguidades.
7. Refinamento do prompt.
8. Segunda execução utilizando a mesma especificação funcional.
9. Comparação dos resultados e documentação do experimento.

## Experimento: avaliação e refinamento do prompt

Foram realizadas duas execuções no Google Gemini, utilizando a mesma especificação funcional para permitir a comparação dos resultados.

| Indicador | Primeira execução | Segunda execução |
|---|---:|---:|
| Casos de teste gerados | 12 | 10 |
| Regras de negócio contempladas | 7/7 | 7/7 |
| Identificação de ambiguidades | Boa | Muito boa |
| Redundâncias | Identificadas | Reduzidas |
| Identificação de cenários pendentes | Parcial | Aprimorada |

O refinamento do prompt contribuiu para:

- Reduzir cenários redundantes.
- Melhorar a identificação de informações ausentes.
- Diferenciar cenários candidatos de testes que dependem de esclarecimentos.
- Evitar a definição de limites, mensagens e comportamentos não documentados.
- Priorizar a qualidade e a executabilidade dos casos gerados.

A redução na quantidade de casos não representou perda de cobertura das regras de negócio analisadas.

**Principal aprendizado:** a qualidade dos casos de teste depende tanto da construção do prompt quanto da clareza e completude dos requisitos utilizados como entrada.

## Estrutura do projeto

```text
FiscalTest-AI/
├── README.md
├── prompts/
│   └── prompt_gerador_casos_teste.md
├── docs/
│   ├── objetivo_projeto.md
│   └── metodologia.md
├── examples/
│   ├── funcionalidade_exemplo.md
│   └── casos_teste_gerados.md
├── results/
│   └── avaliacao_prompt.md
└── .gitignore
```

## Resultados e aprendizados

O experimento demonstrou o potencial da Engenharia de Prompt como ferramenta de apoio à análise de requisitos e à geração estruturada de casos de teste.

Também evidenciou limitações importantes: a IA pode identificar lacunas e organizar cenários, mas não deve inventar regras de negócio ou substituir a análise técnica e funcional dos profissionais envolvidos.

Os resultados são experimentais e os casos gerados precisam de revisão humana antes de qualquer aplicação em um ambiente real de testes.

## Próximas etapas

- Aprimorar os critérios de avaliação dos casos gerados.
- Explorar novos cenários e funcionalidades fiscais.
- Investigar possibilidades de automação da geração e validação dos casos de teste.
- Avaliar uma futura evolução com Python e ferramentas de QA.

## Autor

Projeto desenvolvido como desafio prático de Engenharia de Prompt, com aplicação de conhecimentos em Tecnologia Tributária, processos fiscais, análise de requisitos e Inteligência Artificial.