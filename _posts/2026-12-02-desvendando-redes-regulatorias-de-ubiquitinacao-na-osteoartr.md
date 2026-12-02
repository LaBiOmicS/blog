---
layout: post
title: "Desvendando Redes Regulatórias de Ubiquitinação na Osteoartrite por meio de Modelos de Inteligência Artificial e Integração Transcriptômica"
date: 2026-12-02 08:00:00 -0300
categories: ["bioinformatica", "transcriptomica", "ia-em-biologia"]
tags: ["scrna-seq", "machine-learning", "wgcna", "biomarcadores", "redes-de-co-expressao"]
journal: "PLoS computational biology"
doi: "10.1371/journal.pcbi.1014967"
original_url: "https://doi.org/10.1371/journal.pcbi.1014967"
original_title: "Exploring the ubiquitination modification regulatory network in osteoarthritis using AI models"
authors: "Tian A, Zhang B, Pei Z, Wang L, Ma X"
year: 2026
---

A osteoartrite (OA) é uma doença articular degenerativa complexa cujos mecanismos moleculares subjacentes, especialmente no que tange às modificações pós-tradução como a ubiquitinação, ainda carecem de elucidação sistêmica. A lacuna central reside na dificuldade de integrar dados transcriptômicos em massa (microarray) e de célula única (scRNA-seq) para priorizar genes diagnósticos robustos e candidatos terapêuticos. Para mitigar esse gargalo computacional, abordagens baseadas em inteligência artificial e aprendizado de máquina tornam-se essenciais para decifrar a alta dimensionalidade e a heterogeneidade celular do tecido sinovial afetado.

### O Pipeline, Algoritmo ou Abordagem Computacional
O estudo integrou três conjuntos de dados de microarray de sinovial de OA e um dataset de scRNA-seq (GSE216651) obtidos do repositório GEO. O fluxo analítico iniciou-se com a análise de expressão diferencial, mapeando 2.241 genes diferencialmente expressos, combinada com a Análise de Redes de Co-expressão Gênica Ponderada (WGCNA) para isolar um módulo associado à ubiquitinação contendo 228 genes. Para a seleção de características e construção de um modelo preditivo de alta acurácia, foram aplicados algoritmos de aprendizado de máquina supervisionado: LASSO (Least Absolute Shrinkage and Selection Operator) e SVM (Support Vector Machine), resultando na identificação de 19 genes candidatos. Destes, um modelo diagnóstico de três genes (*ZNF423*, *ARHGEF9* e *NDC80*) foi estabelecido, alcançando uma impressionante Área Sob a Curva (AUC) de 0,938 na coorte de desenvolvimento. Adicionalmente, a modelagem baseada em redes neurais informadas por biologia (BINN) orientou a priorização de compostos medicamentosos, complementada por docking molecular para avaliação estrutural. Ferramentas computacionais avançadas como ssGSEA, CellChat e pySCENIC foram empregadas para dissecar o enriquecimento imunológico, prever a comunicação célula-célula (destacando vias mediadas por MIF) e inferir programas regulatórios em células progenitoras mesenquimais.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este trabalho dialoga diretamente com a Linha de Pesquisa **Transcriptômica e Expressão Gênica** e com a Linha **Biologia Computacional e IA** do LaBiOmicS. Ao empregar integração de dados multi-ômicos (bulk e single-cell RNA-Seq), redes de co-expressão (WGCNA) e algoritmos de machine learning (LASSO/SVM) para a descoberta de biomarcadores e modelagem preditiva, o estudo exemplifica perfeitamente o uso da bioinformática como pilar fundamental para desvendar a arquitetura regulatória de doenças complexas. A aplicação de pipelines computacionais robustos para a triagem de alvos terapêuticos reforça o compromisso da biologia computacional com o avanço translacional das ciências ômicas.
