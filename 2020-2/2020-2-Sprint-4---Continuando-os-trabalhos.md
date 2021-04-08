# Documentação da Sprint 3

|    Data    | Versão |         Descrição         |           Autor(es)           |
| :--------: | :----: | :-----------------------: | :---------------------------: |
| 25/03/2021 |  0.1   | Adição do meu planejamento de sprint | [Iuri Severo](https://github.com/iurisevero) |
| 08/04/2021 |  0.2   | Adição do meu review da sprint | [Iuri Severo](https://github.com/iurisevero) |
| 08/04/2021 |  0.3   | Adição do meu review da sprint | [Guilherme Mendes](https://github.com/guilherme-mendes) |

**Data**: 25 de Março de 2021

## Planning

### Duração

| Duração |   Início   |     Fim    |
| ------- | ---------- | ---------- |
| 14 dias | 25/03/2021 | 08/04/2021 |

### Sprint Backlog

| Descrição da Tarefa | Responsável(eis) | Débito Técnico |
| ------------------- | ---------------- | -------------- |
| [#8146](https://github.com/RasaHQ/rasa/issues/8146) e [#8144](https://github.com/RasaHQ/rasa/issues/8144) | Iuri Severo | 0 |
| [#8229](https://github.com/RasaHQ/rasa/issues/8229) | Guilherme Mendes | 0 |

<!-- Se houver débito técnico ele deverá ser incluso na tabela de Sprint Backlog e a coluna de Débito Técnico deverá ser alterada para "1" (true) -->

<!-- Após o fim da sprint preencher o review -->

## Review

### Iuri Severo

|  Atividade  |  Descrição |   
|-------------|------------|
| **Issue**           | [#8146](https://github.com/RasaHQ/rasa/issues/8146) |   
| **Pull Request**    | -  |   
| **O que foi feito** | Redução dos warnings referentes ao modelo de confiança 'softmax' no CI |   
| **Problemas**       | Identificar a melhor forma de resolver a issue |  
| **Solução**         | Discussões na issue (infelizmente, sem respostas) |

|  Atividade  |  Descrição |   
|-------------|------------|
| **Issue**           | [#8144](https://github.com/RasaHQ/rasa/issues/8144) |   
| **Pull Request**    | [#8373](https://github.com/RasaHQ/rasa/pull/8373)  |   
| **O que foi feito** | Redução dos warnings de constrain_similarities nos testes do CI |   
| **Problemas**       | A solução proposta gerava uma alteração muito grande no rasa e o PR foi fechado |  
| **Solução**         | - |

### Guilherme Mendes

|  Atividade  |  Descrição |   
|-------------|------------|
| **Issue**           | [#8229](https://github.com/RasaHQ/rasa/issues/8229) |   
| **Pull Request**    | [#8402](https://github.com/RasaHQ/rasa/pull/8402)  |   
| **O que foi feito** | Alteração da url model de ConveRTFeaturizer do modelo polyai descontinuado. |   
| **Problemas**       | - |  
| **Solução**         | Encontrar o modelo hospedado pela comunidade para substituir o modelo descontinuado que causa interrupções de alguns assistentes na produção.|