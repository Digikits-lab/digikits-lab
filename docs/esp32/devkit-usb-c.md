---
sidebar_position: 3
title: ESP32 DevKit V1 USB Type-C
---

# ESP32 DevKit V1 USB Type-C

A **ESP32 DevKit V1 USB Type-C** é uma placa de desenvolvimento baseada no módulo **ESP32-WROOM-32**, com conectividade Wi-Fi e Bluetooth. Esta versão utiliza um conector USB Type-C para alimentação e comunicação serial com o computador.

> **Importante:** esta página considera a variante de 30 pinos apresentada na imagem DIGIKITS LAB. Existem placas ESP32 visualmente semelhantes com diferenças de pinagem, circuito USB-UART, regulador e disposição dos pinos. Confira sempre a serigrafia e o esquema da sua placa antes de fazer as ligações.

## Identificação da placa

- Módulo: ESP32-WROOM-32
- Variante documentada: DevKit V1, 30 pinos
- Conector: USB Type-C
- Microcontrolador: ESP32, arquitetura Xtensa LX6 dual-core
- Conectividade: Wi-Fi 2,4 GHz e Bluetooth Classic/BLE

A mudança do conector Micro-USB para USB Type-C, por si só, não altera as funções dos GPIOs do ESP32. O circuito USB-UART e o regulador de tensão podem variar conforme o fabricante da placa.

## Pinagem completa

A imagem abaixo apresenta a disposição de pinos da variante de 30 pinos usada como referência nesta documentação.

![Pinout completo ESP32 DevKit V1 USB Type-C DIGIKITS LAB](/img/esp32/esp32-devkit-usb-c-pinout.png)

## Principais características

| Característica | Especificação |
|---|---|
| Módulo | ESP32-WROOM-32 |
| CPU | Xtensa LX6 dual-core, até 240 MHz |
| SRAM | 520 KB |
| Flash | Conforme a versão do módulo; frequentemente 4 MB |
| Tensão lógica dos GPIOs | 3,3 V |
| Wi-Fi | 2,4 GHz, IEEE 802.11 b/g/n |
| Bluetooth | Bluetooth Classic e BLE |
| ADC | ADC de até 12 bits |
| DAC | Dois canais de 8 bits: GPIO25 e GPIO26 |
| Interfaces | UART, SPI, I²C, I²S, PWM |
| Conector da placa | USB Type-C |

## Pinagem por função

### Alimentação e controle

| Pino | Função |
|---|---|
| 3V3 | Saída de alimentação regulada de 3,3 V |
| VIN / 5V | Entrada de 5 V, conforme o circuito da placa |
| GND | Terra |
| EN | Habilitação/reset do ESP32; nível baixo reinicia o chip |
| BOOT | Botão associado ao GPIO0 para entrar no modo de gravação |

**Atenção:** não aplique 5 V diretamente em nenhum GPIO. Os sinais de entrada e saída do ESP32 trabalham em lógica de 3,3 V. A disponibilidade e o sentido de uso de VIN/5V dependem do projeto da placa.

### GPIOs da lateral esquerda

| Pino da placa | GPIO | Recursos principais |
|---|---:|---|
| VP | GPIO36 | ADC1_CH0; somente entrada |
| VN | GPIO39 | ADC1_CH3; somente entrada |
| D34 | GPIO34 | ADC1_CH6; somente entrada |
| D35 | GPIO35 | ADC1_CH7; somente entrada |
| D32 | GPIO32 | ADC1_CH4; Touch 9 |
| D33 | GPIO33 | ADC1_CH5; Touch 8 |
| D25 | GPIO25 | ADC2; DAC1 |
| D26 | GPIO26 | ADC2; DAC2 |
| D27 | GPIO27 | ADC2; Touch 7 |
| D14 | GPIO14 | ADC2; Touch 6 |
| D12 | GPIO12 | ADC2; Touch 5; pino de strapping |
| D13 | GPIO13 | ADC2; Touch 4 |
| GND | — | Terra |
| VIN | — | Alimentação de 5 V, conforme a placa |

### GPIOs da lateral direita

| Pino da placa | GPIO | Recursos principais |
|---|---:|---|
| D23 | GPIO23 | SPI MOSI |
| D22 | GPIO22 | I²C SCL |
| TX0 | GPIO1 | UART0 TX |
| RX0 | GPIO3 | UART0 RX |
| D21 | GPIO21 | I²C SDA |
| D19 | GPIO19 | SPI MISO |
| D18 | GPIO18 | SPI SCK |
| D5 | GPIO5 | SPI CS; pino de strapping |
| TX2 | GPIO17 | UART2 TX |
| RX2 | GPIO16 | UART2 RX |
| D4 | GPIO4 | ADC2; Touch 0 |
| D2 | GPIO2 | ADC2; Touch 2; pino de strapping |
| D15 | GPIO15 | ADC2; Touch 3; pino de strapping |
| GND | — | Terra |
| 3V3 | — | Saída de 3,3 V |

> A identificação Dxx é a serigrafia comum em muitas placas. O nome GPIO é a referência usada na programação. A posição e a serigrafia podem variar entre fabricantes.

## Interfaces de comunicação

### UART

| Interface | Transmissão (TX) | Recepção (RX) |
|---|---|---|
| UART0 | GPIO1 | GPIO3 |
| UART2 | GPIO17 | GPIO16 |

A UART0 é normalmente utilizada pelo conversor USB-UART da placa para programação e monitor serial. Ao utilizar GPIO1 e GPIO3 em outros circuitos, considere o compartilhamento com a comunicação USB-UART.

### I²C

Configuração comum:

- SDA: GPIO21
- SCL: GPIO22

Os pinos I²C podem ser remapeados por software para outros GPIOs adequados.

### SPI

Configuração VSPI comum:

- MOSI: GPIO23
- MISO: GPIO19
- SCK: GPIO18
- CS: GPIO5

### DAC

- DAC1: GPIO25
- DAC2: GPIO26

## GPIOs e cuidados importantes

- **Somente entrada:** GPIO34, GPIO35, GPIO36 e GPIO39 não podem funcionar como saídas digitais.
- **Memória Flash:** GPIO6 a GPIO11 são utilizados internamente pela memória flash do módulo e não devem ser usados como GPIOs externos.
- **Pinos de strapping:** GPIO0, GPIO2, GPIO5, GPIO12 e GPIO15 participam da configuração de inicialização. Circuitos externos conectados a esses pinos podem impedir o boot correto.
- **ADC2 e Wi-Fi:** leituras do ADC2 têm restrições quando o Wi-Fi está ativo. Para leituras analógicas durante o uso de Wi-Fi, prefira os canais ADC1.
- **Nível lógico:** os GPIOs trabalham em 3,3 V. Utilize conversores de nível quando necessário para sinais de 5 V.
- **Variações de placa:** confira o circuito e a documentação do fabricante, especialmente para alimentação, USB-UART e posição dos pinos.

## Alimentação e conector USB Type-C

O conector USB Type-C pode ser utilizado para alimentar a placa e, nas versões equipadas com conversor USB-UART, para programar o ESP32 e utilizar o monitor serial.

O conector Type-C não significa necessariamente que a placa possua USB nativo do próprio ESP32. Em muitas placas ESP32-WROOM-32, a comunicação com o computador é feita por um conversor USB-UART externo, cujo modelo varia conforme o fabricante.

Antes de alimentar a placa por VIN/5V ou pelo pino 3V3, consulte o esquema da sua versão para evitar alimentar a placa por pontos incompatíveis simultaneamente.

## Primeiro programa — Blink

O exemplo abaixo alterna o estado do GPIO2. Algumas placas possuem LED integrado nesse pino; em outras versões, pode ser necessário utilizar um LED externo com resistor.

```cpp
const int LED = 2;

void setup() {
  pinMode(LED, OUTPUT);
}

void loop() {
  digitalWrite(LED, HIGH);
  delay(500);

  digitalWrite(LED, LOW);
  delay(500);
}
```

### Montagem com LED externo

1. Conecte o GPIO2 a um resistor adequado.
2. Conecte o resistor ao ânodo do LED.
3. Conecte o cátodo do LED ao GND.
4. Carregue o programa e observe o LED piscar.

Use resistor limitador de corrente e respeite os limites elétricos do GPIO.

## Programação na Arduino IDE

1. Instale a Arduino IDE.
2. Adicione o suporte às placas ESP32 conforme as instruções oficiais do projeto Arduino-ESP32.
3. Conecte a placa ao computador com um cabo USB Type-C que suporte transferência de dados.
4. Selecione uma placa ESP32 compatível com o módulo utilizado.
5. Selecione a porta serial correspondente.
6. Compile e carregue o programa.

Se a gravação não iniciar automaticamente, algumas variantes exigem pressionar BOOT durante o início do processo de upload.

## Problemas comuns

### A placa não aparece na porta serial

- Confirme se o cabo USB Type-C suporta dados; alguns cabos servem apenas para alimentação.
- Verifique se o driver do conversor USB-UART está instalado.
- Teste outra porta USB e outro cabo.
- Confira se o conector está encaixado corretamente.

### Falha ao gravar o programa

- Confirme a placa selecionada e a porta serial.
- Feche outros programas que estejam usando a porta.
- Tente iniciar o upload mantendo o botão BOOT pressionado e solte-o quando a gravação começar, se necessário.
- Verifique a alimentação e a qualidade do cabo.

### O ESP32 reinicia ou não inicia

- Desconecte circuitos externos dos pinos de strapping.
- Verifique se GPIO0, GPIO2, GPIO5, GPIO12 e GPIO15 estão em níveis adequados durante a inicialização.
- Confira a alimentação e evite sobrecarregar a saída de 3,3 V.

## Aplicações

- Internet das Coisas (IoT)
- Automação residencial e industrial
- Estações meteorológicas
- Robótica e controle de motores
- Monitoramento de sensores
- Comunicação Wi-Fi e Bluetooth
- Servidores Web embarcados
- Telemetria e MQTT

## Referências técnicas

- [Datasheet ESP32-WROOM-32 — Espressif Systems](https://www.espressif.com/sites/default/files/documentation/esp32-wroom-32_datasheet_en.pdf)
- [Guia ESP32-DevKitC — Espressif Systems](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32/esp32-devkitc/user_guide.html)
- [Documentação GPIO — ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/peripherals/gpio.html)
- [Arduino-ESP32 — Documentação oficial](https://docs.espressif.com/projects/arduino-esp32/en/latest/)

---

*Documentação DIGIKITS LAB. Confirme sempre a variante física da placa antes de conectar circuitos externos.*
