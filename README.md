
#  Testes da Aplicação de Cadastro e Listagem de Cursos
Este repositório contém toda a análise, documentação e evidências relacionadas ao processo de testes realizado na aplicação disponível em:
🔗 https://creative-sherbet-a51eac.netlify.app/

---

## 1. Análise Inicial da Aplicação
Foi realizada uma análise exploratória do módulo **Cadastro de Curso** e da aba **Listagem de Cursos**. Durante a análise foi identificado que:

- A aba **Listagem de Cursos** só exibe informações após existir ao menos um curso cadastrado.
- Por esse motivo, os testes iniciaram pela aba **Cadastro de Curso**.
- Após validar o fluxo de cadastro, seguiu-se para a análise e testes da aba **Listagem de Cursos**.

---

## 2. Decisões Tomadas para Criação dos Testes
- A prioridade inicial foi testar o **Cadastro de Curso**, pois ele habilita o funcionamento da listagem.
- Em seguida foram criados os testes da aba **Listagem de Cursos**.
- Por último, foram criados os **cenários negativos**, aplicando validações esperadas para cada campo.

Essa ordem garantiu um fluxo lógico e funcional de análise.

---

## 3. Explicação do Raciocínio Durante a Análise
Ao analisar a aba de cadastro, foram identificados os seguintes campos:

- Nome do curso
- Descrição do curso
- Instrutor
- URL da imagem de capa
- Data de início
- Data de fim
- Número de vagas
- Tipo de curso

Mesmo sem documentação oficial, foram inferidas regras lógicas:

- Os campos **Nome do curso** e **Descrição** devem ser obrigatórios.
- As datas devem ser obrigatórias e seguir a regra: **Data de início < Data de fim**.
- O campo **Número de Vagas** deve aceitar apenas números positivos e não pode aceitar letras ou caracteres especiais.
- O campo **Tipo de curso** deve permitir apenas opções pré-definidas.

Essas inferências foram usadas para definir os cenários de teste positivos e negativos.
---

## 4. Cenários e Casos de Teste Documentados

### Cenários de Teste
Estão disponíveis na seguinte planilha:
- https://docs.google.com/spreadsheets/d/1x3C5MAuVbB28kwlLZzTw7TOe59oKbk9tjFSpzc0k_qU/edit?usp=sharing


### Casos de Teste (Cadastro de Cursos)
Estão disponíveis na seguinte planilha:
- https://docs.google.com/spreadsheets/d/1DZSzXlobXKOrNPvV57VsAanUodhHSUeWkI5AuhTXKnw/edit?usp=sharing

*Obs.: Os casos de teste foram criados apenas para os cenários de cadastro com o objetivo de demonstrar domínio na execução detalhada.*

---

## 5. Relatório de Bugs Encontrados
Foi desenvolvido um relatório contendo dois bugs identificados durante a execução dos cenários negativos. O objetivo foi demonstrar:

- Capacidade de identificar falhas
- Clareza na descrição do problema
- Correta definição de severidade/impacto
- Estrutura adequada para registro de defeitos

O relatório esta no arquivo em abexo.
**Relatório de Bugs:** /bugs/Relatorio_Bug.pdf

---

## 6. Evidências da Execução dos Testes
As evidências (prints e/ou gravações) estao no arquivo anexado.


## Competências Demonstradas
- Análise funcional
- Criação de cenários e casos de teste
- Testes positivos e negativos
- Documentação de bugs
- Relatório de evidências
- Organização de materiais no GitHub

---

## Autor
**Pablo Victor Cruz Ferreira**  
Analista de qualidade de software – Cruz das Almas/BA

