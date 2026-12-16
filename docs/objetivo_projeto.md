# Objetivo do Projeto — FiscalTest AI

## 1. Contextualização

O desenvolvimento de sistemas exige processos de validação capazes de verificar se as funcionalidades implementadas atendem aos requisitos definidos e às regras de negócio estabelecidas.

Na área fiscal, essa necessidade ganha ainda mais relevância devido à complexidade dos documentos fiscais, dos parâmetros tributários e dos processos envolvidos na rotina empresarial.

O FiscalTest AI propõe explorar a utilização da Inteligência Artificial Generativa como apoio à elaboração de casos de teste para funcionalidades de sistemas fiscais.

## 2. Problema identificado

A elaboração de cenários de teste exige interpretação de requisitos, identificação de regras de negócio e conhecimento dos possíveis comportamentos de uma funcionalidade.

Quando essas informações não são organizadas adequadamente, podem surgir lacunas na cobertura dos testes, cenários repetitivos ou validações que não correspondem ao comportamento real do sistema.

## 3. Objetivo geral

Desenvolver e avaliar um prompt de Engenharia de Prompt capaz de transformar descrições de funcionalidades fiscais em casos de teste estruturados, utilizando Inteligência Artificial Generativa.

## 4. Objetivos específicos

- Organizar descrições de funcionalidades e suas regras de negócio.
- Identificar cenários positivos, alternativos, negativos e de borda.
- Gerar casos de teste com pré-condições, passos e resultados esperados.
- Identificar ambiguidades e informações ausentes nos requisitos.
- Avaliar a consistência e a utilidade dos casos gerados.
- Refinar o prompt com base nos resultados obtidos.
- Documentar uma metodologia reutilizável para outras funcionalidades.

## 5. Cenário de aplicação

A primeira aplicação prática será a importação e validação de XML de NF-e de entrada em um sistema ERP.

Serão considerados aspectos como:

- Estrutura e integridade do XML.
- Chave de acesso.
- Autorização de uso da SEFAZ.
- Identificação de documentos duplicados.
- Cadastro do emitente.
- Consistência dos valores.
- Parâmetros tributários configurados.

As regras utilizadas no exercício serão consideradas hipóteses de trabalho, não especificações de um ERP real.

## 6. Resultado esperado

Ao final do projeto, espera-se obter um prompt documentado, testado e refinado, capaz de apoiar profissionais de tecnologia, QA e área fiscal na identificação e estruturação de cenários de teste.

O projeto também pretende demonstrar como conhecimentos de processos fiscais podem ser combinados com Inteligência Artificial e Engenharia de Prompt para apoiar atividades de qualidade de software.

## 7. Limitações

A IA será utilizada como ferramenta de apoio, não como substituta da validação técnica ou tributária.

Os casos de teste gerados deverão ser revisados por profissionais responsáveis, especialmente quando envolverem regras fiscais, parametrizações do ERP e legislação tributária.

O projeto não contempla, nesta primeira versão, integração direta com ERPs, consulta automática à SEFAZ ou execução automatizada de testes.