# Sistema embarcado de monitoramento veicular

**Detecção de crianças sozinhas e de riscos ambientais em tempo real**

Protótipo que combina sensores ambientais, visão computacional e notificações para identificar uma possível criança sozinha em um veículo sob condições de risco. Um ESP32 monitora temperatura, umidade e monóxido de carbono (CO); uma Raspberry Pi coordena a observação por câmera OAK-D e, quando o alerta é confirmado, envia a evidência pelo Telegram.

> Este documento organiza o conteúdo da [apresentação do projeto](slideEmbarcados.pptx). O repositório contém a apresentação e este README com suas imagens; os códigos, modelos de IA e arquivos de configuração citados nos slides não estão disponíveis aqui.

## Arquitetura

| Módulo | Hardware ou software | Responsabilidade |
|----|----|----|
| Sensorial | ESP32 / Heltec LoRa32, DHT22 e MQ-9 | Medir temperatura, umidade e CO; classificar riscos locais. |
| Visão computacional | Raspberry Pi 4, câmera OAK-D e modelos YOLO em OpenVINO | Detectar criança e adulto durante a observação. |
| Servidor e alertas | Flask (Python) e Telegram | Receber eventos, coordenar a decisão e enviar notificações. |

O diagrama da apresentação organiza esses componentes em quatro camadas: **sensorial** (ESP32, DHT22 e MQ-9), **rede** (Wi-Fi e HTTP/REST), **inteligência** (Raspberry Pi 4, OAK-D e YOLO11) e **aplicação** (Telegram).

 ![Diagrama das camadas sensorial, de rede, de inteligência e de aplicação](docs/images/arquitetura.png)

### Fluxo de operação


1. O ESP32 lê os sensores a cada 2 segundos e avalia separadamente o risco térmico e o risco de CO.
2. Após 30 leituras consecutivas em estado de risco, aproximadamente 60 segundos, envia um evento JSON por Wi-Fi ao servidor Flask na Raspberry Pi.
3. O servidor inicia uma observação pela OAK-D e avalia as detecções de criança e adulto ao longo do tempo.
4. Se os critérios de confirmação forem atendidos, salva o melhor frame anotado e envia um alerta com imagem e dados dos sensores pelo Telegram.

### Montagem apresentada

| Módulo 1: sensores e ESP32 | Módulo 2: Raspberry Pi e OAK-D |
|----|----|
|  ![Protótipo do módulo sensorial com ESP32, DHT22 e MQ-9](docs/images/modulo-sensorial.png) |  ![Protótipo do módulo de visão com Raspberry Pi e OAK-D](docs/images/modulo-visao.png) |

## Módulo sensorial e comunicação

O **DHT22** mede temperatura e umidade no interior do veículo. O **MQ-9** mede CO em partes por milhão (ppm) e usa calibração automática da resistência de linha de base em ar limpo. O sistema mantém indicadores independentes para risco térmico, baseado em temperatura e umidade, e risco de gás, quando o CO ultrapassa **30 ppm**. A apresentação não especifica os limiares numéricos do risco térmico.

O ESP32 usa **Wi-Fi** para transmitir os dados à Raspberry Pi, com reconexão automática e potência de RF configurada em **8,5 dBm**. O envio é feito por `POST /lora_event` com dados dos sensores e indicadores locais de risco. Embora a placa seja uma Heltec LoRa32 e o endpoint tenha “lora” no nome, a comunicação descrita nos slides é Wi-Fi/HTTP.

Exemplo de payload apresentado:

```json
{
  "temperatura": 38.5,
  "umidade": 72.5,
  "co": 35.2,
  "risco_termico": true,
  "risco_mq9": true
}
```

Uma captura do módulo 1 mostra uma **emergência confirmada por risco térmico do DHT22**, com resposta HTTP 200. O evento registrado continha `temperatura: 32.9`, `umidade: 89.9`, `co: 1.362209`, `risco_termico: true`, `risco_mq9: false`, `risco: true` e `sensor_risco: "DHT22"`.

 ![Registro de envio do payload JSON pelo módulo sensorial](docs/images/payload-real.png)

## Visão computacional

A câmera **OAK-D (OpenCV AI Kit with Depth)** é conectada à Raspberry Pi. A apresentação descreve inferência local, sem depender de servidores externos, com o modelo YOLO11 otimizado em OpenVINO. Um modelo YOLOv8n alternativo amplia a cobertura de classes.

| Parâmetro | Valor |
|----|----|
| Resolução de entrada | 320 × 320 pixels |
| Limiar bruto do YOLO | 0,25 |
| Confiança mínima considerada | 0,60 |
| Classes do modelo principal | `child`, `adultface` |
| Classes do modelo alternativo | `child`, `adult` |

### Modelos apresentados

| Modelo | Treinamento | Classes | Data informada |
|----|----|----|----|
| `yolo11_openvino_model` | YOLO11n (Ultralytics) | `adultface`, `child` | Junho de 2026 |
| `best_yolov8n_openvino_model` | YOLOv8n (Ultralytics) | `adult`, `child` | Junho de 2026 |

Ambos usam entrada de 320 × 320 pixels e, segundo a apresentação, foram treinados com conjuntos de dados específicos para detecção de rostos e corpos de crianças e adultos em ambientes veiculares. Os slides citam `convert_yolo11_openvino.py` como script de conversão para OpenVINO; esse arquivo não consta neste repositório.

## Lógica de observação e decisão

O servidor observa a cena por até **3 minutos (180 segundos)**, com amostras a cada **1 segundo**. A decisão considera a proporção temporal das detecções, em vez de uma única imagem.

| Métrica | Significado | Critério para alerta |
|----|----|----|
| `child_presence_ratio` | Proporção de amostras com criança detectada | ≥ 20% |
| `adult_presence_ratio` | Proporção de amostras com adulto detectado | ≤ 5% |
| `child_avg_conf` | Confiança média das detecções de criança | ≥ 0,60 |

Os três critérios precisam ser satisfeitos simultaneamente para produzir `ALERT_CHILD_ALONE`. Quando há detecção de criança sem confirmação pelos critérios, o resultado é `CRIANCA_DETECTADA_MAS_NAO_CONFIRMADA`, reduzindo falsos alarmes.

## Servidor Flask e API

O servidor Flask é executado na Raspberry Pi, na **porta 5000**, e centraliza sensores, câmera e notificações. A observação roda em uma thread em segundo plano para manter a API responsiva. Os estados `IDLE`, `RUNNING` e `FINISHED` impedem observações concorrentes.

| Endpoint | Método | Função |
|----|----|----|
| `/lora_event` | `POST` | Recebe dados dos sensores e inicia a observação. |
| `/check_car` | `GET` | Inicia uma observação manual. |
| `/status` | `GET` | Retorna o estado atual: `IDLE`, `RUNNING` ou `FINISHED`. |
| `/last_result` | `GET` | Retorna o resultado da última observação. |
| `/test_telegram` | `POST` | Testa o envio de uma notificação pelo Telegram. |
| `/health` | `GET` | Verifica a saúde do servidor. |

## Alerta pelo Telegram

Quando o resultado é `ALERT_CHILD_ALONE`, o sistema envia automaticamente uma mensagem ao bot do Telegram configurado. A notificação contém os dados dos sensores e o **melhor frame da observação**, com caixa delimitadora (*bounding box*) e pontuação de confiança da detecção.

A apresentação informa as variáveis de ambiente `TELEGRAM_BOT_TOKEN` e `TELEGRAM_CHAT_ID` para configurar o bot, com persistência local das credenciais. O local dessa persistência não é especificado nos slides.

A captura de exemplo mostra temperatura de **32,9 °C**, umidade de **89,9%** e CO de **1,4 ppm**, acompanhados de um pedido para verificar o veículo imediatamente.

 ![Exemplo de alerta crítico recebido pelo Telegram com imagem e leituras dos sensores](docs/images/alerta-telegram.png)

## Resultado de teste apresentado

Em um teste de observação, foram coletadas **6 amostras**: a criança apareceu em **3 (50%)** e nenhum adulto foi identificado. O sistema registrou a decisão `ALERT_CHILD_ALONE` e salvou o melhor frame com caixa delimitadora e confiança para envio como evidência fotográfica.

| Métrica | Valor registrado |
|----|----|
| Total de amostras | 6 |
| Amostras com criança | 3 (50%) |
| Amostras com adulto | 0 (0%) |
| Confiança média de `child` | 0,8733 (87,33%) |
| Melhor confiança de `child` | 0,8790 (87,90%) |
| Decisão final | `ALERT_CHILD_ALONE` |

 ![Melhor frame salvo com a detecção da criança e a decisão final](docs/images/resultado-observacao.png)

## Autores

Jhonatan Gonzaga · Oliviê Kalil · Sérgio Augusto
