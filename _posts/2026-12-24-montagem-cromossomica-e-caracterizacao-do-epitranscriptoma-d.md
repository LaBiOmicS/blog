---
layout: post
title: "Montagem cromossômica e caracterização do epitranscriptoma de Aquarius najas via integração de dados PacBio HiFi, Omni-C e Iso-Seq"
date: 2026-12-24 08:00:00 -0300
categories: ["genomica", "bioinformatica"]
tags: ["pacbio-hifi", "mitogenomica", "splicing-alternativo", "methylome", "genome-assembly"]
journal: "BMC genomics"
doi: "10.1186/s12864-026-13691-x"
original_url: "https://doi.org/10.1186/s12864-026-13691-x"
original_title: "The genome of Aquarius najas reveals conserved chromosome organization in Gerridae and stable epigenetic and splicing landscapes"
authors: "Palahí A, Müller IA, Gudmunds E, Hufton J, Husby A"
year: 2026
---

A obtenção de montagens genômicas em nível de cromossomo é um marco fundamental para decodificar como a arquitetura nuclear e a regulação epigenética moldam a adaptação e a diversidade genética em populações naturais. No entanto, a carcaterização precisa de genomas complexos de insetos semi-aquáticos (família Gerridae) historicamente esbarrou em limitações metodológicas na resolução de regiões repetitivas e na anotação de isoformas transcricionais. Para preencher essa lacuna computacional e biológica, este estudo apresenta a reconstrução genômica de alta contiguidade para *Aquarius najas*, superando gargalos na montagem de repetições e na identificação de variantes de splicing.

### O Pipeline, Algoritmo ou Abordagem Computacional
O fluxo de trabalho bioinformático combinou dados de sequenciamento de leitura longa de alta acurácia PacBio HiFi, dados de conformação cromossômica Omni-C e leituras de RNA de molécula única em plena extensão (Iso-Seq). A estratégia de montagem nuclear e mitocondrial integrou algoritmos avançados de hierarquização e correção de erros para lidar com um genoma de 883 Mb ancorado em 11 autossomos e um cromossomo X, resultando em um N50 impressionante de 73.5 Mb e alta completude avaliada pelo BUSCO. O pipeline de anotação utilizou modelagem baseada em evidências transcricionais de Iso-Seq para mapear 14.465 genes codificadores de proteínas e caracterizar o repetitoma, que compreende cerca de 50% do genoma (com predominância de elementos LINE). Adicionalmente, pipelines específicos de bioinformática processaram dados de bissulfito para mapear o metiloma em escala global, revelando um nível médio de metilação de DNA de 13% com enriquecimento em éxons, enquanto ferramentas de mapeamento de splice-junctions quantificaram a complexidade transcriptômica e o uso diferencial de isoformas ao longo do desenvolvimento e entre sexos.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este trabalho dialoga diretamente com duas linhas de pesquisa centrais do LaBiOmicS. Primeiramente, conecta-se à **Linha 1 (Genômica Estrutural e Funcional & Mitogenômica)**, ao demonstrar a aplicação robusta de pipelines integrados de montagem cromossômica (PacBio + Omni-C) e anotação gênica para resolver arquiteturas genômicas complexas e mitogenomas. Em segundo lugar, alinha-se à **Linha 2 (Transcriptômica e Expressão Gênica)** ao explorar a complexidade do spliceoma e a dinâmica de isoformas através de dados de Iso-Seq, fornecendo uma base computacional sólida para a investigação de eventos pós-transcricionais e epigenéticos que governam novidades ecológicas em insetos.
