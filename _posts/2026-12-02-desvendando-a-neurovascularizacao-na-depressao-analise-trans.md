---
layout: post
title: "Desvendando a Neurovascularização na Depressão: Análise Transcriptômica de Pericitos e Modelagem de Comunicação Celular em Modelos Murinos e Humanos"
date: 2026-12-02 08:00:00 -0300
categories: ["bioinformatica", "transcriptomica"]
tags: ["rna-seq", "biomarcadores", "redes-de-co-expressao", "transcriptomica-de-celula-unica", "neuroinformatica"]
journal: "Nature communications"
doi: "10.1038/s41467-026-79439-z"
original_url: "https://doi.org/10.1038/s41467-026-79439-z"
original_title: "Pericytes modulate brain vascular integrity in social stress in mice and human depression"
authors: "Dion-Albert L, Cadoret A, Solano JL, Daigle B, Bevilacqua LM, et al."
year: 2026
---

A depressão maior (Transtorno Depressivo Maior - TDM) e os efeitos do estresse social crônico apresentam profundas raízes na patologia neurovascular, embora os mecanismos moleculares exatos que comprometem a integridade da barreira hematoencefálica (BHE) permaneçam parcialmente elucidados. O principal gargalo na compreensão dessas disfunções reside na complexidade do microambiente vascular cerebral, especificamente na interação entre células endoteliais e pericitos. Dada a baixa eficácia terapêutica dos tratamentos atuais e a urgência na identificação de novos biomarcadores periféricos e alvos moleculares, o avanço na resolução espacial e transcricional desses tecidos torna-se imperativo para a neurobiologia computacional.

### O Pipeline, Algoritmo ou Abordagem Computacional
Para mapear as alterações transcricionais associadas ao estresse e à patologia depressiva, o estudo empregou sequenciamento de RNA em larga escala (RNA-Seq) aplicado a células endoteliais e pericitos isolados de cérebros de camundongos e de amostras séricas humanas. O pipeline bioinformático incluiu o controle de qualidade de leituras brutas utilizando ferramentas como FastQC e a quantificação de expressão gênica diferencial com pacotes estatísticos avançados em R (como DESeq2). Modelos estatísticos lineares generalizados foram aplicados para ajustar covariáveis biológicas e técnicas. Além disso, análises de enriquecimento funcional e de ontologia gênica (GO) foram integradas para decodificar vias metabólicas e de matriz extracelular. A inferência de redes de comunicação celular e sinalização parácrina (com foco na via PDGFB:PDGFRB) foi modelada computacionalmente para correlacionar os níveis séricos de proteínas específicas com escores clínicos de gravidade sintomatológica.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este trabalho dialoga diretamente com a Linha de Pesquisa 2 do LaBiOmicS: Transcriptômica e Expressão Gênica. A utilização de abordagens de RNA-Seq de alta resolução e a modelagem matemática de redes de sinalização célula-célula exemplificam perfeitamente como o processamento avançado de dados ômicos permite a identificação de novos biomarcadores moleculares e alvos terapêuticos em cenários complexos. A capacidade de minerar dados transcricionais e traduzi-los em assinaturas de expressão gênica associadas a fenótipos comportamentais reforça o papel essencial da bioinformática na descoberta de mecanismos subjacentes a desordens sistêmicas e neuropsiquiátricas.
