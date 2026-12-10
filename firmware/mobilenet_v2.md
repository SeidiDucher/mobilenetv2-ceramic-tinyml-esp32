# Firmware ESP32-S3 (Em desenvolvimento)

Esta pasta receberá a biblioteca C/C++ exportada do Edge Impulse Studio e o firmware de controle do sistema ciberfísico:
- Leitura do sensor infravermelho reflexivo via interrupção de hardware (ISR).
- Captura de imagem e pré-processamento ($96 \times 96$, escala de cinza) fora da ISR.
- Execução da inferência local em INT8 com aceleração vetorial ESP-NN.
- Acionamento do atuador via relé quando $c_{\text{defeito}} \ge 0{,}80$.