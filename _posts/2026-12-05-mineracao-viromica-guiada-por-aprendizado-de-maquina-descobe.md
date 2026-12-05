---
layout: post
title: "Mineração Viromica Guiada por Aprendizado de Máquina: Descoberta de Coronavírus e Pararparamixovírus em Coleções de História Natural"
date: 2026-12-05 08:00:00 -0300
categories: ["bioinformatica", "metagenomica", "ia-em-biologia"]
tags: ["machine-learning", "viroma", "shotgun-sequencing", "sars-like", "modelagem-preditiva"]
journal: "Nature communications"
doi: "10.1038/s41467-026-78789-y"
original_url: "https://doi.org/10.1038/s41467-026-78789-y"
original_title: "Model-guided discovery of bat coronaviruses and paramyxoviruses in contemporary natural history collections"
authors: "Juman MM, McDonough MM, Ferguson AW, Han BA, Andemwana FB, et al."
year: 2026
---

A exploração de coleções de museus e acervos de história natural para a descoberta de patógenos enfrenta historicamente gargalos logísticos e custos elevados associados ao rastreamento metagenômico em larga escala de espécimes mal catalogados. A lacuna central reside na ausência de abordagens computacionais direcionadas que otimizem a amostragem em coleções criogênicas extensas. Para superar esse desafio, este estudo implementou modelos avançados de aprendizado de máquina voltados à predição de adequação de hospedeiros (morcegos), orientando o escaneamento computacional e laboratorial direcionado para a recuperação de sequências virais de coronavírus e paramixovírus.

### O Pipeline, Algoritmo ou Abordagem Computacional
O fluxo metodológico baseou-se no desenvolvimento e na aplicação de modelos preditivos baseados em machine learning para mapear a probabilidade de ocorrência viral com base em variáveis espaciais, temporais e taxonômicas dos hospedeiros. A partir das predições geradas pelos algoritmos, o processamento de dados ômicos envolveu o sequenciamento metagenômico do tipo shotgun de tecidos criopreservados provenientes de 38 expedições em três continentes. O pipeline de bioinformática integrou algoritmos de montagem de 'de novo', mapeamento de leituras de alto rendimento e ferramentas de anotação taxonômica automatizada para filtrar e reconstruir os genomas virais. Essa abordagem permitiu recuperar 16 sequências de coronavírus e 3 de paramixovírus, validando de maneira estatística e computacional as espécies hospedeiras preditas pelos modelos, incluindo a identificação de um coronavírus SARS-like e um ortopararamixovírus em espécimes de *Rhinolophus denti*.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este trabalho dialoga diretamente com duas das principais linhas de atuação do LaBiOmicS. Primeiramente, conecta-se à linha de **Microbioma e Viroma**, ao avançar na ecologia microbiana e na prospecção computacional de viromas complexos a partir de tecidos de hospedeiros silvestres. Em segundo lugar, alinha-se estritamente à linha de **Biologia Computacional e IA**, demonstrando a aplicabilidade prática de modelos preditivos baseados em aprendizado de máquina para otimizar o processamento de dados em larga escala e guiar a mineração metagenômica, reduzindo o esforço experimental e maximizando o rendimento na descoberta de novos agentes virais de relevância epidemiológica.
