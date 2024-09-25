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

# Sensor RGB

# Sensor Laser

# Sensor Acelerômetro