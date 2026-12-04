---
layout: post
title: "VMH 2.0: Uma Base de Conhecimento Integrada para Modelagem Metabólica Humana, Microbioma e Interações Fármaco-Metabólicas em Larga Escala"
date: 2026-12-04 08:00:00 -0300
categories: ["bioinformatica", "metagenomica", "microbioma"]
tags: ["metabolic-modeling", "systems-biology", "microbiome", "rest-api", "knowledge-base"]
journal: "Nucleic acids research"
doi: "10.1093/nar/gkag1243"
original_url: "https://doi.org/10.1093/nar/gkag1243"
original_title: "VMH 2.0: a knowledge base connecting human and microbial metabolism with nutrition, drugs, and disease"
authors: "Chenna S, Pasha UW, Alwer S, Blazuk S, Cooney J, et al."
year: 2026
---

A compreensão abrangente das complexas interações entre o metabolismo humano, a microbiota intestinal, a nutrição, a farmacologia e a patogênese representa um dos maiores desafios da biologia de sistemas contemporânea. Embora o sequenciamento ômico em larga escala gere terabytes de dados diariamente, a tradução desses dados em insights mecanísticos e clínicos frequentemente esbarra na fragmentação de bancos de dados e na ausência de modelos preditivos integrados que capturem a bioenergética e os fluxos metabólicos em nível de organismo e comunidade. Para mitigar esse gargalo computacional e analítico, a recente atualização da plataforma Virtual Metabolic Human (VMH 2.0) emerge como um marco na integração de dados multi-ômicos e modelagem baseada em restrições.

### O Pipeline, Algoritmo ou Abordagem Computacional
O VMH 2.0 foi totalmente reestruturado como uma base de conhecimento hiperconectada, sustentada por pipelines avançados de reconstrução metabólica e biologia computacional. A arquitetura computacional abriga modelos de corpo inteiro específicos para sexo e órgãos (abrangendo adultos e recém-nascidos), além de uma expansão massiva na camada microbiana, que agora computa mais de 255.000 reconstruções genômicas individuais com predição de fluxos de captação e secreção. Utilizando algoritmos de modelagem baseada em restrições (constraint-based modeling), a plataforma integra 14.451 modelos de comunidades microbianas específicas de amostras. A infraestrutura de dados foi drasticamente ampliada para incluir redes de doenças humanas vinculadas a ontologias fenotípicas, itens nutricionais e uma camada dedicada a fármacos que mapeia o metabolismo microbiano de drogas e dados experimentais de crescimento fármaco-microrganismo. Do ponto de vista de engenharia de software e bioinformática, a plataforma adere estritamente aos princípios FAIR (Findable, Accessible, Interoperable, Reusable) por meio de uma API REST redesenhada, um novo endpoint SPARQL para consultas semânticas complexas, ferramentas embutidas para processamento de metabolômica e um assistente conversacional baseado em consultas estruturadas ao banco de dados.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este avanço dialoga diretamente com duas linhas de pesquisa centrais do Laboratório de Bioinformática e Ciências Ômicas (LaBiOmicS): a Linha 3 (Microbioma e Viroma) e a Linha 4 (Metagenômica e Resistoma). Ao fornecer centenas de milhares de reconstruções metabólicas microbianas e modelos de comunidades, o VMH 2.0 oferece a arcabouço computacional necessário para interpretar dados metagenômicos de *shotgun* e perfis taxonômicos e funcionais de microbiomas complexos. Além disso, a conexão direta entre perfis genômicos microbianos, vias metabólicas e o metabolismo de fármacos fortalece a mineração de dados em larga escala e o desenvolvimento de abordagens preditivas em biologia computacional, alinhando-se perfeitamente ao ecossistema de ferramentas e modelos analíticos desenvolvidos no Menegidio Lab.
