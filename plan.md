# Plano de Desenvolvimento

## Etapa 1 — Modelagem e avaliação inicial (Concluída)
- [x] Organização e balanceamento do dataset (4.000 treino / 572 teste isolado) sem *data leakage*
- [x] Configuração do Impulse ($96\times96$, escala de cinza) no Edge Impulse Studio
- [x] Treinamento da `MobileNetV2 96x96 0.35` e quantização pós-treinamento (Float32 → INT8)
- [x] Avaliação quantitativa no conjunto de teste isolado e estimativa de RAM, Flash e latência
- [x] Redação do artigo técnico no formato SBC

## Etapa 2 — Embarque, comparação e validação física (Próximos passos)
- [ ] Exportação da biblioteca C/C++ (Float32 e INT8) e medição real em bancada no ESP32-S3 (com ESP-NN)
- [ ] Treinamento e comparação experimental com a arquitetura FOMO
- [ ] Implementação do firmware com ISR do sensor IR e regra de descarte ($c_{\text{defeito}} \ge 0{,}80$)
- [ ] Esquemático elétrico completo (ESP32-S3, câmera, sensor IR reflexivo e relé com proteção)
- [ ] Validação em malha fechada na esteira ($T_{\text{processamento}} + T_{\text{inferência}} + T_{\text{mecânico}} < T_{\text{translação}}$)