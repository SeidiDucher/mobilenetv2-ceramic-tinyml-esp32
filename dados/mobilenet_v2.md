# Conjunto de Dados

O dataset reúne **4.572 imagens** de placas cerâmicas divididas em duas classes:
- `com_defeitos`: trincas, arranhões e manchas.
- `sem_defeitos`: superfícies íntegras.

| Partição | `com_defeitos` | `sem_defeitos` | Total | Proporção |
| :--- | :---: | :---: | :---: | :---: |
| Treinamento (`Training`) | 2.000 | 2.000 | 4.000 | 87,5% |
| Teste isolado (`Test`) | 286 | 286 | 572 | 12,5% |
| **Total** | **2.286** | **2.286** | **4.572** | **100,0%** |

As imagens não são versionadas diretamente neste repositório devido ao tamanho total dos arquivos. As transformações de *data augmentation* foram aplicadas exclusivamente na partição de treinamento.