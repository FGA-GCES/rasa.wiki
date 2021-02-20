# Data

* **03/11/2020** a **12/11/2020**

# Participantes

* Alexandre Miguel
* Letícia Meneses
* Lucas Dutra
* Sara Silva
* Henrique Martins
* Rômulo Souza
* Martha Dantas

# Equipes

## Henrique

|  Atividade  |  Descrição |   
|-----------------|---|
| **Issue**           | [#6927 - domain.yml doesn't have a 'version' key](https://github.com/RasaHQ/rasa/issues/6927) |   
| **Pull Request**    | - |
| **O que foi feito** | Procurei possíveis razões para o erro ocorrer. Depois de encontrar arquivos e funções relacionados com as ações que levavam ao erro, não encontrei nada que pudesse causar o problema. Perguntei se o problema não poderia ser a versão do python, já que o dono da issue usou uma versão diferente da versão recomendada (ele usou a 3.8, enquanto o rasa requer a 3.6/3.7). |
| **Problemas**       | |
| **Solução**         | |

## Letícia e Lucas

|  Atividade  |  Descrição |   
|-----------------|---|
| **Issue**           | [#301 - Add out of the box emoji handling](https://github.com/RasaHQ/rasa/issues/301) |   
| **Pull Request**    | - |
| **O que foi feito** | Estudo das ferramentas e conhecimentos técnicos necessário para a realização da issue. Estudo dos tokenizers e vetorização para entender como os emojis seriam interpretados. |  
| **Problemas**       |A issue demanda um conhecimento um tanto mais aprofundado, o que dificultou para entender os caminhos de sua solução. Buscamos estudar mais o código do Rasa e bibliotecas externas necessárias, mas percebemos que precisariamos nos adentrar a conhecimentos específicos cada vez mais, demandando mais tempo para aprender sobre. |
| **Solução**         |Resolvemos buscar uma nova issue para trabalhar na próxima sprint, visto que acordamos que tentaríamos trabalhar em cima da issue de emoji mais uma semana, para que não gaste todas nossas sprints e possamos contribuir com mais. |


## Rômulo e Sara

|  Atividade  |  Descrição |   
|-----------------|---|
| **Issue**           | [#3153 - consider replacing os.path uses with pathlib](https://github.com/RasaHQ/rasa/issues/3153)|   
| **Pull Request**    | [#7118](https://github.com/RasaHQ/rasa/pull/7118)|
| **O que foi feito** | Nessa sprint foram feitas as correções sugeridas pelo revisor do PR. O PR foi aprovado mas ainda não foi feito o merge.|
| **Problemas**       | |
| **Solução**         | |   

## Sara

|  Atividade  |  Descrição |   
|-----------------|---|
| **Issue**           | [#5657 - Type error in facebook.py](https://github.com/RasaHQ/rasa/issues/5657)|   
| **Pull Request**    | [#7247](https://github.com/RasaHQ/rasa/pull/7247) |
| **O que foi feito** | Foi adicionado tratamento de lista no método `send_custom_json` no `channels/facebook.py`. A issue foi resolvida baseada na solução apresentada pelo autor da issue. No momento o PR aguarda revisão. |
| **Problemas**       | |
| **Solução**         | |   

## Alexandre e Rômulo

|  Atividade  |  Descrição |   
|-----------------|---|
| **Issue**           | [#7022 - Check if conversation ID is valid for all server endpoints](https://github.com/RasaHQ/rasa/issues/7022) |   
| **Pull Request**    | [#7238](https://github.com/RasaHQ/rasa/pull/7238) |
| **O que foi feito** | Foi criado um decorator para validar se existe uma conversa (tracker) para o conversation_id informado na url. O decorator foi utilizado nos endpoints apontados pelo mantenedor. No momento, o PR aguarda revisão. |
| **Problemas**       | - |
| **Solução**         | - |

## Martha

|  Atividade  |  Descrição |   
|-----------------|---|
| **Issue**           | [#2811 - Split long modules / Improve directory structure](https://github.com/RasaHQ/rasa/issues/2811)|   
| **Pull Request**    | - |   
| **O que foi feito** | Foi conversado com os mantenedores sobre trabalhar nessa issue e a forma de entrega da mesma. Foi pedido para que seja feito em pull request por modulo. |   
| **Problemas**       | Inicialmente eu tinha planejado para pegar outra issue ja pré selecionada na sprint passada entretanto quando fui iniciá - la ela ja estava assigned pada outra pessoa. Entao busquei outras issues o que levou um tempo entre escolha e resposta de mantenedores. |  
| **Solução**         | Escolher mais de uma issue para sprint para caso nao consiga fazer uma por algum motivo não demorar tanto para conseguir uma nova. |  

