---
layout: post
title: "RPcontact: Previsão de Contatos RNA-Proteína Baseada em Modelos de Linguagem Sem Alinhamento de Sequências"
date: 2026-12-12 08:00:00 -0300
categories: ["bioinformatica", "ia-em-biologia"]
tags: ["protein-rna-interaction", "language-models", "deep-learning", "esm-2", "opensource"]
journal: "Bioinformatics (Oxford, England)"
doi: "10.1093/bioinformatics/btag935"
original_url: "https://doi.org/10.1093/bioinformatics/btag935"
original_title: "RPcontact: improving RNA-protein contact prediction using language models"
authors: "Jiang J, Zhang X, Zhan J, Miao Z, Zhou Y"
year: 2026
---

A escassez de estruturas complexas de RNA-proteína resolvidas experimentalmente representa um gargalo crítico para a interpretação em nível de contato do reconhecimento molecular. Embora modelos de linguagem biomoleculares tenham sido integrados à modelagem de complexos, a maioria depende fortemente de previsões prévias de estruturas monoméricas ou de complexos, herdando incertezas estruturais que degradam a acurácia final. A motivação central deste estudo reside na necessidade de superar a dependência de alinhamentos de sequências múltiplos (MSAs) e templates estruturais, desenvolvendo uma abordagem puramente baseada em sequências para prever contatos entre nucleotídeos e aminoácidos com alta fidelidade.

### O Pipeline, Algoritmo ou Abordagem Computacional
O framework computacional **RPcontact** foi desenvolvido para predizer contatos nucleotídeo-aminoácido combinando representações latentes dos modelos de linguagem **ERNIE-RNA** e **ESM-2**, integradas a um mecanismo de inferência de contatos baseado em atenção (*attention-based*). A principal inovação algorítmica do pipeline consiste em operar de forma totalmente independente de MSAs, templates estruturais ou predições complexas. Treinado inicialmente em complexos associados a ribossomos, o modelo demonstrou forte capacidade de generalização para complexos diméricos não ribossômicos e interfaces multiméricas. No benchmark rigoroso *TS_hard* — filtrado por similaridade de sequências e redundância estrutural via USalign —, o RPcontact alcançou uma auROC global de 0.78, superando abordagens assistidas por template e alinhamento como AlphaFold 3 e RoseTTAFoldNA no ranqueamento global de contatos. Além disso, testes de substituição com modelos de ponta (como RESM-650M e ESMC-6B) revelaram melhorias incrementais na representação vetorial, disponibilizadas de forma aberta em repositório GitHub sob a versão v1.1.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este trabalho dialoga diretamente com a Linha de Pesquisa 5 do LaBiOmicS (**Biologia Computacional e IA**), focada no desenvolvimento de algoritmos, modelos de aprendizado profundo e aplicação de modelos de linguagem de proteínas e ácidos nucleicos. A capacidade do RPcontact de extrair características biológicas complexas diretamente do espaço latente de transformers sem recorrer a custosos cálculos de alinhamento estrutural reflete a vanguarda do processamento em larga escala de dados ômicos e da modelagem molecular preditiva no contexto do laboratório.
