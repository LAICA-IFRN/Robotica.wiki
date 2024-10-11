# Sensor de Linha
## Funcionamento

Um sensor de linha infravermelho funciona com base no princípio da reflexão, emitindo radiação infravermelha e captando o retorno dessa radiação. Diferentes quantidades de radiação são refletidas de volta ao sensor dependendo da superfície. O dispositivo possui um emissor e um receptor de sinais infravermelhos, bem como alguns sensores podem ter um trimpot para ajustar a precisão da intensidade luminosa. Pode ser usado para identificar objetos ou em robôs seguidores de linha, que combinam motores, sensores e inteligência artificial para percorrer percursos no menor tempo possível.

![Sensor de Linha](https://europe1.discourse-cdn.com/arduino/optimized/4X/7/9/d/79de437bed54e25c97822f380f89e7fe8cb9ff03_2_187x250.jpeg)

## Como utilizar?

O sensor deve ser colocando na parte de baixo do robo, que deve ter pelo menos um sensor para conseguir seguir a linha. Vale salientar que cada sensor tem uma distancia para a detecção, sendo responsabilidade da equipe saber quais os limites de posicionamento e distância do sensor.

![Sensor de Linha no Robô](https://europe1.discourse-cdn.com/arduino/original/4X/d/4/6/d460b00e556088ede72778eabbaf7fb7990f70f2.jpeg)

Alguns sensores podem ser utilizados de forma análogica e digital.

## Tipos

![Sensor de linha](https://encrypted-tbn2.gstatic.com/shopping?q=tbn:ANd9GcSL5HjRErNQ0TslJoqRLKveRL5h4xHV_ac1k50mBEjTnSzKwB4_3u6NrzGM5eW3yC18Qd64BD9tI7dMNiU_6XFcYbhvHMmdpyv0XqTOb0pwTEqMD3YDxRJEIT7zcf49-SSVf0KViA&usqp=CAc)
![Sensor de Linha](https://encrypted-tbn3.gstatic.com/shopping?q=tbn:ANd9GcTNjcRXgGzrv1LJLst1YxnhFKXcuMb0pib6-AtP69pwWv3fBiBQRJnfZkP3rh0RhpbH3cVjjJacUZB-AeFEUe6K5wsszCqv-54snZPJAEjd4W3G-JDkTjMNtexybJYTRCxTBTvUS9M&usqp=CAc)
![Matriz de Sensores](https://encrypted-tbn0.gstatic.com/shopping?q=tbn:ANd9GcTyKNcVH5bYgRy1SIFW7E0h-2hyY3dTFwR4ax0GGvv3g-neY45EcFgNIerRp7203tXgMMCK01WXRM3NhPVwXAupYaNSf0G4pzPQndQSIf4824gzlnDF90u67f2-ZIlwSZduQCdnDZEO&usqp=CAc)

## Códigos de Exemplo

```
void setup() {
    Serial.begin(9600);
    pinMode(A0, INPUT); // initialize Right sensor as an inut
    pinMode(A1, INPUT); // initialize Left sensor as as input
}

void loop() {
    // Lendo Sensores
    int LEFT_SENSOR = analogRead(A0);
    int RIGHT_SENSOR = analogRead(A1);

    Serial.print(LEFT_SENSOR); // Imprime na serial o valor do sensor esquerdo
    Serial.print(" ");
    Serial.println(RIGHT_SENSOR); // Imprime na serial o valor do sensor direito

    // A partir daqui seria o código de atuação
}

```

# Sensor Ultrassônico
## Funcionamento

O sensor ultrassônico HC-SR04 funciona com base no princípio de propagação de ondas sonoras, especificamente ondas de alta frequência que são inaudíveis para os seres humanos. Ele é utilizado para medir a distância entre o sensor e alguma superfície. Essa medição é feita a partir do tempo que a onda leva para se propagar até a superfície mais próxima, refletir e retornar ao sensor. Assim, como temos a velocidade de propagação do som e o tempo, é possível calcular a distância percorrida pela onda sonora.

![](https://cdn.discordapp.com/attachments/878076347468120094/1294378179678441543/p_rtfikhyr.png?ex=670acb1e&is=6709799e&hm=86aebbff739f6e535d80fd733578d324b21cdcfe47af6f30b336c3d60b7c3454&)

## Como utilizar?

O sensor deve ser posicionado no local que melhor atenda à finalidade do seu uso. Por exemplo, se o interesse do usuário é medir a altura de algum objeto, o sensor deve ser colocado em cima do objeto, com seu emissor de ondas voltado para o solo. Ou, se o objetivo é medir a distância entre um robô e uma parede à sua frente, o sensor precisa ser posicionado na vertical. A equipe deve se atentar à maneira de posicioná-lo, verificando se não há algo obstruindo a propagação do som. É importante ressaltar que o sensor em questão possui limitações, podendo medir distâncias entre 2 cm e 4 m.

![](https://cdn.discordapp.com/attachments/878076347468120094/1294378253674610718/Design_sem_nome.png?ex=670acb30&is=670979b0&hm=e469982ada82d39f34a326cb2afdef10b0383fdd6da15ce116c8623a8dd3bf2f&)
## Tipos

![](https://cdn.discordapp.com/attachments/878076347468120094/1294378179997339708/uyfr.png?ex=670acb1e&is=6709799e&hm=066ab6aa109b05ebd6fa4f5e0b5cf3641aa09ad1d761bb4bee6d0e2589bc4ad5&)
## Códigos de Exemplo

```
// Definindo os pinos do sensor
const int trigPin = 2;  // Pino TRIG
const int echoPin = 3; // Pino ECHO

void setup() {
  // Inicializa a comunicação serial
  Serial.begin(9600);
  
  // Define os modos dos pinos
  pinMode(trigPin, OUTPUT); // TRIG como saída
  pinMode(echoPin, INPUT);  // ECHO como entrada
}

void loop() {
  // Inicializa o pino TRIG como baixo
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);

  // Emite um pulso de 10 microsegundos no TRIG
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  // Leitura do tempo de retorno no pino ECHO
  long duration = pulseIn(echoPin, HIGH);

  // Calcula a distância em centímetros
  long distance = duration * 0.034 / 2;

  // Exibe a distância no Serial Monitor
  Serial.print("Distância: ");
  Serial.print(distance);
  Serial.println(" cm");

}
```
# Sensor RGB
## Funcionamento
O sensor RGB TCS34725 dispõe de um conjunto de fotodiodos que captam a luz refletida pela superfície, que está próxima ao sensor, e converte essa coloração para valores digitais, retornando valores para o sistema de cores RGB e para claridade, ou seja, a intensidade de vermelho, verde e azul. Dentro do sistema, a combinação deles resultam na cor e tonalidade observada pelo sensor.
 
## Como utilizar?
Com finalidade na robótica, o sensor deve ser posicionado na parte inferior do robô com seus componentes elétricos voltados para a superfície que deseja fazer a leitura de cor, sendo responsabilidade da equipe conferir se o lugar fixado é próprio para a leitura desejada. Por se tratar de um sensor que utiliza da comunicação por canal I2C, é necessário fazer uso de pelo menos duas bibliotecas, uma para a comunicação entre sensor e arduino e outra para obtenção de dados do sensor.

## Tipos

![](https://cdn.discordapp.com/attachments/878076347468120094/1294378179385102477/ougvkj.png?ex=670acb1e&is=6709799e&hm=15c331e8f212d7669acd48bba7ac88421b5a9201642b3a69dbaea875292d30bd&) ![](https://cdn.discordapp.com/attachments/878076347468120094/1294378178432995430/kjfc.png?ex=670acb1e&is=6709799e&hm=20f5edba6528f72971d4fb0be4b8bdae5c97c699f7aae7694b86c58a3d940424&) ![](https://cdn.discordapp.com/attachments/878076347468120094/1294378178172682270/jhgdj.png?ex=670acb1e&is=6709799e&hm=7512ef73b53e84bbc7c32bca06b6930dc52316dc8e4c4f056ad5b9a95a990c59&) ![](https://cdn.discordapp.com/attachments/878076347468120094/1294378289133125652/dadojfhbsl.png?ex=670acb38&is=670979b8&hm=7f93d8de703f15ba01f1b757fad7bb66f1ec3997185980cbf2b095a99fb62278&)

## Códigos de Exemplo

```
#include <Wire.h>                   // Inclui a biblioteca Wire para comunicação I2C
#include <Adafruit_TCS34725.h>     // Inclui a biblioteca para o sensor TCS34725

// Cria uma instância do sensor TCS34725
// Configura o tempo de integração para 50ms e ganho para 1x
Adafruit_TCS34725 tcs = Adafruit_TCS34725(TCS34725_INTEGRATIONTIME_50MS, TCS34725_GAIN_1X);

void setup() {
  Serial.begin(9600);              // Inicia a comunicação serial a 9600 bps
  Serial.println("Iniciando o sensor TCS34725...");

  // Inicializa o sensor TCS34725
  if (tcs.begin()) {
    Serial.println("Sensor TCS34725 iniciado com sucesso!");
  } else {
    // Se o sensor não for encontrado, exibe uma mensagem de erro
    Serial.println("Não foi possível encontrar o sensor TCS34725. Verifique a conexão.");
    while (1); // Para o programa se o sensor não for encontrado
  }
}

void loop() {
  uint16_t r, g, b, c;            // Variáveis para armazenar os valores de R, G, B e C

  // Lê os valores brutos do sensor
  tcs.getRawData(&r, &g, &b, &c);

  // Imprime os valores de R, G e B no Serial Monitor
  Serial.print("R: "); Serial.print(r);  // Imprime o valor de R
  Serial.print(" G: "); Serial.print(g);  // Imprime o valor de G
  Serial.print(" B: "); Serial.println(b); // Imprime o valor de B

  delay(1000); // Espera 1 segundo antes da próxima leitura
}
```

# Sensor Laser
## Funcionamento
Igualmente ao ultrassônico, os sensores a laser tem como objetivo medir as distancias  de certos objetos. Diferente do ultrassônico, ele funciona a partir da emissão de uma onda luminosa modulada por um laser, que reflete no objeto a sua frente, para medi-lo. Quando a luz é refletida e recebida novamente pelo sensor, a partir do tempo decorrido entre envio e recebimento, é possível calcular a distância obtendo-o juntamente da velocidade em que a luz percorre o ambiente.

![](https://embarcados.com.br/wp-content/uploads/2020/10/Figura-3.jpg.webp)

## Como utilizar?
O mais indicado para o uso com finalidades robóticas é o sensor a laser Vl53l0x. Para poder integrá-lo ao arduino, utiliza-se a comunicação por I2C com as portas SCL e SDA. Além disso, para facilitar, é necessário o uso de bibliotecas para o sensor. A mais indicada é a biblioteca "[Adafruit_VL53L0X](https://www.arduino.cc/reference/en/libraries/adafruit_vl53l0x/)". Em relaçao ao seu posicionamento, fica a critério da equipe decidir a posição que mais lhes convêm.

## Tipos
![](https://cdn.discordapp.com/attachments/878076347468120094/1294378254484111440/efdljve.png?ex=670acb30&is=670979b0&hm=afcb3e09675310ef09d28b297c46c6958678e4c535b19bef54e2e3c68c9382f4&) ![](https://cdn.discordapp.com/attachments/878076347468120094/1294378252126785556/Design_sem_nome_1.png?ex=670acb2f&is=670979af&hm=ffd4e367b33a1a3ffe7745403346ee609067e255802023256545838585585bce&) ![](https://cdn.discordapp.com/attachments/878076347468120094/1294378252126785556/Design_sem_nome_1.png?ex=670acb2f&is=670979af&hm=ffd4e367b33a1a3ffe7745403346ee609067e255802023256545838585585bce&)

## Códigos de Exemplo
```
#include <Wire.h>                     // Inclui a biblioteca Wire para comunicação I2C
#include <Adafruit_VL53L0X.h>        // Inclui a biblioteca Adafruit para o sensor VL53L0X

// Cria um objeto para o sensor VL53L0X
Adafruit_VL53L0X lox = Adafruit_VL53L0X();

void setup() {
  Serial.begin(115200);              // Inicializa a comunicação serial a 115200 bps
  Serial.println("VL53L0X Laser Distance Sensor Test"); // Mensagem inicial

  // Tenta inicializar o sensor
  if (!lox.begin()) {
    Serial.println("Falha ao encontrar o sensor VL53L0X!"); // Mensagem de erro se não encontrar o sensor
    while (1) { delay(10); }       // Para o programa aqui em caso de falha
  }
  Serial.println("Sensor VL53L0X encontrado!"); // Mensagem de sucesso
}

void loop() {
  VL53L0X_RangingMeasurementData_t measure; // Estrutura para armazenar os dados da medição
  
  // Realiza a medição de distância; 'false' evita imprimir a saída automaticamente
  lox.rangingTest(&measure, false); 

  // Verifica se a medição é válida (RangeStatus diferente de 4)
  if (measure.RangeStatus != 4) {  
    Serial.print("Distância (mm): "); // Imprime a distância medida
    Serial.println(measure.RangeMilliMeter); // Mostra a distância em milímetros
  } else {
    Serial.println("Sensor fora de alcance"); // Mensagem se o sensor não conseguir medir
  }
  
  delay(100); // Espera 100 ms antes da próxima medição
}

```

# Sensor Acelerômetro
## Funcionamento
O sensor acelerômetro, em especifico o MPU6050, funciona com dois parâmetros, na detecção de aceleração e velocidade angular do sensor nos 3 eixos (X, Y e Z), baseados na gravidade da terra. Uma vez que são obtidos esses parâmetros, é possível se calcular a inclinação do sensor e a sua rotação.

![](https://cdn.discordapp.com/attachments/878076347468120094/1294378180311908442/wegfhkmrffuhyt.png?ex=670acb1e&is=6709799e&hm=b56d8e5d1de5df647ea58991a0b33aefc043606f99ea8fac0c52eefeadae121b&) 

## Como utilizar?
Para fins de robótica, o sensor pode ser fixado da forma que a equipe achar mais conveniente, sendo um ponto importante que essa fixação seja forte, para evitar que haja folgas e o referido componente venha a entregar valores imprecisos. Para projetos de iniciantes, é recomendado o uso da biblioteca "[MPU6050_tockn.h](https://www.arduino.cc/reference/en/libraries/mpu6050_tockn/)" para arduino.ide.

**tirar foto do robô quando voltar do recesso**

O sensor citado utiliza da comunicação por I2C do microcontrolador.

## Tipos

![](https://cdn.discordapp.com/attachments/878076347468120094/1294378288088616960/2.png?ex=670acb38&is=670979b8&hm=9ecf4f2b3d927de57408c62ece719b5bef36a5cca68073fc3e6eacb7bab28d46&) ![](https://cdn.discordapp.com/attachments/878076347468120094/1294378287610597458/1.png?ex=670acb38&is=670979b8&hm=caad1f559b833466edf829fda1a4d3e0551a1f56b05e8f3083f3f11df04d8c85&)
Obs.: Cada tipo de sensor acima possui um tipo de integração ao arduino diferente.

## Códigos de Exemplo
```
#include <MPU6050_tockn.h>  // Inclui a biblioteca "MPU6050_tockn", que facilita a interface com o sensor MPU6050
#include <Wire.h>           // Inclui a biblioteca Wire para permitir a comunicação I2C

MPU6050 mpu6050(Wire);  // Cria um objeto da classe MPU6050, que usará a comunicação I2C

void setup() {
  Serial.begin(9600);  
  Wire.begin();          // Inicia a comunicação I2C
  mpu6050.begin();       // Inicializa o sensor MPU6050
  mpu6050.calcGyroOffsets(true);  // Calibração do sensor para tomar como ponto 0 o estado inicial do sensor
}

void loop() {
  mpu6050.update();  // Atualiza os valores lidos do sensor (acelerômetro e giroscópio)

  // Exibe o ângulo de inclinação (em graus) nos eixos X, Y e Z calculado a partir dos dados do giroscópio
  Serial.print("angleX : ");          
  Serial.print(mpu6050.getAngleX());  // Obtém o ângulo calculado no eixo X
  Serial.print("\tangleY : ");
  Serial.print(mpu6050.getAngleY());  // Obtém o ângulo calculado no eixo Y
  Serial.print("\tangleZ : ");
  Serial.println(mpu6050.getAngleZ()); // Obtém o ângulo calculado no eixo Z
}
```