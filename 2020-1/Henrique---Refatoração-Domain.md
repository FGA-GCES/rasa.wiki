# Refatoração - Classe Domain

## Responsável pela Refatoração

| Aluno | Matrícula |
|-|-|
| Henrique Martins | 17/0050394 |

## Descrição da Classe
O domínio define o universo em que o assistente opera. Ele especifica as intents (intenções), entities (entidades), slots, responses (respostas), forms (formulários), and actions (ações) que o bot deve conhecer. Ele também define uma configuração para sessões de conversação.

## Técnica Aplicada
- [X] Clean Code
- [ ] SOLID

## Melhorias Aplicadas

### Nomes Significativos
Muitas variáveis estavam com nomes muito simples como `a` ou `d`. Esses nomes foram substituídos por nomes mais significativos como `action` ou `domain`, por exemplo.

### Métodos pequenos
Alguns métodos da classe possuiam muitas linhas. Foram criados métodos para substituir essas muitas linhas, tornando o código mais legível

### Métodos com uma única responsabilidade
Alguns métodos possuiam mais de uma responsabilidade. Foram criados métodos para cuidar dessas responsabilidades

### Composição de Métodos
A composição de métodos foi aplicada em algumas funções, fazendo com que os métodos ficassem menores e mais legíveis

### Comentários
O Rasa tem um padrão para escrita de comentários em métodos. Esse padrão está sendo estudado e aplicado nos métodos necessários

## Comparação entre as Versões

| Original | Refatorado |
|-|-|
| - | [merge_if_is_domain](https://github.com/FGA-GCES/rasa/blob/0afac66e257162f5e484d33ed01daec11fc8dbf5/rasa/shared/core/domain.py#L204) |
| [from_directory](https://github.com/RasaHQ/rasa/blob/5e55ff230f6c437091b62b6eed6c900f4fcb3425/rasa/shared/core/domain.py#L205) | [from_directory](https://github.com/FGA-GCES/rasa/blob/0afac66e257162f5e484d33ed01daec11fc8dbf5/rasa/shared/core/domain.py#L212) |
| [merge](https://github.com/RasaHQ/rasa/blob/5e55ff230f6c437091b62b6eed6c900f4fcb3425/rasa/shared/core/domain.py#L218) | [merge](https://github.com/FGA-GCES/rasa/blob/0afac66e257162f5e484d33ed01daec11fc8dbf5/rasa/shared/core/domain.py#L223) |
| - | [include_all_entities](https://github.com/FGA-GCES/rasa/blob/0afac66e257162f5e484d33ed01daec11fc8dbf5/rasa/shared/core/domain.py#L325) |
| - | [update_entities](https://github.com/FGA-GCES/rasa/blob/0afac66e257162f5e484d33ed01daec11fc8dbf5/rasa/shared/core/domain.py#L336) |
| [_transform_intent_properties_for_internal_use](https://github.com/RasaHQ/rasa/blob/5e55ff230f6c437091b62b6eed6c900f4fcb3425/rasa/shared/core/domain.py#L299) | [_transform_intent_properties_for_internal_use](https://github.com/FGA-GCES/rasa/blob/0afac66e257162f5e484d33ed01daec11fc8dbf5/rasa/shared/core/domain.py#L345) |
| - | [clean_domain_data](https://github.com/FGA-GCES/rasa/blob/0afac66e257162f5e484d33ed01daec11fc8dbf5/rasa/shared/core/domain.py#L1156) |
| - | [clean_slots](https://github.com/FGA-GCES/rasa/blob/0afac66e257162f5e484d33ed01daec11fc8dbf5/rasa/shared/core/domain.py#L1171) |
| [cleaned_domain](https://github.com/RasaHQ/rasa/blob/5e55ff230f6c437091b62b6eed6c900f4fcb3425/rasa/shared/core/domain.py#L1125) | [cleaned_domain](https://github.com/FGA-GCES/rasa/blob/0afac66e257162f5e484d33ed01daec11fc8dbf5/rasa/shared/core/domain.py#L1182) |
| [_slots_for_domain_warnings](https://github.com/RasaHQ/rasa/blob/5e55ff230f6c437091b62b6eed6c900f4fcb3425/rasa/shared/core/domain.py#L1211) | [_slots_for_domain_warnings](https://github.com/FGA-GCES/rasa/blob/0afac66e257162f5e484d33ed01daec11fc8dbf5/rasa/shared/core/domain.py#L1250) |
| [_actions_for_domain_warnings](https://github.com/RasaHQ/rasa/blob/5e55ff230f6c437091b62b6eed6c900f4fcb3425/rasa/shared/core/domain.py#L1220) | [_actions_for_domain_warnings](https://github.com/FGA-GCES/rasa/blob/0afac66e257162f5e484d33ed01daec11fc8dbf5/rasa/shared/core/domain.py#L1259) |
| [_combine_with_templates](https://github.com/RasaHQ/rasa/blob/5e55ff230f6c437091b62b6eed6c900f4fcb3425/rasa/shared/core/domain.py#L1255) | [_combine_with_templates](https://github.com/FGA-GCES/rasa/blob/0afac66e257162f5e484d33ed01daec11fc8dbf5/rasa/shared/core/domain.py#L1294) |
| [_combine_user_with_default_actions](https://github.com/RasaHQ/rasa/blob/5e55ff230f6c437091b62b6eed6c900f4fcb3425/rasa/shared/core/domain.py#L1265) | [_combine_user_with_default_actions](https://github.com/FGA-GCES/rasa/blob/0afac66e257162f5e484d33ed01daec11fc8dbf5/rasa/shared/core/domain.py#L1304) |
| [get_duplicate_exception_message](https://github.com/RasaHQ/rasa/blob/5e55ff230f6c437091b62b6eed6c900f4fcb3425/rasa/shared/core/domain.py#L1367) | [get_duplicate_exception_message](https://github.com/FGA-GCES/rasa/blob/0afac66e257162f5e484d33ed01daec11fc8dbf5/rasa/shared/core/domain.py#L1406) |
| [check_missing_templates](https://github.com/RasaHQ/rasa/blob/5e55ff230f6c437091b62b6eed6c900f4fcb3425/rasa/shared/core/domain.py#L1406) | [check_missing_templates](https://github.com/FGA-GCES/rasa/blob/0afac66e257162f5e484d33ed01daec11fc8dbf5/rasa/shared/core/domain.py#L1445) |
| [add_requested_slot](https://github.com/RasaHQ/rasa/blob/5e55ff230f6c437091b62b6eed6c900f4fcb3425/rasa/shared/core/domain.py#L695) | [add_requested_slot](https://github.com/FGA-GCES/rasa/blob/0afac66e257162f5e484d33ed01daec11fc8dbf5/rasa/shared/core/domain.py#L726) |
| [add_knowledge_base_slots](https://github.com/RasaHQ/rasa/blob/5e55ff230f6c437091b62b6eed6c900f4fcb3425/rasa/shared/core/domain.py#L711) | [add_knowledge_base_slots](https://github.com/FGA-GCES/rasa/blob/0afac66e257162f5e484d33ed01daec11fc8dbf5/rasa/shared/core/domain.py#L742) |
| [raise_action_not_found_exception](https://github.com/RasaHQ/rasa/blob/5e55ff230f6c437091b62b6eed6c900f4fcb3425/rasa/shared/core/domain.py#L747) | [raise_action_not_found_exception](https://github.com/FGA-GCES/rasa/blob/0afac66e257162f5e484d33ed01daec11fc8dbf5/rasa/shared/core/domain.py#L778) |
| [check_missing_templates](https://github.com/RasaHQ/rasa/blob/5e55ff230f6c437091b62b6eed6c900f4fcb3425/rasa/shared/core/domain.py#L1406) | [check_missing_templates](https://github.com/FGA-GCES/rasa/blob/0afac66e257162f5e484d33ed01daec11fc8dbf5/rasa/shared/core/domain.py#L1445) |

## Referências
- [Slides - Clean Code](https://github.com/FGA-GCES/A-disciplina/blob/master/slides/Slides%20-%20Clean%20Code.pdf)