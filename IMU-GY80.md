# Sensor GY-80
O sensor GY-80 é uma IMU de 10 DOF que integra quatro sensores, um acelerômetro, um giroscópio, um magnetômetro e um barômetro.

Esses 4 sensores são controlados por 4 CIs diferentes. Eles são:

* [L3G4200D](http://www.st.com/st-web-ui/static/active/en/resource/technical/document/datasheet/CD00265057.pdf) (3-Axis Angular Rate Sensor) - Giroscópio 3 eixos
* [ADXL345](http://www.analog.com/static/imported-files/data_sheets/ADXL345.pdf) (3-Axis Digital Accelerometer) - Acelerômetro 3 eixos
* [HMC5883L](http://www51.honeywell.com/aero/common/documents/myaerospacecatalog-documents/Defense_Brochures-documents/HMC5883L_3-Axis_Digital_Compass_IC.pdf) (3-Axis Digital Compass) - Bússola digital / Magnetômetro
* [BMP085](http://www.adafruit.com/datasheets/BMP085_DataSheet_Rev.1.0_01July2008.pdf) (Barometric Pressure Sensor) - Sensor de temperatura e pressão

![Portas IMU](http://1.bp.blogspot.com/-YY9JkuZgUB0/VA2nT0KFacI/AAAAAAAACos/lkqTypn3iCg/s1600/GY-80-Pinagem.png)

## Pinagem do GY-80
* VCC_IN - Utilize este pino para alimentar o sensor com 5v
* VCC_3.3V - Utilize este pino para alimentar o sensor com 3.3v
* GND - Conectado ao GND do Arduino
* SCL - Conectado ao pino analógico A5 do Arduino Uno (ou pino 21 do Arduino Mega)
* SDA - Conectado ao pino analógico A4 do Arduino Uno (ou pino 20 do Arduino Mega)

Mais informações podem ser encontradas nesse [link](http://www.arduinoecia.com.br/2014/09/sensor-gy-80-acelerometro-bussola-barometro.html).

# Estimando orientação com a GY-80

Usar apenas a IMU para estimar a posição é impratícavel, como é explicado nesse [link] (http://www.chrobotics.com/library/accel-position-velocity). Um erro de um grau do cálculo do vetor gravidade pode levar a um erro de posição de cerca de 17.1 metros em um intervalo de 10 segundos. Por isso, a IMU será utilizada para calcular a orientação do robô no espaço em relação ao ângulo yaw-pitch-row (Z-Y-X).

 ![Yaw](https://upload.wikimedia.org/wikipedia/commons/thumb/9/96/Aileron_yaw.gif/220px-Aileron_yaw.gif) ![Pitch](https://upload.wikimedia.org/wikipedia/commons/thumb/e/ec/Aileron_pitch.gif/220px-Aileron_pitch.gif) ![Roll](https://upload.wikimedia.org/wikipedia/commons/thumb/c/cc/Aileron_roll.gif/220px-Aileron_roll.gif)

Isso é um tipo de ângulo de euler, no qual o sistema de coordenadas de rotação se mantém constante, independente da orientação do corpo.

O código usado para obter os ângulos yaw-pitch-roll foi esse <https://github.com/vshymanskyy/GY80>. Ele precisa de algumas bibliotecas já prontas para lidar com os CIs do sensor. Elas são:
* [L3G4200D](https://github.com/pololu/l3g4200d-arduino)
* [BMP085](https://github.com/adafruit/Adafruit-BMP085-Library) (é preciso mudar o nome do .cpp e .h para BMP085, inclusive o #include dentro do .cpp)

Nesse [tutorial](https://github.com/ptrbrtz/razor-9dof-ahrs/wiki/Tutorial) é explicado como ele funciona e ensina a calibrar (**Devemos aprender a calibrar!**).

Ele usa 9 DOFs para calcular os ângulos, deve-se estudar ainda exatamente como ele faz isso.

# Placa para o sensor IMU
![Placa](https://github.com/UnbDroid/Robocore2016/blob/master/Imagens/IMUPinos.bmp)

Foi criada uma placa para abrigar o sensor, facilitar a verificação de funcionalidade, a acesso aos pinos corretos, a troca do sensor, aumentar a sua proteção e garantir que ele está sendo alimentado com a tensão correta (5v). 

Os componentes são:
* IMU GY-80
* Regulador de tensão(7805CT) de 5v 
* 10 Pinos fêmeas
* 4 Pinos machos
* 1 resistor entre 330 a 620 Ohms
* 1 LED Vermelho 5mm

O circuito que deve ser feito na placa pode ser visto na imagem abaixo.
![Circuito](https://github.com/UnbDroid/Robocore2016/blob/master/Imagens/PlacaIMU_pcb.png)

Os pinos de entrada na placa (os 4 pinos agrupados no meio), são em relação a imagem, de cima para baixo:
* A alimentação da placa(**no máximo 35V, no mínimo 5V**)
* O Ground
* O SLC
* O SDA

Os pinos SLC e SDA devem obedecer a pinagem mostrada no primeiro tópico.

**Nota: é importante lembrar que o Arduino e o módulo devem possuir o mesmo ground. Caso contrário, há perda de referência.**

O modelo 3D da placa se encontra [aqui](https://drive.google.com/open?id=0B-miZmAunwnvMUZyX3NZT3EtdVU) e o modelo no fritzing da placa se encontra [aqui](https://drive.google.com/open?id=0B-miZmAunwnvRWRzNU9aaUJJd2c).
#Referências
1. [Arduino e Cia](http://www.arduinoecia.com.br/2014/09/sensor-gy-80-acelerometro-bussola-barometro.html). Consultado em 30/05/2016 