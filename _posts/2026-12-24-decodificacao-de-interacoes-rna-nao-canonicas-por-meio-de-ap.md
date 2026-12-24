---
layout: post
title: "Decodificação de interações RNA não canônicas por meio de aprendizado profundo e modelagem baseada em sequências"
date: 2026-12-24 08:00:00 -0300
categories: ["bioinformatica", "ia-em-biologia"]
tags: ["deep-learning", "rna-structure", "transformers", "bioinformatica", "modelagem-estrutural"]
journal: "PLoS computational biology"
doi: "10.1371/journal.pcbi.1015033"
original_url: "https://doi.org/10.1371/journal.pcbi.1015033"
original_title: "Sequence-based predictability of non-canonical RNA interactions is highly motif-specific"
authors: "Hladki P, Szachniuk M"
year: 2026
---

A arquitetura terciária do RNA é amplamente estabilizada por pares de bases canônicos e não canônicos, mas a extensão em que os padrões de interação não canônica estão diretamente codificados nas sequências primárias ainda permanece um dos grandes gargalos na biologia computacional estrutural. Compreender como a informação sequencial dita o dobramento espacial e as interações terciárias é essencial para prever a função de RNAs não codificantes e desenhar novas moléculas com propriedades terapêuticas. No entanto, os preditores tradicionais de estrutura secundária frequentemente falham em capturar a complexidade geométrica dessas interações de longo alcance, motivando o desenvolvimento de novos algoritmos baseados em aprendizado profundo capazes de esquadrinhar o espaço de sequências em busca de assinaturas estruturais ocultas.

### O Pipeline, Algoritmo ou Abordagem Computacional
Para superar essa lacuna metodológica, os autores desenvolveram um arcabouço de aprendizado profundo pareado denominado Signal Decoding Transformer (SDT). Este modelo foi desenhado especificamente para investigar a previsibilidade baseada em sequência de motifs de RNA não canônicos, utilizando preditores clássicos de estrutura 2D de RNA como linhas de base metodológicas para benchmarking. O pipeline computacional processa dados de sequenciamento e estruturas tridimensionais conhecidas para treinar redes neurais baseadas na arquitetura de atenção (Transformers). O SDT demonstrou alta eficácia ao resolver pares de bases não canônicos e suas geometrias exatas de Leontis-Westhof diretamente a partir da sequência primária para motifs específicos — como o motivo sarcin-ricin, que alcançou um escore F1 impressionante de 0,80. A abordagem computacional comprova que a previsibilidade estrutural codificada em sequências é altamente localizada e dependente do motivo, ressaltando a necessidade de algoritmos conscientes de motifs estruturais em larga escala.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este estudo dialoga diretamente com a Linha de Pesquisa 5 (Biologia Computacional e IA) e a Linha de Pesquisa 2 (Transcriptômica e Expressão Gênica) do LaBiOmicS. O desenvolvimento de arcabouços de deep learning, como o Signal Decoding Transformer, exemplifica o uso avançado de modelos de inteligência artificial aplicados à previsão de estruturas biológicas complexas. No contexto do laboratório, a capacidade de decodificar assinaturas estruturais e interações não canônicas diretamente de dados de sequenciamento massivo potencializa a identificação de novos RNAs não codificantes (lncRNAs) funcionais e a modelagem de interações moleculares, reforçando o compromisso do LaBiOmicS com a vanguarda do desenvolvimento de algoritmos e ferramentas computacionais para as ciências ômicas.
