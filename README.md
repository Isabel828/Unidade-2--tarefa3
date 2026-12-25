## Pico W com MQTT e Display OLED

Firmware em C para Raspberry Pi Pico W que conecta à rede Wi-Fi, publica mensagens periódicas em um broker MQTT e mostra o estado da conexão em um display OLED. O processamento é dividido entre os dois núcleos do RP2040.

<img src="docs/arquitetura.png" alt="Diagrama de arquitetura do firmware com MQTT" width="820">

### Funcionamento

- **Núcleo 0:** inicializa o display OLED e o LED RGB, trata as mensagens de status vindas do núcleo 1, inicia o cliente MQTT e faz as publicações.
- **Núcleo 1:** gerencia a conexão Wi-Fi.
- Os núcleos trocam eventos por uma fila circular, evitando perda de mensagens.
- Após obter endereço IP, o firmware publica `PING` no tópico `pico/PING` a cada 5 segundos.

### Tecnologias

C · Raspberry Pi Pico SDK · CMake · Wi-Fi (CYW43) · MQTT sobre lwIP · I2C (SSD1306) · Multicore (RP2040) · PWM

### Estrutura

| Arquivo | Responsabilidade |
|---|---|
| `main.c` | Núcleo 0: OLED, LED RGB, eventos e cliente MQTT |
| `main_auxiliar.c` | Núcleo 1: conexão Wi-Fi |
| `estado_mqtt.c/.h` | Exibição do estado da conexão no display |
| `configura_geral.h` | Parâmetros de rede, broker, tópico e intervalos |

### Configuração e compilação

Preencha em `configura_geral.h` os dados da sua rede e do broker (não versione credenciais reais):

```c
#define WIFI_SSID "SUA_REDE_WIFI"
#define WIFI_PASS "SUA_SENHA_WIFI"
#define MQTT_BROKER_IP "IP_DO_BROKER"
```

Requer Pico SDK, toolchain ARM e CMake. Os módulos `WIFI_/` e `OLED_/` (material da residência) devem estar na raiz do projeto.

```bash
mkdir build && cd build
cmake ..
make
```

### Contexto

Atividade da unidade 2 da residência tecnológica EmbarcaTech.

### Autora

Isabel Conceição Sousa · [LinkedIn](https://www.linkedin.com/in/isabel-sousa-49b588197) · [GitHub](https://github.com/Isabel828)
