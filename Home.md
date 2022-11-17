Wiki responsável pela documentação das sprints dos grupos da matéria [Gerência de Configuração e Evolução de Software](https://pt.wikiversity.org/wiki/Ger%C3%AAncia_de_Configura%C3%A7%C3%A3o_e_Evolu%C3%A7%C3%A3o_de_Software), da UnB/FGA.

- [Semestre 2022/2](https://github.com/FGA-GCES/rasa/wiki/Resumo-2022-2)
- [Semestre 2022/1](https://github.com/FGA-GCES/rasa/wiki/Resumo-2022-1)
- [Semestre 2021/2](https://github.com/FGA-GCES/rasa/wiki/Resumo-2021-2)
- [Semestre 2021/1](https://github.com/FGA-GCES/rasa/wiki/Resumo-2021-1)
- [Semestre 2020/1](https://github.com/FGA-GCES/rasa/wiki/Resumo-2020-1)
- [Semestre 2020/2](https://github.com/FGA-GCES/rasa/wiki/2020-2---Resumo-das-Sprints)

# Modelos de documento para Sprint e projeto

Para a documentação das sprints durante a matéria podem ser usados os seguintes modelos:
- [Modelo de documentação para sprint](Modelo-documento-de-sprint)
- [Modelo de resumo das sprints](Modelo-resumo-das-sprints)

# Padrões de branch e commit

Para uma melhor organização do repositório é sugerido que a criação de _branchs_ e _commits_ sigam os seguintes padrões:

## Branches

O nome da branch deve seguir o padrão kebab-case e ser abstraído do nome da _issue_ de usuário a qual se refere, precedido pelo ID da mesma.

**Exemplo:**

A _branch_ referente a _issue_ [#4341 - Accept pathlib model path](https://github.com/RasaHQ/rasa/issues/4341) seria:

```
4341-accept-pathlib-model-path
```

## Commits

Já os _commits_ devem ser finalizados pelo ID da _issue_ ao qual se referem, precedido por um hífen e o texto desejado. Os verbos devem ser conjugados no infinitivo.

**Exemplo:**
```
Fix issue problem - #4341
```

> Reforçando que esses padrões são sugestões para o decorrer dos semestres, sendo passíveis de alteração