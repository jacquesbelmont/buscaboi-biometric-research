# Fase 2 — Revisão exploratória aprofundada (28/11/2026)

Status: revisão direcionada inicial, não sistemática nem exaustiva. Sem experimentos próprios. Fontes consultadas por HTML, resumos indexados e páginas de repositório. Acesso integral limitado em alguns casos.

## Perguntas da revisão
1. Quais métodos de identificação e verificação por focinho já existem?
2. Como controlam identidades, sessões, domínio e calibração?
3. Como medem robustez e custo no dispositivo físico?
4. Que hipótese específica pode ser testada com MobileNetV3?

## Busca e elegibilidade
Buscas exploratórias na web em 28/11/2026: cattle muzzle biometric identification open set MobileNetV3; cattle muzzle recognition lightweight mobile metric learning cross farm robustness; bovine muzzle offline YOLOv8 ArcFace; cattle muzzle biometric identification few-shot; mobile deep learning benchmark. Inclusão: estudos primários diretamente relacionados, protocolos e referências metodológicas. Não foi realizada busca exaustiva em bases bibliográficas, contagem PRISMA ou triagem independente. Datas de publicação online e edição devem ser distinguidas.

## Fichamentos

### B01 — Shojaeipour et al. (2021)
[Agronomy 11, 2365](https://doi.org/10.3390/agronomy11112365). HTML: seções de métodos e resultados consultadas. YOLOv3 para localizar focinho; ResNet50 para classificar 300 animais. Cinco imagens por indivíduo para treinamento; outras imagens dos mesmos animais para validação e teste. Acurácia de identificação 99,11%. Não demonstra generalização para identidades novas. Implicação: separar localização e reconhecimento; incluir controle de classificação fechada sem confundi-lo com conjunto aberto.

### B02 — Li, Erickson e Xiong (2022)
[Animals 12, 1453](https://doi.org/10.3390/ani12111453). HTML: resumo, métodos e tabela de arquiteturas consultados. 268 animais, 4923 imagens, 59 modelos, incluindo MobileNetV3-Large e Small. Divisão aleatória 65/15/20 por imagens, cabeça classificadora ajustada; cinco repetições. Melhor acurácia global 98,7%; menor tempo 28,3 ms/imagem entre modelos (não necessariamente o mesmo). Testes em computador local e treinamento em GPU na nuvem; não interpretar como latência em telefone. Implicação: baseline fechado e auditoria de duplicidade antes de uso.

### B03 — CattleMuzzleNet (2025/2026)
[Frontiers in Veterinary Science](https://doi.org/10.3389/fvets.2025.1660163), [HTML PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12867858/). Rede siamesa com MobileViT e EMA, 31.312 imagens de 658 animais; acurácia 97,87%, F1 98,89%, modelo reportado de 6,9 MB. Estratificação e pares de teste; separação por identidade ainda deve ser conferida. Os autores indicam dificuldades em ângulos extremos e oclusão. Implicação: atenção e aprendizagem de similaridade não são inéditas; comparar sem pressupor superioridade.

### B04 — Goldmann, Šimún e Orság (2026)
[Pattern Recognition](https://doi.org/10.1016/j.patcog.2026.114417). Edição indicada para dezembro de 2026; texto completo bloqueado nesta consulta, resumo indexado disponível. Protocolo de verificação aberta com impostores no mesmo domínio, detecção, alinhamento e comparação de resoluções. MobileNetV3-L em recortes não alinhados de 384 × 384: 96,14% na configuração reportada. [Repositório](https://github.com/tgoldmann/muzzle_recognition): README acessível; declara código completo privado até publicação. Implicação: não reivindicar novidade por MobileNetV3, alinhamento, resolução ou verificação aberta; reproduzir se artefatos se tornarem acessíveis.

### B05 — BC, Chaudhary e Nepal (2026)
[Preprint arXiv:2608.28663](https://arxiv.org/html/2608.28663v1), submetido em 22/08/2026. Métodos, resultados e discussão consultados em HTML. Auditoria Muzzle-268 reporta 19 identidades duplicadas e 280 imagens removidas: 249 identidades, 4643 imagens restantes. Avalia CNN–ViT e MegaDescriptor-L, calibração em validação e transferência de limiar, inclusão incremental de animais. Na meta FAR de 1%, FAR realizada de 1,03% e 2,44% respectivamente (limiares de validação). Limitações: um rebanho, uma câmera, uma época, sem ablação isolada ou validação prospectiva. [Código declarado](https://github.com/Dharmendra016/Muzzlenet) retornou 404 pela integração nesta consulta; não verificado. Implicação: duplicidades, limiar, tamanho da galeria e incerteza por identidade são requisitos. Preprint não equivale a artigo revisado por pares.

### B06 — Short-Term Longitudinal Biometric Identification of Cattle Using Planum Nasolabiale Images (2026)
[Veterinary Sciences 13, 924](https://doi.org/10.3390/vetsci13090924). HTML consultado. YOLOv12n + EfficientNetB0, 48 bovinos, 384 imagens em duas sessões separadas por 131 dias. Teste temporal fechado: 185/192 imagens corretas (96,35%). Latência 8,3 ms/imagem em NVIDIA L4, não smartphone. Limitações reconhecidas: seguimento curto, necessidade de múltiplas fazendas e teste aberto. Implicação: planejar sessão independente e não extrapolar estabilidade vitalícia.

### B07 — Khalifa e Abdultawab (2026)
[BMC Veterinary Research](https://doi.org/10.1186/s12917-026-05948-0), publicado online em 19/10/2026. Registro do editor e resumo acessíveis; acesso ao texto integral via PMC bloqueado nesta tentativa. Variância do Laplaciano, YOLOv8, EfficientNetV2-S e ArcFace em protótipo Python offline; testes preliminares de campo aquém dos critérios de prontidão definidos pelos autores. Implicação: qualidade de captura, avaliação externa e latência ponta a ponta; não confundir offline com inferência em smartphone.

### B08 — TBPN-ACEM (2025/2026)
[Few-shot cattle muzzle biometric identification using a two-branch prototype network with adaptive-color local binary pattern and enhanced margin prototype loss](https://www.sciencedirect.com/science/article/pii/S2772375525004307). Resumo indexado; editor bloqueou texto integral. Rede de protótipos com descrição local de textura e margem. Implicação: textura e few-shot já explorados; verificar protocolo e metadados antes de citar resultados no manuscrito.

### B09 — Bara et al.
[Deep learning assisted muzzle-based identification of Vrindavani cattle](https://pubmed.ncbi.nlm.nih.gov/41088955/). Resumo indexado: SqueezeNet em 2640 imagens. Implicação: redes compactas já empregadas em biometria bovina; conferir data bibliográfica e protocolo.

### M01 — Howard et al. (2019)
[Searching for MobileNetV3](https://arxiv.org/html/1905.02244). Resumo e estrutura do texto HTML consultados; NAS sensível ao hardware, NetAdapt, variantes Large/Small, blocos eficientes. Resultados em ImageNet não transferíveis diretamente à biometria bovina. Implicação: medir latência e comparar variantes, não apenas parâmetros.

### M02 — Schroff et al. (2015)
[FaceNet](https://arxiv.org/abs/1503.03832). Resumo consultado: aprendizagem direta de espaço euclidiano de embeddings por triplas. Implicação: controle Triplet Loss; não transportar métricas humanas para bovinos.

### M03 — Deng et al. (2019; versão ampliada 2022)
[ArcFace](https://arxiv.org/abs/1801.07698). Resumo consultado: margem angular e separação discriminativa. Implicação: comparar margem angular e treinamento convencional sob mesmo backbone; conferir versão citada (CVPR ou TPAMI).

### M04 — Zhang et al. (2022)
[Benchmarking of DL Libraries and Models on Mobile Devices](https://arxiv.org/abs/2202.06512); [ACM WWW](https://doi.org/10.1145/3485447.3512148). Resumo consultado: seis bibliotecas, 15 modelos e dez dispositivos; desempenho depende fortemente do runtime e hardware. Implicação: controlar runtime, delegate, threads, versões e medir em telefone físico.

## Síntese
O uso de MobileNetV3, YOLO, aprendizagem métrica, verificação aberta ou execução offline isoladamente não constitui novidade demonstrada. A lacuna candidata é avaliar sistematicamente robustez condicionada à aquisição, generalização a identidades novas e custo móvel real, sob protocolo de comparação controlado. Uma contribuição algorítmica específica ainda depende de revisão ampliada e piloto. Não apresentar ausência de estudos nesta amostra como prova de inexistência.

## Pendências
Fichamento integral e extração de tabelas; busca estruturada em IEEE Xplore, ACM DL, Scopus/Web of Science se disponíveis, Google Scholar e arXiv; rastreamento de citações; conferência de metadados, licenças e acesso aos artefatos. Revisar também o material didático do curso, distinguindo artigos de documentação e vídeos. Não publicar links de material privado.
