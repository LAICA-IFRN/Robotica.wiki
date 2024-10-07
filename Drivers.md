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

# PWM Driver

# Arduino Shield