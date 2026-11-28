# Adaptação de Redes Neurais Leves para Identificação Biométrica de Bovinos por Imagens do Focinho em Dispositivos Móveis

*Adaptation of Lightweight Neural Networks for Bovine Biometric Identification Using Muzzle Images on Mobile Devices*

**Área:** Ciência da Computação  
**Subáreas:** Visão Computacional, Processamento Digital de Imagens, Aprendizado Profundo e Biometria Animal.  
**Aplicação experimental:** BuscaBoi.  
**Autor proponente:** Jacques Yves Silva Belmont.

## Pergunta original

Como adaptar arquiteturas neurais leves, especialmente a MobileNetV3, para melhorar a identificação biométrica individual de bovinos sob variações de iluminação, pose e distância, preservando a eficiência computacional necessária à execução em dispositivos móveis?

## Hipótese original

Uma adaptação direcionada ao processamento da região do focinho e à aprendizagem de representações biométricas poderá aumentar a robustez da identificação, sem comprometer significativamente a latência e os recursos exigidos no celular.

## Resumo preliminar

A identificação biométrica de bovinos por imagens do focinho apresenta potencial como abordagem complementar à rastreabilidade animal. Sua aplicação em ambientes rurais exige robustez às condições de captura e eficiência em dispositivos móveis. Esta pesquisa propõe avaliar adaptações da MobileNetV3 por meio de processamento direcionado da região de interesse e aprendizagem de representações discriminativas. Serão comparados modelos de referência e especializados em protocolos que considerem indivíduos não vistos durante o treinamento. A avaliação incluirá métricas de identificação, verificação biométrica, latência e recursos computacionais. O BuscaBoi será utilizado como ambiente experimental. A contribuição e a hipótese serão avaliadas mediante experimentos; não há resultados validados nesta etapa.

**Palavras-chave:** biometria bovina; MobileNetV3; visão computacional; aprendizagem métrica; inferência móvel.

## Introdução preliminar

A identificação individual de bovinos é relevante para a gestão de rebanhos e rastreabilidade. A biometria pelo focinho oferece uma abordagem complementar aos identificadores físicos. Shojaeipour et al. (2021) investigaram o reconhecimento bovino com detecção automática do focinho e aprendizagem por transferência. Li et al. (2022) avaliaram arquiteturas de aprendizado profundo para reconhecimento individual por imagens do focinho, incluindo redes leves. A MobileNetV3 (Howard et al., 2019) oferece uma base para a investigação de modelos destinados à execução móvel.

A aplicação em campo impõe condições de aquisição heterogêneas, como iluminação variável, pose e distância. É necessário testar se representações aprendidas sob condições controladas preservam sua capacidade discriminativa quando as condições mudam. Em sistemas que admitem o cadastramento contínuo de novos indivíduos, importa ainda avaliar identidades não vistas durante o treinamento. Técnicas de aprendizagem métrica, como as exploradas em FaceNet (Schroff et al., 2015) e ArcFace (Deng et al., 2019), motivam a investigação de embeddings discriminativos.

O problema de pesquisa consiste em investigar conjuntamente robustez biométrica, generalização e eficiência computacional, sem pressupor que a combinação seja inédita. A avaliação deverá comparar abordagens com partições e condições equivalentes, medir erros biométricos e instrumentar o desempenho em dispositivos físicos. O BuscaBoi constitui o contexto de aplicação experimental, não evidência de eficácia. A revisão ampliada delimitará a contribuição antes dos experimentos.

## Objetivo geral

Investigar e avaliar adaptações de redes neurais leves, especialmente a MobileNetV3, para aprimorar a robustez e a generalização da identificação biométrica individual de bovinos, considerando as restrições computacionais da inferência móvel.

## Objetivos específicos

1. Revisar a literatura sobre biometria bovina, redes leves e aprendizagem métrica.
2. Definir um protocolo de dados com identidades e sessões de aquisição separadas.
3. Implementar baselines reproduzíveis e avaliar estratégias de processamento da região de interesse e aprendizagem métrica.
4. Medir o desempenho biométrico por condição de captura e em animais não vistos no treinamento.
5. Avaliar latência, memória e tamanho do modelo em dispositivos móveis.
6. Investigar o compromisso entre robustez e eficiência mediante comparação e ablação.

## Referências

Consulte [literature/referencias.md](../literature/referencias.md). Texto preliminar, não submetido nem revisado por pares.
