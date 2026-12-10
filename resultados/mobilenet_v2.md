# Resultados de Avaliação e Benchmark

## Comparação Float32 vs. INT8 (572 amostras de teste isolado)

Estimativas de recursos obtidas no Edge Impulse Studio para o perfil de referência *Espressif ESP-EYE (ESP32 240 MHz)*.

| Métrica | Float32 | INT8 (PTQ) | Variação |
| :--- | :---: | :---: | :---: |
| Acurácia no teste (572 peças) | 98,08% (561/572) | 94,58% (541/572) | -3,50 p.p. |
| AUC / Precisão / Recall / F1 ponderado | 0,98 | 0,97 | -0,01 |
| Falsos negativos (`com_defeitos` → `sem_defeitos`) | 0,7% | 1,7% | +1,0 p.p. |
| Latência de pré-processamento | 15 ms | 15 ms | 0% |
| Latência de inferência | 4.385 ms | 1.225 ms | -72,1% |
| Latência total estimada | 4.400 ms | 1.240 ms | -71,8% |
| Pico de RAM | 551,0 KB | 202,3 KB | -63,3% |
| Memória Flash | 1,6 MB | 531,7 KB | -67,5% |

![Comparação Float32 vs INT8](../docs/imagens/comparacao_int8_float32.png)