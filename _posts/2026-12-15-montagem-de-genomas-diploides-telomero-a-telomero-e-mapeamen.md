---
layout: post
title: "Montagem de Genomas Diploides Telômero a Telômero e Mapeamento 3D Resolvido por Haplótipos via Sequenciamento Nanopore em Plataforma Única"
date: 2026-12-15 08:00:00 -0300
categories: ["bioinformatica", "genomica"]
tags: ["nanopore", "telomere-to-telomere", "haplotype-phasing", "chromatin-loops", "long-reads"]
journal: "Nature communications"
doi: "10.1038/s41467-026-80297-y"
original_url: "https://doi.org/10.1038/s41467-026-80297-y"
original_title: "Single-platform nanopore sequencing enables diploid telomere-to-telomere genome assembly and haplotype-resolved 3D chromatin maps"
authors: "Gross C, Potabattula R, Cheng F, Leuchtenberg S, Hartung HS, et al."
year: 2026
---

A obtenção de genomas completos, livres de lacunas (*gapless*), tem sido um dos maiores marcos da genômica contemporânea, permitindo a resolução de regiões altamente repetitivas, centrômeros e telômeros. Contudo, a dependência histórica de abordagens híbridas e de múltiplas plataformas de sequenciamento impõe barreiras financeiras e logísticas severas à escalabilidade dessas análises. A lacuna tecnológica central reside na ausência de pipelines unificados capazes de superar a alta taxa de erro inerente a leituras longas sem comprometer a acurácia de consenso em sequências complexas e sem o uso de dados parentais para o fasedmento haplotípico.

### O Pipeline, Algoritmo ou Abordagem Computacional
O estudo apresenta um fluxo de trabalho otimizado e baseado exclusivamente em tecnologia Oxford Nanopore (*Nanopore-only*), integrando dados de leituras ultralongas (*ultra-long reads*) e informações de conformação da cromatina. O pipeline computacional contorna a necessidade de polimento híbrido ou sequenciamento *Duplex*, empregando algoritmos avançados de sobreposição e montagem *de novo* adaptados para lidar com matrizes de satélites e regiões centroméricas. Para a resolução de haplótipos em escala cromossômica, os autores utilizaram dados de contato de cromatina gerados a partir da mesma plataforma, eliminando a dependência de trios familiares (*parental information*). Além disso, ferramentas bioinformáticas de mineração de padrões de metilação baseadas em aprendizado estatístico foram acopladas ao fluxo para identificar a origem parental dos alelos, permitindo análises integradas de organização cromatínica alelo-específica e assinaturas de inativação do cromossomo X com alta resolução espacial.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este avanço metodológico dialoga diretamente com a Linha de Pesquisa 1 do LaBiOmicS: **Genômica Estrutural e Funcional & Mitogenômica**, uma vez que a capacidade de gerar montagens cromossômicas completas a partir de uma única plataforma reduz drasticamente os artefatos técnicos e otimiza a anotação gênica em regiões estruturalmente complexas. Adicionalmente, o rigor computacional no desenvolvimento de algoritmos de fasedmento e o processamento em larga escala de dados estruturais conectam-se fortemente com a Linha de Pesquisa 5 (**Biologia Computacional e IA**) e com a Linha 6 (**Reprodutibilidade e Replicabilidade**), ao disponibilizar conjuntos de dados abertos e pipelines escaláveis que viabilizam a reproducibilidade de análises ômicas tridimensionais de alta complexidade.
