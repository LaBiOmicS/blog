---
layout: post
title: "Recursos Genômicos Multi-Tecidual e Pipelines de RNA-Seq em Escala para Esclerose Lateral Amiotrófica"
date: 2026-12-31 08:00:00 -0300
categories: ["bioinformatica", "transcriptomica", "genomica"]
tags: ["rna-seq", "whole-genome-sequencing", "splicing-alternativo", "biomarcadores", "variant-calling"]
journal: "Cell"
doi: "10.1016/j.cell.2026.11.039"
original_url: "https://doi.org/10.1016/j.cell.2026.11.039"
original_title: "A multi-tissue genomic resource for amyotrophic lateral sclerosis"
authors: "Humphrey J, Oku A, Byrska-Bishop M, Basile AO, Evani US, et al."
year: 2026
---

A Esclerose Lateral Amiotrófica (ELA) é uma doença neurodegenerativa progressiva e fatal cuja expressiva heterogeneidade genética e clínica representa um obstáculo crítico para o desenvolvimento de terapias eficazes. Embora recursos genômicos multi-teciduais em larga escala tenham transformado o panorama de investigação em outras desordens neurológicas, a ELA carecia de um compêndio computacional integrado que unificasse dados de sequenciamento de genoma completo (WGS) e transcriptômica de alta densidade. Para suprir essa lacuna, o conjunto de dados do NYGC ALS Consortium consolida um marco na biologia computacional aplicada à neurodegeneração, integrando WGS de 4.746 doadores e RNA-Seq em massa de 2.574 amostras provenientes de oito regiões distintas do cérebro e da medula espinhal.

### O Pipeline, Algoritmo ou Abordagem Computacional
O estudo empregou um pipeline bioinformático robusto e integrado para o processamento de petabytes de dados brutos de sequenciamento em larga escala. O catálogo de variantes genéticas foi construído por meio de algoritmos avançados de *variant calling* para detecção acurada de pequenos variantes, variantes estruturais (SVs) e repetições em tandem curtas (STRs). Paralelamente, o fluxo de processamento de transcriptômica utilizou pipelines padronizados de alinhamento e quantificação para análise de expressão gênica e splicing alternativo. A integração estatística de dados multi-ômicos permitiu mapear a regulação genética da expressão e do splicing (*expression quantitative trait loci* - eQTLs e *splicing QTLs* - sQTLs) em múltiplos tecidos do sistema nervoso central, complementada por análises de variantes raras alelo-específicas para genes de alto impacto, como *C9orf72* e *OPTN*.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este trabalho dialoga diretamente com duas linhas de pesquisa fundamentais do LaBiOmicS. Primeiramente, conecta-se à **Linha 2: Transcriptômica e Expressão Gênica**, ao aplicar ferramentas de bioinformática para desvendar redes de regulação gênica, eventos de *splicing* aberrante e a desregulação microglial e de células T específica da medula espinhal. Em segundo lugar, alinha-se à **Linha 1: Genômica Estrutural e Funcional**, utilizando algoritmos de anotação e variação estrutural em larga escala para identificar mutações patogênicas e loci de risco em coortes complexas. A disponibilização pública de todo o recurso computacional reforça ainda os princípios de ciência aberta preconizados pelo laboratório.
