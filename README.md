# Projeto "Passa a Bola" (Sprint 3)

Este repositório contém o código-fonte desenvolvido para o projeto "Passa a Bola", parte do **Challenge 2K25 Sprint 3 da FIAP**. O projeto consiste em um dispositivo vestível capaz de monitorar métricas de saúde e desempenho físico em tempo real, como batimentos cardíacos (BPM), saturação de oxigênio (SpO2), contagem de passos e ritmo (pace).

## Contexto

O projeto foi criado para demonstrar a aplicação de sensores e conectividade para monitoramento de atividades físicas. Ele integra hardware e software para coletar dados, exibi-los em um display LCD e, mais importante, enviá-los para uma plataforma de análise de dados, o **ThingSpeak**, para processamento e visualização remota.

---

## Participantes

* Prof. Paulo Marcotti (PF2150)
* Arthur Berlofa Bosi (RM564438)
* Danilo Fernandes dos Santos (RM561657)
* Davi Melo Muniz Falcão (RM561818)
* Mateus Saavedra de Mendonça (RM563266)
* Ulisses Ribeiro Abreu (RM562230)

---

## Tecnologias e Componentes

O projeto utiliza os seguintes componentes principais:

* **ESP32:** Microcontrolador principal, responsável por processar os dados dos sensores e gerenciar a conexão Wi-Fi.
* **MPU6050:** Sensor de acelerômetro e giroscópio para a detecção de passos. O código utiliza o acelerômetro para identificar os movimentos que correspondem a um passo.
* **Sensor de BPM/SpO2 (Pulse Oximeter):** Mede a frequência cardíaca e a saturação de oxigênio no sangue.
* **Display LCD I2C:** Exibe as métricas de BPM, SpO2, passos e pace em tempo real.
* **Wi-Fi e HTTP:** Para a comunicação com a plataforma ThingSpeak.

<img width="1433" height="679" alt="diagram" src="https://github.com/user-attachments/assets/6f322ab7-d377-4cc4-a812-e4a25b4e5b1f" />

---

## Funcionalidades do Código

O código implementado realiza as seguintes tarefas:

1.  **Inicialização:**
    * Configura a comunicação serial, o display LCD, o sensor MPU6050 e a conexão Wi-Fi.
    * Exibe uma mensagem de inicialização no display e no monitor serial.

2.  **Coleta de Dados:**
    * Lê dados do acelerômetro (`MPU6050`) para a **contagem de passos**. A detecção é feita monitorando picos de aceleração nos eixos X, Y e Z.
    * Lê dados dos pinos analógicos para obter os valores de **BPM e SpO2**.

3.  **Cálculo e Exibição:**
    * Calcula o **pace médio** (ritmo) em minutos por quilômetro com base no número de passos e no tempo decorrido. A estimativa considera 1.000 passos por quilômetro.
    * Atualiza o display LCD com os valores em tempo real de BPM, SpO2, passos e pace.

4.  **Envio de Dados para a Nuvem:**
    * Utiliza a conectividade **Wi-Fi** do ESP32 para se conectar à internet.
    * A cada **30 segundos**, envia os dados coletados (BPM, SpO2, passos e pace) para um canal privado no **ThingSpeak**.
    * O canal do ThingSpeak é configurado com quatro campos para receber as métricas, permitindo a visualização de gráficos e análises.

---

## Configuração e Uso

Para executar o projeto, siga os passos abaixo:

1.  **Instale as Bibliotecas:** Certifique-se de que as seguintes bibliotecas estejam instaladas na sua IDE do Arduino:
    * `Wire.h`
    * `Adafruit_MPU6050.h`
    * `Adafruit_Sensor.h`
    * `LiquidCrystal_I2C.h`
    * `WiFi.h`
    * `HTTPClient.h`

2.  **Hardware:** Monte o circuito conforme o esquema do projeto, conectando o ESP32 ao MPU6050, ao display LCD e ao sensor de BPM/SpO2.

3.  **Credenciais:**
    * Altere as variáveis `ssid` e `password` no código para as credenciais da sua rede Wi-Fi.
    * Insira a sua **Write API Key** do ThingSpeak na variável `apiKey`.

4.  **ThingSpeak:**
    * Crie um canal no [ThingSpeak](https://thingspeak.com). O canal usado neste projeto é o `3077785`.
    * Configure quatro campos no canal para receber os dados de BPM, SpO2, passos e pace.

5.  **Upload:** Faça o upload do código para o seu ESP32.

---

## O que pode ser melhorado?

* **Algoritmo de Detecção de Passo:** O algoritmo atual é bastante simplista e pode ser aprimorado para reduzir a contagem de passos falsa, usando filtragem ou métodos mais avançados de processamento de sinal.
* **Sensor de BPM/SpO2:** O código usa uma leitura analógica direta que pode não ser precisa. A integração com um sensor digital específico (como o MAX30100) melhoraria a precisão.
* **Eficiência Energética:** O código pode ser otimizado para consumir menos energia, ideal para um dispositivo vestível.
* **Interface do Usuário:** Adicionar botões para iniciar/parar o monitoramento, resetar a contagem ou alternar entre modos de exibição.

---

## Links Úteis

* **Canal ThingSpeak:** Visualize os dados coletados em tempo real no [ThingSpeak](https://thingspeak.mathworks.com/channels/3077785).
* **Simulador Wokwi:** Acesse a simulação on-line do [projeto](https://wokwi.com/projects/442132410414247937).
* **Acesso ao Código:** Acesse o arquivo do [código principal](./src/main.ino).
* **Vídeo Explicativo:** Assista ao [vídeo explicativo](https://youtu.be/JWS75vnbh7M) sobre a solução.
* **Biblioteca MPU6050 (Adafruit):** Acesse a documentação e exemplos da biblioteca para o sensor [Adafruit MPU6050](https://github.com/adafruit/Adafruit_MPU6050).
* **Biblioteca LCD I2C:** Encontre mais informações sobre a biblioteca para o display [LiquidCrystal I2C](https://github.com/johnrickman/LiquidCrystal_I2C).
* **Documentação ESP32:** Consulte a documentação oficial do [ESP32](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/index.html) para aprender mais sobre suas funcionalidades.
