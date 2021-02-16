# Refatoração - Classe Validator

## Responsável pela Refatoração

| Aluno | Matrícula |
|-|-|
| Henrique Martins | 17/0050394 |

## Descrição da Classe
Classe usada para verificar o uso de intents (intenções) and utterances (declarações).

## Técnica Aplicada
- [ ] Clean Code
- [X] SOLID

## Princípios Aplicados

### Single Responsibility
Originalmente, a classe era responsável por verificar o NLU e, para fazer isso, era necessário verificar tanto 'intents' quanto 'utterances'.
Essas responsabilidades passaram para a classe `ValidatorIntent` e `ValidatorUtterance`

### Open-Closed
Ao adicionar a interface `ValidatorInterface`, não é necessário modificar classes sem necessidade e, caso seja necessário adicionar um novo validador, cria-se uma classe nova que implementa a interface

### Liskov Substitution
As classes derivadas são utilizáveis através da interface

## Comparação entre as Versões

| Original | Refatorado |
|-|-|
| - | [ValidatorInterface](https://github.com/FGA-GCES/rasa/blob/408c3c1d5b0616e2845e39077d80338f8569cf18/rasa/validator.py#L25) |
| - | [ValidatorIntent](https://github.com/FGA-GCES/rasa/blob/408c3c1d5b0616e2845e39077d80338f8569cf18/rasa/validator.py#L48) |
| - | [ValidatorUtterance](https://github.com/FGA-GCES/rasa/blob/408c3c1d5b0616e2845e39077d80338f8569cf18/rasa/validator.py#L135) |
| [Validator](https://github.com/RasaHQ/rasa/blob/5e55ff230f6c437091b62b6eed6c900f4fcb3425/rasa/validator.py#L25) | [Validator](https://github.com/FGA-GCES/rasa/blob/408c3c1d5b0616e2845e39077d80338f8569cf18/rasa/validator.py#L221) |

## Referências
- [Slides - SOLID](https://github.com/FGA-GCES/A-disciplina/blob/master/slides/Slides%20-%20SOLID.pdf)
- [Baeldung - A Solid Guide to SOLID Principles](https://www.baeldung.com/solid-principles)
