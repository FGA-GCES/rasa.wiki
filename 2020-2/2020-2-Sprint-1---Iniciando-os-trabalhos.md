# Documentação da Sprint 1

|    Data    | Versão |         Descrição         |           Autor(es)           |
| :--------: | :----: | :-----------------------: | :---------------------------: |
| 19/02/2021 |  0.1   | Documentação sprint 1 | [Iuri Severo](https://github.com/iurisevero) |
| 24/02/2021 |  0.2   | Revisão sprint 1 | [Guilherme Mendes](https://github.com/guilherme-mendes), [Iuri Severo](https://github.com/iurisevero), [João Vitor Silva](https://github.com/joaoCeilandia), [Marcelo Araújo](https://github.com/santosm46) |
| 25/02/2021 |  0.3   | Adicionando contribuição | [Joao Pedro Gomes](https://github.com/jppgomes) |
| 11/03/2021 |  0.4   | Atualização do pull request da issue #5956 | [Iuri Severo](https://github.com/iurisevero) |

**Data**: 18 de Fevereiro de 2021

**Redigida por**: Iuri Severo

**Participantes**: 
* Érico Bandeira
* Guilherme Mendes
* Iuri Severo
* João Vitor Silva
* João Pedro Gomes
* Marcelo Araújo
* Rafael Teodósio

## Planning

### Duração

| Duração |   Início   |     Fim    |
| ------- | ---------- | ---------- |
| 14 dias | 16/02/2021 | 02/03/2021 |

### Nota pré-reunião
Nessa sprint foi realizado um Dojo sobre o rasa com o Temporim e foram definidas weeklys com ele para atualização do progresso do grupo.

### Sprint Backlog

| Descrição da Tarefa | Responsável(eis) | Débito Técnico |
| ------------------- | ---------------- | -------------- |
| [#5956](https://github.com/RasaHQ/rasa/issues/5956) | Guilherme Mendes, Iuri Severo e Marcelo Araújo | 0 |
| [#5657](https://github.com/RasaHQ/rasa/issues/5657) | Érico Bandeira e João Pedro | 0 |
| [#7462](https://github.com/RasaHQ/rasa/issues/7462) | João Vitor e Rafael Teodósio | 0 |
| [#7247](https://github.com/RasaHQ/rasa/issues/7247) | Joao Pedro Gomes e Erico bandeira| 0 |

<!-- Se houver débito técnico ele deverá ser incluso na tabela de Sprint Backlog e a coluna de Débito Técnico deverá ser alterada para "1" (true) -->

<!-- Após o fim da sprint preencher o review -->
## Review

### Guilherme Mendes, Iuri Severo e Marcelo Araújo

|  Atividade  |  Descrição |   
|-------------|------------|
| **Issue**           | [#5956](https://github.com/RasaHQ/rasa/issues/5956) |   
| **Pull Request**    | [#8168](https://github.com/RasaHQ/rasa/pull/8168)  |   
| **O que foi feito** | Entramos em contato com o mantenedor, reproduzimos o erro apontado na issue, identificamos o possível problema e adicionamos um verificação no treinamento das loockup tables para levantar o warning quando necessário. |   
| **Problemas**       | Não tivemos resposta por parte do mantenedor, devido a isso ficamos sem saber se a issue ainda é válida ou não e se nossa solução está correta |  
| **Solução**         | Revisamos o código entre o pareamento, para ver se fazia sentido e pedimos para o Temporim também revisá-lo |

### João Vitor e Rafael Teodósio

|  Atividade  |  Descrição |   
|-------------|------------|
| **Issue**           | [#7462](https://github.com/RasaHQ/rasa/issues/7462) |   
| **Pull Request**    | [#15](https://github.com/FGA-GCES/rasa/pull/15) |   
| **O que foi feito** | Foi adicionado uma funcionalidade para a leitura do arquivo e contar o número de ocorrências da string "interactive_story" corrigindo o bug citado na Issue. |   
| **Problemas**       | Não tivemos resposta por parte dos mantenedores à respeito da relevância do problema |  
| **Solução**         | O bug citado na Issue [#7462](https://github.com/RasaHQ/rasa/issues/7462) foi resolvido. |

### João Pedro Gomes Cabral e Erico bandeira

|  Atividade  |  Descrição |   
|-------------|------------|
| **Issue**           | [#7247](https://github.com/RasaHQ/rasa/issues/7247) |   
| **Pull Request**    | Aguardando resposta do mantenedor |   
| **O que foi feito** | Foi verificado um Pull-request ja aberto por alunos da Unb, onde foi dado continuidade a uma implementação que outro desenvolvedor fez, foi verificado também que a implementação havia furos e redundâncias, além de não possuir teste unitário. Foi corrigido as possiveis redundâncias e feito os testes unitários.|   
| **Problemas**       | Aguardando resposta do mantenedor |  
| **Solução**         | Foi corrigido as possiveis redundâncias e feito os testes unitários. |