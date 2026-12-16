# Especificação Funcional — Importação e Validação de XML de NF-e

## 1. Identificação

**Projeto:** FiscalTest AI

**Funcionalidade:** Importação e validação de XML de NF-e de entrada.

**Sistema:** ERP com módulo de gestão fiscal.

**Área responsável:** Departamento Fiscal.

**Perfil do usuário:** Analista fiscal responsável pelo recebimento e conferência de documentos fiscais de fornecedores.

## 2. Objetivo da funcionalidade

Permitir que o analista fiscal importe arquivos XML de Notas Fiscais Eletrônicas (NF-e) de entrada, possibilitando a validação das informações do documento e sua preparação para as etapas seguintes do processo fiscal.

## 3. Descrição do processo

O analista fiscal disponibiliza um arquivo XML de NF-e para importação no ERP.

Após receber o arquivo, o sistema realiza verificações relacionadas à estrutura do documento, chave de acesso, autorização da SEFAZ, identificação de duplicidade, cadastro do emitente e consistência das informações fiscais.

Quando as validações são atendidas, o documento é processado e disponibilizado para a etapa seguinte do processo fiscal.

## 4. Fluxo principal

1. O analista fiscal disponibiliza o arquivo XML para importação.
2. O sistema recebe o arquivo e verifica sua compatibilidade com o padrão NF-e esperado.
3. O sistema valida a estrutura e a chave de acesso do documento.
4. O sistema verifica a autorização de uso da NF-e na SEFAZ.
5. O sistema verifica se o documento já foi importado anteriormente.
6. O sistema verifica se o emitente possui cadastro válido no ERP.
7. O sistema verifica a consistência dos valores e das informações fiscais.
8. Após as validações, o sistema conclui o processamento e disponibiliza o documento para a próxima etapa.

## 5. Regras de negócio

**RN01 — Estrutura do XML**

O arquivo deve possuir estrutura compatível com o padrão NF-e esperado pelo sistema.

**RN02 — Chave de acesso**

A chave de acesso deve possuir formato válido.

**RN03 — Autorização**

A NF-e deve possuir autorização de uso da SEFAZ.

**RN04 — Duplicidade**

O sistema deve identificar documentos já importados, evitando duplicidade.

**RN05 — Cadastro do emitente**

O emitente deve possuir cadastro válido no ERP.

**RN06 — Consistência dos valores**

Os valores totais da nota devem ser consistentes com as informações presentes no XML.

**RN07 — Parâmetros tributários**

Os dados fiscais devem respeitar os parâmetros tributários configurados no sistema.

## 6. Critérios de avaliação

A funcionalidade deverá permitir avaliar:

- Importação de documentos válidos.
- Identificação de documentos inválidos.
- Tratamento de documentos sem autorização.
- Identificação de duplicidades.
- Validação cadastral do emitente.
- Consistência dos valores apresentados.
- Respeito aos parâmetros tributários configurados.

## 7. Limitações da especificação

Esta especificação representa um cenário didático para avaliação do prompt.

Não foram definidos:

- Versões e modelos específicos de XML aceitos.
- Limites de tamanho de arquivo.
- Critérios detalhados para considerar um cadastro válido.
- Regras específicas de arredondamento.
- Tolerâncias para divergências de valores.
- Mensagens apresentadas ao usuário.
- Critérios detalhados de parametrização tributária.
- Comportamento do sistema diante de falhas parciais.

Essas informações deverão ser identificadas pela IA como pontos que necessitam de esclarecimento, sem criação de regras presumidas.