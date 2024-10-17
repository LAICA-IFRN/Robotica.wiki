# Ponte H

## Funcionamento

A ponte H é um driver usado em motores de corrente contínua. Basicamente ele permite que um motor funcione no sentido horário e no anti-horário. 
Seu nome faz jus ao esquema de ligação que lembra um H, já que a carga fica ligada entre quatro chaves, assim como mostrada na figura:

![](https://cdn.discordapp.com/attachments/878076347468120094/1294378178768535593/mgxzsd.png?ex=670e16de&is=670cc55e&hm=7a9737e70754b7969d97f2f85bd2026f05c6c82f3279e1c7b717c62de1af1362&)

## Como utilizar?
No driver em questão, possui 4 saídas para a ligação de 2 motores DC, sendo OUT1 e OUT2 para um motor e OUT3 e OUT4 para outro motor. Para permitir o funcionamento da placa, é necessário alimentá-la nas entradas VCC e GND. Por Conseguinte, são utilizadas as entradas IN1, IN2, IN3 E IN4 para controlar o sentido em que cada motor irá girar, sendo os terminais IN1 e IN2 para o motor conectado à saída dos pinos OUT1 e OUT2 e os terminais IN3 e IN3 controladores do motor da outra saída. Já a entrada ENA e ENB são responsáveis por receber o sinal PWM, que permite um controle da velocidade do motor.

![](https://cdn.discordapp.com/attachments/878076347468120094/1294378255050080367/iw4t.png?ex=670e16f0&is=670cc570&hm=b706c9621f3fa3d606a4d72376ebda1720f4742e90d57424d877b1f6f8b29bca&)

## Tipos

![](https://cdn.discordapp.com/attachments/878076347468120094/1294378252432965723/Design_sem_nome_2.png?ex=670e16ef&is=670cc56f&hm=ed0ca3894e4dae7f3f8133b28c0a02c00f9b993c677c0d3652b1f46f33a68349&) ![](https://cdn.discordapp.com/attachments/878076347468120094/1294378252768645210/Design_sem_nome_3.png?ex=670e16ef&is=670cc56f&hm=fda3d6407f62497eaec446688c25e5b91dd18fb95814ba0d48808755ef5e1300&) ![](https://cdn.discordapp.com/attachments/878076347468120094/1294378253108252865/Design_sem_nome_4.png?ex=670e16ef&is=670cc56f&hm=c0980285f79790a586291f0d10352c454a2bf93a922c9dcc6a49b790d12e3047&)

## Códigos de Exemplo

```
// Definindo os pinos do motor A
const int motorA_IN1 = 2;
const int motorA_IN2 = 3;
const int motorA_ENA = 4;

// Definindo os pinos do motor B
const int motorB_IN1 = 5;
const int motorB_IN2 = 6;
const int motorB_ENB = 7;

void setup() {
  // Inicializando os pinos como saída
  pinMode(motorA_IN1, OUTPUT);
  pinMode(motorA_IN2, OUTPUT);
  pinMode(motorA_ENA, OUTPUT);
  
  pinMode(motorB_IN1, OUTPUT);
  pinMode(motorB_IN2, OUTPUT);
  pinMode(motorB_ENB, OUTPUT);
}

void loop() {
  // Mover motor A para frente
  digitalWrite(motorA_IN1, HIGH);
  digitalWrite(motorA_IN2, LOW);
  analogWrite(motorA_ENA, 255); // Velocidade máxima

  // Mover motor B para frente
  digitalWrite(motorB_IN1, HIGH);
  digitalWrite(motorB_IN2, LOW);
  analogWrite(motorB_ENB, 255); // Velocidade máxima
  delay(2000); // Tempo de execução

  // Parar motores
  pararMotores();
  delay(1000); // Espera 1 segundo

  // Mover motor A para trás
  digitalWrite(motorA_IN1, LOW);
  digitalWrite(motorA_IN2, HIGH);
  analogWrite(motorA_ENA, 255); // Velocidade máxima

  // Mover motor B para trás
  digitalWrite(motorB_IN1, LOW);
  digitalWrite(motorB_IN2, HIGH);
  analogWrite(motorB_ENB, 255); // Velocidade máxima
  delay(2000); // Tempo de execução

  // Parar os motores utilizando uma função
  pararMotores();
  delay(1000); // Espera 1 segundo
}

void pararMotores() {
  digitalWrite(motorA_IN1, LOW);
  digitalWrite(motorA_IN2, LOW);
  analogWrite(motorA_ENA, 0); // Parar motor A

  digitalWrite(motorB_IN1, LOW);
  digitalWrite(motorB_IN2, LOW);
  analogWrite(motorB_ENB, 0); // Parar motor B
}

```

# Multiplexador

## Funcionamento
O módulo multiplexador é um driver usado com a finalidade de ampliar a quantidade de dispositivos de comunicação I2C em um único barramento, chegando até a 8 componentes por módulo ou 64, quando usado mais de um módulo em cascata. O multiplexador permite endereçar o barramento o qual deseja usar, o que possibilita expandir os canais I2C.


## Como utilizar?
Para utilizá-lo, a alimentação nos pinos VIN e GND com tensões entre 1,65V a 5,5V. Em seguida, requer que seja feita a conexão do barramento I2C do módulo com o Arduino nos pinos SDA e SCL. Por ser possível usar até 8 placas em cascata, é necessário atribuir um endereço/numeração a partir dos pinos A0, A1 e A2 por uma sistema binário, o qual a porta tem valor 1 quando aterrada ao GND, dessa forma, a numeração obedece a tabela a seguir. Feitas as devidas conexões, estão a disposições do usuário 8 canais numerados de SC0 a SC7 e SD0 a SD7.
Para a programação, é preciso fazer uso da biblioteca básica do "Wire.H", que tem como objetivo gerenciar os dispositivos I2C.

![](https://cdn.discordapp.com/attachments/878076347468120094/1296562013681619096/jhgfd.png?ex=6712bcf9&is=67116b79&hm=3ed58597ece3e1a0abe5ddd135503ffa826fef99626bbe83aa827e8a1cc469dc&) ![](https://cdn.discordapp.com/attachments/878076347468120094/1296562013958312027/sdaf_.png?ex=6712bcf9&is=67116b79&hm=a275dae0b5a22df4a14bcb5aca7b3ee509ac828d2b4c24feffafb9464a048b14&)
## Tipos
![](https://cdn.discordapp.com/attachments/878076347468120094/1296562013169913907/Design_sem_nome_6.png?ex=6712bcf8&is=67116b78&hm=1ddc93eca5d1aac35c14fe1b1948689fdb61c530a68318c8d6798fe85272e0d3&) ![](https://cdn.discordapp.com/attachments/878076347468120094/1296562013404659786/hgf.png?ex=6712bcf8&is=67116b78&hm=f108b201edb6d116c418461232f6f9738cac80b50676cfe80fb6c13be337bce5&)

## Códigos de Exemplo
```
#include <Wire.h>

// Endereço I2C do TCA9548A
#define TCA9548A_ADDRESS 0x70

// Função para ativar um canal específico no TCA9548A
void tcaSelect(uint8_t channel) {
  if (channel > 7) return; // Verifica se o canal está entre 0 e 7
  Wire.beginTransmission(TCA9548A_ADDRESS); // Inicia a comunicação com o TCA9548A
  Wire.write(1 << channel); // Envia o comando para ativar o canal escolhido
  Wire.endTransmission(); // Finaliza a comunicação
}

void setup() {
  Wire.begin(); // Inicia a comunicação I2C
  Serial.begin(9600); // Inicia a comunicação serial para monitoramento
  
  // Ativa cada canal do TCA9548A
  for (uint8_t i = 0; i < 8; i++) {
    tcaSelect(i); // Seleciona o canal i
    Serial.print("Canal "); // Imprime o número do canal selecionado
    Serial.print(i);
    Serial.println(" selecionado."); // Mensagem de confirmação

    // Aqui você pode adicionar o código para interagir com o dispositivo conectado ao canal
    // Por exemplo, ler dados de um sensor ou fazer uma ação.
    
    delay(1000); // Aguarda um segundo antes de mudar para o próximo canal
  }
}

void loop() {
  // O loop principal está vazio, pois só precisamos testar os canais uma vez no setup. De acordo com a necessidade do usuário, desenvolve-se o código
}

```
# Arduino Shield

## Funcionamento

Placas Shields são placas que podem ser acopladas ao Arduino, de forma que fica a cima com o objetivo de melhorar e adicionais capacidades. 
Cada placa tem uma especialidade diferente, alguns serve para aumentar a quantidade de pinos, a exemplo, outras servem para colocar música, conectar a placa à internet e controlar motores. 

![](https://cdn.discordapp.com/attachments/878076347468120094/1294378253108252865/Design_sem_nome_4.png?ex=670e16ef&is=670cc56f&hm=c0980285f79790a586291f0d10352c454a2bf93a922c9dcc6a49b790d12e3047&)

## Como utilizar?

Para utilizar, basta acoplar sobre a placa Arduino. 

## Tipos

![](https://cdn.discordapp.com/attachments/878076347468120094/1294378288873209946/4.png?ex=670e16f8&is=670cc578&hm=beeee163f1f639ce6be40e98894bd8644631bce9c6ed17af561650ca4194f472&) 
![](https://cdn.discordapp.com/attachments/878076347468120094/1294378288382349382/3.png?ex=670e16f8&is=670cc578&hm=bc3930d1cd45b7ea19dfa5797537a1b7a9d03a320ee2f50e6e6cf3ebdd1a276e&) 
![](https://cdn.discordapp.com/attachments/878076347468120094/1294378253360042017/Design_sem_nome_5.png?ex=670e16ef&is=670cc56f&hm=b5ba997ae7148122a017d2b26c9b290321243dd3af38da7573619177108c1f60&)
![](https://cdn.discordapp.com/attachments/878076347468120094/1294378180550856735/xgsdxfrg.png?ex=670e16de&is=670cc55e&hm=dac0852d8668839ae7c190426db896288eff1c6f2768f0035e5b1bad0adc7da7&)