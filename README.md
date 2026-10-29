# Unidade 2 — Tarefa 3 | Pico W e MQTT

Projeto de estudo de sistemas embarcados escrito em **C**, direcionado ao **Raspberry Pi Pico W**.

## O que o código prevê

O arquivo `main.c` organiza inicialização de OLED, comunicação entre núcleos, tratamento de eventos de conexão Wi-Fi, fila circular de mensagens e envio periódico de mensagens `PING` por MQTT após obter IP.

## Tecnologias

C · Raspberry Pi Pico SDK · CMake · Wi-Fi · MQTT/lwIP · OLED/I2C · PWM.

## Arquivos encontrados

```text
Unidade-2--tarefa3/
├── main.c
├── main_auxiliar.c
├── estado_mqtt.c/.h
├── configura_geral.h
├── funcoes_neopixel.h
├── CMakeLists.txt
└── pico_sdk_import.cmake
```

## Como compilar

Instale previamente o Raspberry Pi Pico SDK, toolchain ARM e CMake. **Ainda não há instrução de build validada**, porque o `CMakeLists.txt` referencia módulos nos diretórios `WIFI_/` e `OLED_/` ausentes da listagem do repositório. Esses arquivos precisam ser restaurados ou os caminhos revisados antes de executar o processo de compilação.

## Próximas melhorias

Documentar periféricos conectados, dependências ausentes, configuração de rede sem credenciais versionadas e testes em hardware. Não foram alterados arquivos de código.

**Contexto:** atividade acadêmica de sistemas embarcados.
