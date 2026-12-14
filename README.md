# Projeto Final SCTEC Aperfeiçoar

 Um complexo industrial e tecnológico equipado com sensores ambientais IoT necessita prever em tempo real se determinadas salas técnicas e escritórios operacionais estão ocupados ou vazios, visando automatizar o desligamento inteligente de sistemas de ar-condicionado (HVAC) e iluminação para reduzir custos energéticos. A variável alvo do projeto é binária: Occupancy = 1 (ambiente ocupado / ativo) e Occupancy = 0 (ambiente desocupado / inativo).

Base de Dados: Occupancy Detection Dataset (UCI Machine Learning Repository / Kaggle), composta pelas seguintes variáveis ambientais:
- Temperature: Temperatura do ambiente em graus Celsius (°C).
- Humidity: Umidade relativa do ar (%).
- Light: Nível de luminosidade medido pelo sensor (Lux).
- CO2: Concentração de dióxido de carbono no ar (ppm).
- HumidityRatio: Taxa derivada de umidade específica e temperatura.
- Occupancy (Variável Alvo): Indicador binário de presença (0 = Desocupado, 1 = Ocupado).


### Análise Exploratória (EDA)

#### Histogramas das variáveis:

#### - Temperature

  <div>
   <img width="580" height="455" alt="grafico1" src="https://github.com/user-attachments/assets/71b84f63-3080-4cea-881d-d6650d40a382" />
  </div>

#### - Humidity

   <div>
    <img width="580" height="455" alt="grafico2" src="https://github.com/user-attachments/assets/26f638fc-6894-45a4-ac1a-f19c8e80490c" />
  </div>

#### - Light

  <div>
    <img width="598" height="455" alt="grafico3" src="https://github.com/user-attachments/assets/cd645645-d96a-40e4-938c-36b8fcf63c0e" />
  </div>

#### - CO2

  <div>
    <img width="580" height="455" alt="grafico4" src="https://github.com/user-attachments/assets/0441ea3e-91a9-482f-aae4-b677a2a1d51f" />
  </div>

#### Distribuição Occupancy

  <div>
    <img width="589" height="455" alt="grafico5" src="https://github.com/user-attachments/assets/2983d5be-99f5-43f4-a433-7d9af2e9e1ea" />>
  </div>


#### Matriz de correlação.

  <div>
    <img width="785" height="682" alt="grafico6" src="https://github.com/user-attachments/assets/5fcd1f83-3bac-414e-9dde-ecb8bc54158c" />
  </div>


Principais observações
- Light (0,91): é a variável mais relacionada à ocupação. Ambientes com maior intensidade de luz tendem a estar ocupados.
- Temperature (0,56): apresenta relação positiva moderada com a ocupação.
- CO2 (0,50): também apresenta relação positiva moderada. A concentração de CO2 tende a aumentar em ambientes ocupados.
- Humidity (0,05): praticamente não apresenta correlação linear com a ocupação.
- HumidityRatio (0,26): apresenta uma relação positiva fraca.

### Preparação dos Dados

#### Tratamento dos dados

Ao verificar os dados foi identificado que não existem registros duplicados nem valores ausentes. Dessa forma, não foi necessário realizar a remoção de duplicatas ou preencher valores nulos.

#### boxplots

  <div>
    <img width="1189" height="789" alt="grafico7" src="https://github.com/user-attachments/assets/6d197db0-4c50-4575-88f7-efb8ea88923b" />
  </div>


 A análise dos boxplots identificou possíveis valores extremos nas variáveis Temperature, Light e CO2, principalmente na parte superior das distribuições. Já as variáveis Humidity e HumidityRatio não apresentaram outliers evidentes.


### Feature Engineering

Foi criada uma nova variável chamada CO2_por_Light, utilizando a concentração de CO2 dividida pela intensidade de luz acrescida de 1.

A adição de 1 ao denominador evita divisão por zero quando a intensidade de luz é igual a zero.

Após a criação, foi realizada a verificação da nova coluna, não sendo identificados valores ausentes ou infinitos.

### Separação dos dados (Treino e Teste)

Os dados foram divididos em 80% para treinamento e 20% para teste, utilizando a função train_test_split.

Foi utilizado random_state=42 para garantir a reprodutibilidade da divisão e stratify=y para preservar a proporção das classes da variável Occupancy.

Essa separação permite avaliar o modelo com dados que não foram utilizados durante o treinamento, evitando vazamento de dados (data leakage) e proporcionando uma avaliação mais confiável.


### Árvore de Decisão 

#### Comparação dos três modelos


  <div>
    <img width="791" height="137" alt="Captura de tela 2026-12-14 005449" src="https://github.com/user-attachments/assets/1d1b3012-6ce3-4247-b823-bced3e10f40b" />
  </div>


  <div>
   <img width="768" height="432" alt="Acurácia no teste por profundidade" src="https://github.com/user-attachments/assets/5b4e7a91-d1b1-4ffa-b755-4716673285b8" />
  </div>

### Conclusão do Projeto


O projeto teve como objetivo desenvolver um modelo de Machine Learning capaz de prever a ocupação de ambientes utilizando o algoritmo Árvore de Decisão.

Foram realizadas as etapas de análise exploratória, preparação dos dados, engenharia de atributos, separação entre treino e teste e treinamento de três modelos com diferentes profundidades.

O modelo com profundidade 3 apresentou o melhor resultado, alcançando acurácia final de 98,8327% no conjunto de teste.

A diferença entre a acurácia de treinamento (99,03%) e a de teste (98,83%) foi pequena, indicando boa estabilidade e ausência de sinais relevantes de overfitting.

Conclui-se que o modelo apresentou excelente desempenho na classificação da ocupação dos ambientes.











