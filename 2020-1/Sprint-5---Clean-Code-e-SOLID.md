# Data

* **17/11/2020** a **26/11/2020**

# Participantes

* Alexandre Miguel
* Letícia Meneses
* Lucas Dutra
* Sara Silva
* Henrique Martins
* Rômulo Souza
* Martha Dantas

# Equipes

## Rômulo e Sara

|  Atividade  |  Descrição |   
|-----------------|---|
| **Issue**           | [#3153 - consider replacing os.path uses with pathlib](https://github.com/RasaHQ/rasa/issues/3153) |   
| **Pull Request**    | [#7383](https://github.com/RasaHQ/rasa/pull/7383) |
| **O que foi feito** | Foi alterado no cógido a forma que são manipulados os paths e diretórios do sistema (lib **os** para lib **pathlib**), para maior legibilidade. Devido ao grande número de alterações que a issue demanda, o mantenedor sugeriu que fossem feitos vários PRs para a issue. Nessa sprint a dupla trabalhou nos módulos `core` e `utils`. |
| **Problemas**       | O PR anterior ainda não foi merjado e por isso não conseguimos aproveitar algumas melhorias que já fizemos |
| **Solução**         | - |   

## Henrique

|  Atividade  |  Descrição |   
|-----------------|---|
| **Issue**           | Não criada ainda |   
| **Pull Request**    | Não criada ainda |
| **O que foi feito** | Refatoração (Clean Code) da classe `Domain` |
| **Problemas**       | - |
| **Solução**         | - |   
| **Descrição detalhada** | [Refatoração - Domain](https://github.com/FGA-GCES/rasa/wiki/Henrique---Refatora%C3%A7%C3%A3o-Domain) | 

|  Atividade  |  Descrição |   
|-----------------|---|
| **Issue**           | Não criada ainda |   
| **Pull Request**    | Não criada ainda |
| **O que foi feito** | Refatoração (SOLID) da classe `Validator` |
| **Problemas**       | - |
| **Solução**         | - |   
| **Descrição detalhada** | [Refatoração - Validator](https://github.com/FGA-GCES/rasa/wiki/Henrique---Refatora%C3%A7%C3%A3o-Validator) |

## Lucas

|  Atividade  |  Descrição |   
|-----------------|---|
| **Issue**           | Não criada ainda |   
| **Pull Request**    | Não criada ainda |
| **O que foi feito** | Refatoração (Clean Code) do método `test_count_vector_featurizer_persist_load` |
| **Problemas**       | Trecho de código repetitivo e com declaração ruim |
| **Solução**         | Desacoplamento da lógica de atribuição para uma função |   
| **Descrição detalhada** | [Refatoração - test_count_vector_featurizer_persist_load](https://github.com/FGA-GCES/rasa/pull/11) | 


## Letícia

|  Atividade  |  Descrição |   
|-----------------|---|
| **Issue**           | Não criada ainda |   
| **Pull Request**    | [#12](https://github.com/FGA-GCES/rasa/pull/12) |
| **O que foi feito** | Refatoração (Clean Code) do método `test_mitie_featurizer_train` |
| **Problemas**       | A função tinha problemas com Complexidade Cognitiva e número de linhas além do permitido. |
| **Solução**         | Refatoração para usar um método implementado que diminuia tais problemas sem gerar erros. |   
| **Descrição detalhada** | [Refatoração - test_mitie_featurizer_train](https://codeclimate.com/github/RasaHQ/rasa/tests/nlu/featurizers/test_mitie_featurizer.py/source#issue-36a1b82b7a0b5cc80fa7e9d4211a90f6) | 


## Alexandre Miguel

|  Atividade  |  Descrição |   
|-----------------|---|
| **Issue**           | Modificações associadas à [Issue #7022 - Check if conversation ID is valid for all server endpoints](https://github.com/RasaHQ/rasa/issues/7022)|   
| **Pull Request**    | Modificações associadas ao [PR #7238 Validate Conversation ID](https://github.com/RasaHQ/rasa/pull/7238#) |
| **O que foi feito** | Aplicação de técnicas de Clean Code nos módulos de `server` e `tracker_store` |
| **Problemas**       | - |
| **Solução**         | - |   
| **Descrição detalhada** | Refatoração (Clean Code) do arquivo `server.py` nas funções `ensure_conversation_exists` e no arquivo `tracker_store.py`  | 
 
## Martha

|  Atividade  |  Descrição |   
|-----------------|---|
| **Issue**           | [#2811 - Split long modules / Improve directory structure](https://github.com/RasaHQ/rasa/issues/2811) |   
| **Pull Request**    | - |
| **O que foi feito** | Nenhuma atividade foi realizada nesse sprint. |
| **Problemas**       | - |
| **Solução**         | - |
  