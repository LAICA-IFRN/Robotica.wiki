# Ponte H

## Funcionamento

A ponte H é um driver usado em motores de corrente contínua. Basicamente ele permite que um motor funcione no sentido horário e no anti-horário. 
Seu nome faz jus ao esquema de ligação que lembra um H, já que a carga fica ligada entre quatro chaves, assim como mostrada na figura:

![Ponte H](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSauOyirLeLs9Cpm8crvznVFnvFiAGqQPjJtA&s)

## Como utilizar?
No driver em questão, possui 4 saídas para a ligação de 2 motores DC, sendo OUT1 e OUT2 para um motor e OUT3 e OUT4 para outro motor. Para permitir o funcionamento da placa, é necessário alimentá-la nas entradas VCC e GND. Por Conseguinte, são utilizadas as entradas IN1, IN2, IN3 E IN4 para controlar o sentido em que cada motor irá girar, sendo os terminais IN1 e IN2 para o motor conectado à saída dos pinos OUT1 e OUT2 e os terminais IN3 e IN3 controladores do motor da outra saída. Já a entrada ENA e ENB são responsáveis por receber o sinal PWM, que permite um controle da velocidade do motor.

![ponte H](https://i0.wp.com/www.blogdarobotica.com/wp-content/uploads/2023/02/Figura-2-Pinos-do-driver-ponte-H-dupla-L298N.png?resize=1024%2C576&ssl=1)

## Tipos

![](https://images.tcdn.com.br/img/img_prod/672486/driver_ponte_h_l298n_113_1_dcdd8928e2f74f4d2a042e4ba788661a.jpg) ![](https://cdn.awsli.com.br/78/78150/produto/19324072/4af46fbddf.jpg) ![](https://www.saravati.com.br/media/catalog/product/cache/ff61517d26ace703648229d56c081b52/2/3/23f1c9696a.jpg)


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

O Multiplexador(MUX) serve principalmente para evitar usar muitas portas do Arduino.
Controlamos várias saídas do Arduino por um único fio. 

## Como utilizar?

O mais básico funciona a partir de 0 e 1, podendo formar muitas combinações de saídas, apenas é necessário indicar qual devemos utilizar. 

![](https://i0.wp.com/autocorerobotica.blog.br/wp-content/uploads/2022/10/autocore_mux.jpg?resize=768%2C432&ssl=1)

Na figura, há 4 canais, com quatro combinações diferentes de 0 e 1, para escolher qual porta sair basta deixar claro qual combinação corresponde a porta escolhida. 

![](https://i0.wp.com/autocorerobotica.blog.br/wp-content/uploads/2022/10/AUTOCORE-Branco-1500-%C3%97-1080-px.png?resize=768%2C553&ssl=1)

## Tipos

![](https://www.arduinoecia.com.br/wp-content/uploads/2024/04/Modulo-Multiplexador-16-canais-CD74HC4067-5.jpg) CD74HC4067

![](https://down-br.img.susercontent.com/file/41f28eee56bdccd667ef3e3a05ac1b23) CJMCU-4051

## Códigos de Exemplo
...

# PWM Driver

# Arduino Shield

## Funcionamento

Placas Shields são placas que podem ser acopladas ao Arduino, de forma que fica a cima com o objetivo de melhorar e adicionais capacidades. 
Cada placa tem uma especialidade diferente, alguns serve para aumentar a quantidade de pinos, a exemplo, outras servem para colocar música, conectar a placa à internet e controlar motores. 

![](https://cdn.iset.io/assets/46980/produtos/7631/arduino-shield-v5.0.jpg)

## Como utilizar?

Para utilizar, basta acoplar sobre a placa Arduino. 

## Tipos

![](https://cdn.awsli.com.br/600x1000/78/78150/produto/107764818/9f7d1c503f.jpg) 

![](https://www.msseletronica.com.br/imagens/910_355.jpg)
ProtoShield: (protoboard) 

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSzhZZgDpmaw9uMCj0ZMgZ67JA1A-RVVLUWcA&s)
Wave Shield: (saída de áudio) 

![](https://www.usinainfo.com.br/blog/wp-content/uploads/2019/11/motor-shield-l293D-scaled.jpg)
MotorShield L293D