# BuscaBoi — Biometric Research

Academic research on lightweight neural networks for robust bovine muzzle biometric identification on mobile devices.

**Autor proponente / Research proposer:** Jacques Yves Silva Belmont  
**Status:** proposta de investigação experimental / research proposal (work in progress). No validated experimental results yet.

## Objetivo / Research objective

Investigar a adaptação da MobileNetV3 para produzir representações biométricas discriminativas de bovinos, avaliando robustez a variações de iluminação, pose e distância, generalização a animais não vistos no treinamento e eficiência computacional em dispositivos móveis.

Investigate adaptations of MobileNetV3 for discriminative bovine muzzle embeddings, evaluating robustness to capture conditions, generalization to unseen identities and on-device computational efficiency.

## Documentação científica

- [Proposta, resumo e introdução](paper/proposta.md)
- [Referências iniciais](literature/referencias.md)
- [Protocolo experimental](experiments/protocolo.md)
- [Dados e governança](datasets/README.md)
- [Plano de inferência móvel](mobile/ios/README.md)
- [Roadmap](ROADMAP.md)
- [Política de publicação e reprodução](RESEARCH_POLICY.md)

## Estrutura experimental

```
paper/                  Manuscrito e proposta
literature/             Literatura e fichamentos
datasets/               Protocolos e documentação de dados
src/preprocessing/      Processamento de imagens
src/models/             Arquiteturas de referência
src/metric_learning/    Aprendizagem de representações
src/training/           Treinamento
src/evaluation/         Métricas biométricas
experiments/            Protocolo e configurações
benchmarks/             Desempenho móvel
mobile/ios/             Inferência experimental
tests/                  Testes
results/                Resultados verificáveis
```

O BuscaBoi é o ambiente de aplicação experimental. O repositório acadêmico é independente do produto comercial e não contém código proprietário, dados privados ou pesos redistribuídos. A estrutura inicial documenta a proposta; não constitui um software biométrico validado, artigo publicado ou vínculo institucional.

## Citação

O arquivo [CITATION.cff](CITATION.cff) identifica o proponente e a proposta. Nenhum DOI foi atribuído a este projeto nesta etapa. A licença de futuros componentes será definida após revisão de titularidade e dependências.
