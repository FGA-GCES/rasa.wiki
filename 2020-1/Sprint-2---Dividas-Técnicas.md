# Data

* **05/10/2020** a **15/10/2020**

# Participantes

* Alexandre Miguel
* Letícia Meneses
* Lucas Dutra
* Sara Silva
* Henrique Martins
* Rômulo Souza
* Martha Dantas

# Equipes

## Henrique, Letícia e Lucas

|  Atividade  |  Descrição |   
|-----------------|---|
| **Issue**           | [#6759 - Mention the State of Telemetry during `rasa init`](https://github.com/RasaHQ/rasa/issues/6759)  |   
| **Pull Request**    | [#7013](https://github.com/RasaHQ/rasa/pull/7013)  
| **O que foi feito** | Foi criado um aviso sobre o estado habilitado ou desabilitada do Telemetria, informando os comandos para lidar ou desligar. A mensagem é mostrada quando roda o comando `rasa init`.   
| **Problemas**       | Não houveram problemas na realização dessa issue. O PR foi criado no repositório da equipe mas também no repositório do projeto RASA, para garantir nossa resolução.  
| **Solução**         | Foi feita uma verificação do estado da Telemetria, em que uma função para isso já existia no projeto RASA, mostrando uma mensagem indicando o a forma de ligar ou desligar a Telemetria conforme seu estado atual.   

## Henrique, Letícia e Lucas

|  Atividade  |  Descrição |   
|-----------------|---|
| **Issue**           | [#7009 - Module imported twice](https://github.com/RasaHQ/rasa/issues/7009)  |   
| **Pull Request**    | [#7014](https://github.com/RasaHQ/rasa/pull/7014)  
| **O que foi feito** | Haviam dois imports duplicados no meio do código, sendo que foi importado no início do arquivo, então foram removidos as importações desnecessárias.   
| **Problemas**       | Não houveram problemas na realização dessa issue.  
| **Solução**         | Remoção das linhas de importações duplicadas.

## Rômulo e Sara

|  Atividade  |  Descrição |   
|-----------------|---|
| **Issue**           | [#3153 - consider replacing os.path uses with pathlib](https://github.com/RasaHQ/rasa/issues/3153) |   
| **Pull Request**    | - |
| **O que foi feito** | Devido ao grande número de alterações que a issue demanda, o mantenedor sugeriu que fossem feitos vários PRs para a issue. A dupla preferiu começar pelo módulo NLU, e já foram alterados alguns arquivos. |
| **Problemas**       | Algumas das funcionalidades presentes no NLU não são testadas na execução inicial do rasa. Para que elas fossem utilizadas, deveria ser criada uma pipeline customizada passando por essas funcionalidades. |
| **Solução**         | A forma que a dupla encontrou para contornar a situação foi testando as funcionalidades através dos testes unitários.|   

## Alexandre e Martha

|  Atividade  |  Descrição |   
|-----------------|---|
| **Issue**           | [ #6133 - Format tracker state for logging](https://github.com/RasaHQ/rasa/issues/6133) |   
| **Pull Request**    | [#7026](https://github.com/RasaHQ/rasa/pull/7026) |   
| **O que foi feito** | Foi implementado a solução definida anteriormente pelos membros da dupla. Agora quando mostrado o modo debug o tracer dos estados possui suar ordem de ocorrência de forma objetiva e simples de ler. |   
| **Problemas**       | Nenhum problema decorreu até o momento, vale lembrar que o pull request ainda será avaliado pelo meta coach para então ser submetido para o repositório do projeto RASA. |  
| **Solução**         |Modelo da solução pode ser encontrado [aqui](https://docs.google.com/document/d/1miElAE7tRqnXu2sh_yKL3u4yBtJCpYOU9M-neSyLSOI/edit?usp=sharing)  |  