---
title: SoccerNet dense video captioning
order: 30
image: projects/soccernet-captioning.svg
---
Dense video captioning asks a model to find the important moments in a long video and describe each of them in natural language. In this project, I improved the SoccerNet-Caption baseline for soccer broadcasts by replacing its NetVLAD-based temporal aggregation with transformer-based video representations and multimodal audio-visual modelling. The result improves CIDEr over the original SoccerNet baseline while reducing model size.

To get there, I investigated contrastive pretraining between soccer video features and frozen language embeddings, as well as modality-specific cross-attention to integrate visual and crowd-audio information.

I then designed and evaluated transformer and dual-LSTM decoder variants through controlled ablation studies, analyzing the contribution of audio, contrastive learning and multimodal fusion to captioning performance. Together, these changes give more effective representations for temporally grounded soccer caption generation.

_Tools:_ PyTorch, Transformers, multimodal learning, contrastive learning. _Year:_ 2026.

_Links:_ [code](https://github.com/SaleemIbrahim1212/sn-caption), [report](https://www.overleaf.com/read/fbdjgmydksgp#9b4ddd).
