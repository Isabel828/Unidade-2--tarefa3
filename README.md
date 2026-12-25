## Pico W com MQTT e Display OLED

**Firmware dual-core com Wi-Fi, publicação MQTT e status em display**

`C` · `Raspberry Pi Pico W` · `RP2040 dual-core` · `MQTT (lwIP)` · `SSD1306 (I2C)` · `Pinagem compatível com a BitDogLab`

[Configuração](#configuração-e-compilação) · [Funcionamento](#funcionamento) · [Hardware](#hardware-e-pinagem) · [Estrutura](#estrutura-de-pastas)

<img src="docs/arquitetura.png" alt="Diagrama de arquitetura do firmware com MQTT" width="820">

Firmware em C para Raspberry Pi Pico W que conecta à rede Wi-Fi, publica mensagens periódicas em um broker MQTT e mostra o estado da conexão em um display OLED e em um LED RGB. O trabalho é dividido entre os dois núcleos do RP2040, que se comunicam por uma fila circular.

**Residência tecnológica EmbarcaTech · Unidade 2 · Isabel Conceição Sousa**

### Sumário

- [Descrição do problema](#descrição-do-problema)
- [Objetivo](#objetivo)
- [Tecnologias](#tecnologias)
- [Hardware e pinagem](#hardware-e-pinagem)
- [Estrutura de pastas](#estrutura-de-pastas)
- [Configuração e compilação](#configuração-e-compilação)
- [Funcionamento](#funcionamento)
- [Parâmetros](#parâmetros)
- [Decisões de projeto](#decisões-de-projeto)
- [Limitações e próximos passos](#limitações-e-próximos-passos)
- [Segurança](#segurança)

### Descrição do problema

Dispositivos IoT precisam manter a conexão de rede e, ao mesmo tempo, atualizar a interface e enviar dados. Fazer tudo em um único fluxo faz a tela travar enquanto a rede conecta e pode causar perda de mensagens.

### Objetivo

- conectar o Pico W à rede Wi-Fi;
- publicar mensagens em um broker MQTT em intervalos regulares;
- exibir o estado da conexão no display OLED e no LED RGB;
- separar rede e interface em núcleos diferentes, com comunicação segura entre eles.

### Tecnologias

| Tecnologia | Uso |
|---|---|
| C e Raspberry Pi Pico SDK | Firmware |
| CYW43 | Driver do chip Wi-Fi do Pico W |
| lwIP | Pilha TCP/IP e cliente MQTT |
| `pico/multicore` | Execução no segundo núcleo do RP2040 |
| SSD1306 via I2C | Display OLED |
| PWM | Controle de cor do LED RGB |

### Hardware e pinagem

| Componente | Pinos |
|---|---|
| Display OLED SSD1306 | SDA: GPIO 14 · SCL: GPIO 15 |
| LED RGB | Vermelho: GPIO 12 · Verde: GPIO 11 · Azul: GPIO 13 |
| Wi-Fi | Chip CYW43 integrado ao Pico W |

### Estrutura de pastas

```
Unidade-2--tarefa3/
├── main.c                # Núcleo 0: OLED, LED RGB, eventos e cliente MQTT
├── main_auxiliar.c       # Núcleo 1: conexão Wi-Fi
├── estado_mqtt.c/.h      # Exibição do estado da conexão no display
├── configura_geral.h     # Pinos, rede, broker, tópico e intervalos
├── funcoes_neopixel.h
├── docs/arquitetura.png
├── CMakeLists.txt
└── pico_sdk_import.cmake
```

### Configuração e compilação

Windows, Linux ou macOS com:

- Raspberry Pi Pico SDK 1.5 ou superior (a forma mais simples é a extensão **Raspberry Pi Pico** do VS Code, que instala SDK, toolchain ARM e CMake);
- placa Raspberry Pi Pico W ou BitDogLab;
- cabo USB com dados.

1. Preencha em `configura_geral.h` os dados da sua rede e do broker:

```c
#define WIFI_SSID "SUA_REDE_WIFI"
#define WIFI_PASS "SUA_SENHA_WIFI"
#define MQTT_BROKER_IP "IP_DO_BROKER"
```

2. Os módulos `WIFI_/` e `OLED_/` (material da residência) devem estar na raiz do projeto.

3. Compile:

```bash
mkdir build && cd build
cmake ..
make
```

Para gravar: segure o botão **BOOTSEL** da placa, conecte o cabo USB, solte o botão e copie o arquivo `.uf2` gerado em `build/` para a unidade **RPI-RP2** que aparecer. A placa reinicia com o novo firmware.

Para acompanhar as mensagens publicadas, use um broker local como o Mosquitto:

```bash
mosquitto_sub -h IP_DO_BROKER -t pico/PING
```

### Funcionamento

1. O núcleo 0 inicializa o display OLED e o LED RGB e inicia o núcleo 1.
2. O núcleo 1 conecta à rede Wi-Fi e envia cada mudança de estado para a fila circular.
3. O núcleo 0 lê a fila, mostra o estado no display e no terminal serial e, quando recebe o endereço IP, inicia o cliente MQTT.
4. A cada 5 segundos, o núcleo 0 publica `PING` no tópico `pico/PING` e mostra `PING enviado...` no display.
5. Se a fila encher, a mensagem é descartada e o aviso `Fila cheia. Descartado.` aparece no display.

### Parâmetros

| Parâmetro | Valor | Descrição |
|---|---|---|
| `MQTT_BROKER_PORT` | 1883 | Porta padrão do MQTT sem TLS |
| `TOPICO` | `pico/PING` | Tópico de publicação |
| `INTERVALO_PING_MS` | 5000 | Intervalo entre publicações |
| `TAM_FILA` | 16 | Capacidade da fila entre os núcleos |

### Decisões de projeto

| Decisão | Motivo |
|---|---|
| Wi-Fi no núcleo 1 | A conexão pode demorar; isolada, não trava a interface |
| Fila circular entre os núcleos | Troca de mensagens sem perda de dados e sem acesso simultâneo à mesma variável |
| MQTT iniciado só após obter IP | Evita tentativas de conexão ao broker sem rede |
| Parâmetros centralizados em `configura_geral.h` | Facilita adaptar o firmware a outra rede ou broker |

### Limitações e próximos passos

- A conexão MQTT não usa TLS nem autenticação.
- Próximos passos: publicar dados reais de sensores (como temperatura ou nível de som), receber comandos por um tópico de assinatura e criar um dashboard para visualizar as mensagens.

### Segurança

As credenciais de rede são apenas modelos no código. Preencha os valores reais somente na sua cópia local e não envie senhas ao GitHub.

### Autora

Isabel Conceição Sousa · [LinkedIn](https://www.linkedin.com/in/isabel-sousa-49b588197) · [GitHub](https://github.com/Isabel828)
