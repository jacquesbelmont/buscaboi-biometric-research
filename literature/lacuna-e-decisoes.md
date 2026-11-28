# Delimitação da lacuna — decisão provisória

## Hipótese operacional
Em condições de aquisição controladas e documentadas, a especialização de um backbone MobileNetV3 mediante aprendizagem métrica e processamento da ROI pode reduzir erros em identidades novas frente ao extrator genérico e ao fine-tuning convencional, preservando custo de inferência compatível com execução móvel. A hipótese original permanece no manuscrito.

## Distinções
- Verificação 1:1: comparar duas amostras ou uma amostra e um template alegado.
- Identificação 1:N fechada: a identidade está na galeria.
- Identificação 1:N aberta: pode não estar na galeria.
- Identidade não vista no treinamento pode ser cadastrada na galeria. Não confundir com identidade desconhecida na galeria.

## Plano experimental mínimo
1. E01: extrator genérico, sem ajuste. Registrar pesos e pré-processamento exigido.
2. E02: mesmo backbone com treinamento classificatório, avaliar embeddings sem cabeça.
3. E03: mesmo backbone e dimensão de embedding, loss métrica (ArcFace ou Triplet como candidatos). Controlar orçamento de treino e augmentations.
4. E04: alterar uma estratégia de ROI/processamento por vez; comparar com recorte de referência. Não escolher a intervenção com base no teste.
5. Benchmark móvel com runtime e formato equivalentes. Quantização e mudanças de arquitetura ficam para etapas posteriores.

## Auditoria
Muzzle-268: conferir licença e lista de duplicidades reportada no arXiv:2608.28663; não usar partições aleatórias por imagem para medir generalização. Conferir identidade, sessões, origem e near-duplicates antes de congelar manifesto. Se dados não tiverem distância/pose/iluminação anotadas, usar perturbações sintéticas explicitamente rotuladas como tal e planejar coleta independente autorizada. Separar captura e detector do núcleo de reconhecimento, medir ambos e reportar falhas.

## Critérios
Primário candidato: FNMR a FMR fixada na validação para verificação; DIR/FPIR para identificação aberta, como tarefa distinta. Reportar erro realizado no teste e intervalos por animal. Rank-1 isolado não mede rejeição. Latência p95 ponta a ponta e por etapa no dispositivo real; margem de não inferioridade definida antes do teste confirmatório, após piloto independente. Registrar tamanho da galeria. Comparar por condição de aquisição e registrar taxa de recusa do controle de qualidade.

## Gate para fechar Fase 2
Revisão ampliada com critérios e registro de seleção; leitura integral dos trabalhos concorrentes acessíveis; conferir licenças, versões e código; delimitar a contribuição e aprovar protocolo com orientador quando disponível. Nenhuma alegação de originalidade ou resultado validado nesta fase.
