# Refatorações Solid e Clean Code

## Metodologia

Para definição de quais códigos do Rasa seriam refatorados foi utilizado o [CodeClimate](https://codeclimate.com/), ferramenta de análise de qualidade de código. A análise foi feita em cima do fork [FGA-GCES/rasa](https://github.com/FGA-GCES/rasa), que estava atualizado no momento que os dados foram levantados, e apresentou o seguinte resultado:

<img src="https://raw.githubusercontent.com/wiki/FGA-GCES/rasa/2020-2/images/CodeClimate-FGA-GCES-Rasa-Analysis.png" alt="Análise FGA-GCES/rasa" width=75%/>

A partir dos mau cheiros detectados, foram selecionados dois arquivos: o ```rasa/tests/nlu/featurizers/test_featurizer_py``` e o ```rasa/nlu/extractors/extractor_py```. As análises desses arquivos podem ser baixados nos seguintes links:
* Test Featurizer
    * [Resultado geral](https://raw.githubusercontent.com/wiki/FGA-GCES/rasa/2020-2/files/codeclimate_com_github_FGA_GCES_rasa_tests_nlu_featurizers_test_featurizer_py.pdf) 
    * [Código font](https://raw.githubusercontent.com/wiki/FGA-GCES/rasa/2020-2/files/codeclimate_com_github_FGA_GCES_rasa_tests_nlu_featurizers_test_featurizer_py_source.pdf)
    * [Status](https://raw.githubusercontent.com/wiki/FGA-GCES/rasa/2020-2/files/codeclimate_com_github_FGA_GCES_rasa_tests_nlu_featurizers_test_featurizer_py_stats.pdf)
* Extractor
    * [Resultado geral](https://raw.githubusercontent.com/wiki/FGA-GCES/rasa/2020-2/files/codeclimate_com_github_FGA_GCES_rasa_rasa_nlu_extractors_extractor_py.pdf)
    * [Código fonte](https://raw.githubusercontent.com/wiki/FGA-GCES/rasa/2020-2/files/codeclimate_com_github_FGA_GCES_rasa_rasa_nlu_extractors_extractor_py_source.pdf)
    * [Status](https://raw.githubusercontent.com/wiki/FGA-GCES/rasa/2020-2/files/codeclimate_com_github_FGA_GCES_rasa_rasa_nlu_extractors_extractor_py_stats.pdf)

A principal refatoração realizada no _Test Featurizer_ será para redução da repetição de código e, como consequência, a redução do tamanho total da função. Já o _Extractor_ terá uma refatoração mais complexa, uma vez que a maioria dos mau cheiros detectados são relacionados a complexidade cognitiva e a complexidade lógica.

## Resultados

Para garantia da efetividade das alterações foi feita uma análise do resultado dos testes unitários dos arquivos refatorados. Essa análise pode ser vista nos arquivos [Testes test_featurizer.py](tests_test_featurizer.py) e [Testes extractor.py](tests_extractor.py).

Após a refatoração a análise do _CodeClimate_ apresentou os seguintes resultados (links para download):
* [Issues](https://raw.githubusercontent.com/wiki/FGA-GCES/rasa/2020-2/files/codeclimate_com_github_FGA_GCES_rasa_compare_clean_code_and_solid_iuri_severo_issues.pdf)
* [Ratings](https://raw.githubusercontent.com/wiki/FGA-GCES/rasa/2020-2/files/codeclimate_com_github_FGA_GCES_rasa_compare_clean_code_and_solid_iuri_severo_ratings.pdf)

### Test Featurizer

Das cinco issues listadas apenas duas não foram resolvidas, o que aumentou o rating do documento de `B` para `A`.

A duas issues que não foram resolvidas são referentes aos parâmetros passados para função ```test_calculate_cls_vector```. Não foi encontrada uma solução que removesse a duplicação de código e mantivesse a fácil leitura do código. Todas tentativas resultaram em um código menos legível e, devido a isso, foi decidido que não seriam feitas alterações nessa parte.

### Extractor

Das cinco issues listadas apenas uma não foi resolvida, o que aumentou o rating do documento de `B` para `A`.

A issue não resolvida é referente a função ```convert_predictions_into_entities``` e se demonstrou muito complexa conforme analisada. Apesar de algumas alterações terem sido realizadas, elas não foram suficientes para diminuir sua complexidade cognitiva de 20 para 05.
