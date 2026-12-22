---
layout: post
title: "Comp2GPR: Um framework baseado em sequências para reconstrução automatizada de regras gene-proteína-reação em modelos metabólicos em escala genômica"
date: 2026-12-22 08:00:00 -0300
categories: ["bioinformatica", "genomica", "ia-em-biologia"]
tags: ["gpr-rules", "metabolic-modeling", "protein-complexes", "sequence-similarity", "algorithm"]
journal: "PLoS computational biology"
doi: "10.1371/journal.pcbi.1015020"
original_url: "https://doi.org/10.1371/journal.pcbi.1015020"
original_title: "Comp2GPR: A sequence-driven framework for gene-protein-reaction rule reconstruction"
authors: "Castillo S"
year: 2026
---

A reconstrução precisa de modelos metabólicos em escala genômica (GEMs) é frequentemente limitada pela incompletude e inconsistência das associações entre genes, proteínas e reações (regras GPR). Tais lacunas decorrem de limitações na transferência de anotações funcionais e da representação ambígua de complexos proteicos multissubunitários, o que compromete drasticamente simulações a jusante, como a predição de essencialidade gênica. Para superar este gargalo computacional, foi desenvolvido o **Comp2GPR**, um pipeline automatizado que integra dados de complexos proteicos curados com evidências em nível de sequência para gerar expressões booleanas GPR robustas e biologicamente acuradas.

### O Pipeline, Algoritmo ou Abordagem Computacional
O Comp2GPR opera através de um fluxo de trabalho híbrido que combina curadoria assistida por inteligência artificial e mapeamento determinístico. Inicialmente, dados de complexos proteicos são extraídos do Complex Portal e submetidos a um filtro automatizado para reter estritamente assembleias com relevância metabólica. O algoritmo principal integra o mapeamento de similaridade de sequências em larga escala com a construção explícita de regras lógicas. Essa abordagem modela com precisão matemática as relações de subunitariedade obrigatória (operadores lógicos E) e a redundância de isoenzimas (operadores lógicos OU). A validação computacional do framework foi conduzida mediante a integração das novas regras GPR ao GEM *Yeast9*, seguida de benchmarks rigorosos de predição de essencialidade gênica em comparação com o modelo de referência original, demonstrando alta concordância e interpretabilidade estrutural.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este estudo alinha-se diretamente com a linha de **Genômica Estrutural e Funcional & Mitogenômica** e com a **Biologia Computacional e IA**, na medida em que aborda a anotação funcional avançada e a modelagem matemática de sistemas biológicos. O desenvolvimento de algoritmos determinísticos e baseados em aprendizado para resolver gargalos em anotações genômicas reforça o papel essencial da biocomputação na tradução de dados genômicos brutos em modelos preditivos de alta fidelidade para a biologia de sistemas.
