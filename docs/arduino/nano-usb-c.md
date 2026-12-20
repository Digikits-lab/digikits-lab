---
sidebar_position: 3
title: Arduino Nano USB Type-C
---

# Arduino Nano USB Type-C

O **Arduino Nano USB Type-C** é uma placa de desenvolvimento compacta baseada no microcontrolador **ATmega328P**, indicada para projetos de automação, robótica, prototipagem e eletrônica maker.

Sua principal diferença em relação ao Arduino Nano tradicional é a utilização de um conector USB Type-C, que facilita a conexão com computadores e fontes de alimentação compatíveis.

## Pinagem do Arduino Nano USB-C

![Pinagem Arduino Nano USB-C](/img/arduino/nano-usb-c-pinout.png)


## Principais características

- Microcontrolador: ATmega328P
- Arquitetura: AVR de 8 bits
- Frequência de operação: 16 MHz
- Tensão lógica: 5 V (versão clássica)
- Memória Flash: 32 KB
- SRAM: 2 KB
- EEPROM: 1 KB
- Entradas e saídas digitais: 14
- Entradas analógicas: 8
- Saídas PWM: 6
- Comunicação: UART, SPI e I2C
- Conector USB: Type-C

:::info
As características elétricas e os componentes USB-serial podem variar conforme o fabricante e a versão da placa. Consulte a identificação dos componentes da sua unidade.
:::

## Conector USB Type-C

O conector USB Type-C permite conectar a placa ao computador utilizando um cabo USB-C.

Suas principais funções são:

- Alimentação da placa.
- Comunicação serial com o computador.
- Gravação de programas através da Arduino IDE.

**Atenção:** o conector Type-C não significa que a placa tenha alimentação USB Power Delivery. Utilize uma fonte USB convencional compatível.

## Pinagem

O Arduino Nano USB Type-C mantém a disposição de pinos do formato Nano V3, desde que seja uma versão compatível com essa especificação.

| Pino | Função |
|---|---|
| D0 | RX - UART |
| D1 | TX - UART |
| D2 a D13 | Entradas e saídas digitais |
| D3, D5, D6, D9, D10, D11 | PWM |
| A0 a A7 | Entradas analógicas |
| A4 | SDA - I2C |
| A5 | SCL - I2C |
| D10 | SS - SPI |
| D11 | MOSI - SPI |
| D12 | MISO - SPI |
| D13 | SCK - SPI |
| VIN | Entrada de alimentação |
| 5V | Alimentação de 5 V |
| 3V3 | Saída de 3,3 V |
| GND | Terra |
| RST | Reset |

## Comunicação

A placa oferece três interfaces principais de comunicação:

### UART

Utiliza os pinos:

- D0 (RX)
- D1 (TX)

### I2C

Utiliza os pinos:

- A4 (SDA)
- A5 (SCL)

### SPI

Utiliza os pinos:

- D10 (SS)
- D11 (MOSI)
- D12 (MISO)
- D13 (SCK)

## Programação na Arduino IDE

Para programar a placa:

1. Conecte o Arduino Nano USB-C ao computador.
2. Abra a Arduino IDE.
3. Acesse Ferramentas → Placa.
4. Selecione Arduino AVR Boards → Arduino Nano.
5. Selecione a porta COM correspondente.
6. Escolha o processador compatível com a placa.

:::tip
Algumas versões utilizam o bootloader antigo (ATmega328P Old Bootloader). Se ocorrer erro na gravação, experimente essa opção.
:::

## Exemplo prático: LED Blink

O exemplo abaixo faz o LED conectado ao pino D13 piscar.

```cpp
#define LED_PIN 13

void setup() {
  pinMode(LED_PIN, OUTPUT);
}

void loop() {
  digitalWrite(LED_PIN, HIGH);
  delay(1000);

  digitalWrite(LED_PIN, LOW);
  delay(1000);
}
```

## Aplicações

O Arduino Nano USB Type-C pode ser utilizado em:

- Projetos de automação residencial.
- Sistemas de monitoramento.
- Robótica educacional.
- Leitura de sensores.
- Controle de motores.
- Projetos de prototipagem.
- Sistemas embarcados.

## Arduino Nano tradicional x USB Type-C

| Característica | Nano tradicional | Nano USB-C |
|---|---|---|
| Microcontrolador | ATmega328P | ATmega328P |
| Conector | Mini USB ou Mini-B | USB Type-C |
| Programação | Arduino IDE | Arduino IDE |
| Comunicação | USB-Serial | USB-Serial |
| Formato | Nano | Nano |

Atenção: as especificações eletrônicas podem variar entre fabricantes e revisões.

## Conclusão

O Arduino Nano USB Type-C oferece a praticidade do conector moderno USB-C mantendo a proposta compacta e a compatibilidade de projetos do formato Nano V3.

É uma excelente opção para estudantes, hobbistas e desenvolvedores que trabalham com prototipagem eletrônica.
