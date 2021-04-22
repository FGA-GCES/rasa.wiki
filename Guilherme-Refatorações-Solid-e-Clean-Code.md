# Refatorações Solid e Clean Code

## Resultados

Foram feitas alteração nas duas classes de teste após a análise do _CodeClimate_ [test_actions.py](https://github.com/FGA-GCES/rasa/pull/42/commits/859a97820c36bf7c6a2ad71d788052a57273ca04) e [test_count_vectors_featurizer.py](https://github.com/FGA-GCES/rasa/pull/42/commits/d7026dcb31343b55cf10fa7e82a7e5aaa88c90ce).

### Test Actions

* Refatoração do método test_count_vector_featurizer_persist_load, onde havia uma declaração ruim e trechos repetidos, que foi aplicado um desacoplamento da lógica para uma função chamada verify_sequence_not_none que verifica os sequences não nulos.

#### Codeclimate
![image](https://user-images.githubusercontent.com/37874689/115755119-5e160500-a373-11eb-9a93-db4e8b17e29b.png)

### Tests Count Vectors Featurizer 

* Refatoração da classe test_actions.py onde foi aplicada a refatoração de redução de repetição de código e tamanho da função.

