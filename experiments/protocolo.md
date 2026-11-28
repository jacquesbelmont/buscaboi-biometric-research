# Protocolo experimental preliminar

## Experimentos planejados

| ID | Variante | Finalidade |
|---|---|---|
| E01 | Extrator genérico MobileNetV3 | Referência |
| E02 | MobileNetV3 com fine-tuning convencional | Controle |
| E03 | MobileNetV3 com aprendizagem métrica | Especialização |
| E04 | E03 + processamento direcionado à ROI | Ablação |

Comparar usando a mesma resolução, partições, galeria e consultas, quando aplicável. Registrar configurações e versões; fixar sementes e registrar hashes dos pesos. E05 (modificação arquitetural) e E06 (quantização) só serão definidos após revisão e piloto. Nenhuma variante foi executada nesta fase.

## Dados e avaliação biométrica

- Separar identidades entre treino, validação e teste para generalização.
- Construir galeria e consultas com sessões separadas. Não confundir identidades ausentes do treino com identidades ausentes da galeria.
- Para conjunto aberto, incluir consultas de indivíduos ausentes da galeria; avaliar identificação e rejeição.
- Calibrar limiares somente na validação, congelando-os antes do teste.
- Medir Rank-1/Rank-5, FMR, FNMR, EER, ROC-AUC e DIR/FPIR conforme o protocolo.
- Registrar condições de iluminação, pose, distância e qualidade; distinguir variações naturais de perturbações sintéticas.
- Reportar incerteza, preferencialmente por reamostragem agrupada por animal, evitando tratar pares correlacionados como observações independentes.

## Eficiência móvel

Medir latência p50/p95 por etapa e ponta a ponta, pico de memória e tamanho do modelo em hardware físico. Registrar modelo de aparelho, sistema, runtime, delegate, threads, aquecimento, número de repetições e condições térmicas. Definir margem de não inferioridade após piloto e antes do teste confirmatório.

## Critérios de qualidade

Sem vazamento entre partições, resultados reproduzíveis, comparação pareada quando possível e relato de resultados negativos. Não declarar superioridade sem evidência experimental.
