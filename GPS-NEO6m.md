# Sensor GPS NEO-6m

## Pinagem do GPS
* GND - Use este pino para alimentar o sensor com 5V
* RX - entrada de dados serial
* TX - saida de dados serial
* VCC - Conectado ao GND do arduino

# Obtendo dados do GPS
Para a leitura dos dados do GPS, foram utilizadas funções da biblioteca TinyGPS++. 
Para a instalação e para a explicação do uso de algumas funções desta biblioteca com alguns exemplos de código, acesse o link que se encontra [aqui] (http://arduiniana.org/libraries/tinygpsplus/) 

A TinyGPS++ fornece métodos compactos e de fácil uso para extrair a posição, data, horário, altitude, longitude, velocidade e rota dos dipositivos GPS.

Pode-se testar o módulo GPS utilizando os exemplos de código que vem junto com a instalação da TinyGPS (BasicExample, DeviceExample, FullExample..). 

# Algumas observações 
Para a obtenção de dados do GPS foi necessário que ele estivesse em um ambiente ao ar livre e que o baud rate padrão da conexão serial que o GPS estabelece com o arduino é 9600.
É importante lembrar também que o Arduino e o módulo devem possuir o mesmo ground. Caso contrário, há perda de referência.