# Ponte H

## Funcionamento

A ponte H é um driver usado em motores de corrente contínua. Basicamente ele permite que um motor funcione no sentido horário e no anti-horário. 
Seu nome faz jus ao esquema de ligação que lembra um H, já que a carga fica ligada entre quatro chaves, assim como mostrada na figura:

![Ponte H](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSauOyirLeLs9Cpm8crvznVFnvFiAGqQPjJtA&s)

A mais utilizada no dia a dia do LAICA é a Ponte H Dupla L 298N 

## Como utilizar?

Para alterar o sentido de rotação de um ou mais motores é necessário inverter o sentido da correte. Devemos nos atentar a quais chaves ligar, podendo ocasionar um curto circuito. 
É importante destacar que essas chaves não são mecânicas, ou seja, é necessário um circuito que controle cada uma delas, podendo ser controladas por microcontroladores, no caso, o Arduino. 
Por exemplo:
Se as chaves CH1 e CH4 estiverem fechadas, o motor gira para o sentido horário. Caso a CH2 e a CH3 estivessem fechadas, sentido anti-horário. 
Quando todas estão fechadas, nada acontece e quando CH1 e CH3 estão fechadas, ocasionando um curto circuito, assim como as chaves CH2 e CH4.

## Tipos

![ponte H](https://i0.wp.com/www.blogdarobotica.com/wp-content/uploads/2023/02/Figura-2-Pinos-do-driver-ponte-H-dupla-L298N.png?resize=1024%2C576&ssl=1) L298N

![Ponte H](https://cdn.awsli.com.br/2500x2500/710/710156/produto/127907367/45e22f2c9d.jpg) L9110

## Códigos de Exemplo
...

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

![](https://cdn.awsli.com.br/78/78150/produto/259334872/modulo_multiplexador_8_canais_i2c_tca9548_2-vil5tvaszs.png) I2C TCA9548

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