---
layout: post
title: "Modelagem Hemodinâmica Computacional e Dinâmica de Fluidos em Placentas em Escala de Órgão Completo para Avaliação da Captação de Oxigênio Fetal"
date: 2026-12-02 08:00:00 -0300
categories: ["bioinformatica", "ia-em-biologia"]
tags: ["computational-fluid-dynamics", "biological-modelling", "biophysic-simulation", "systems-biology"]
journal: "PLoS computational biology"
doi: "10.1371/journal.pcbi.1013965"
original_url: "https://doi.org/10.1371/journal.pcbi.1013965"
original_title: "The impact of placental structure on haemodynamics and fetal oxygen uptake"
authors: "Crowson Z, Blakey A, Amanitis D, Mcnair R, Leach L, et al."
year: 2026
---

A placenta desempenha um papel fundamental na reprodução humana, mediando a troca de oxigênio, nutrientes e resíduos entre a mãe e o feto. No entanto, os mecanismos exatos pelos quais a complexa arquitetura tridimensional placentária influencia a hemodinâmica materna e a eficiência do transporte de oxigênio permanecem insuficientemente compreendidos, representando uma lacuna crítica no entendimento de desfechos gestacionais adversos. Este estudo aborda esse gargalo através da implementação de simulações avançadas de dinâmica de fluidos computacional (CFD) integradas a geometrias placentárias 2D e 3D em escala de órgão completo, parametrizadas com dados experimentais de micro-tomografia computadorizada baseada em radiação síncrotron.

### O Pipeline, Algoritmo ou Abordagem Computacional
A abordagem metodológica combinou simulações computacionais eficientes em geometrias bidimensionais representativas para análise de sensibilidade de parâmetros hemodinâmicos, cujos resultados fundamentaram um modelo tridimensional abrangente em escala real. O pipeline computacional integrou dados de micro-CT ex vivo para mapear características anatômicas complexas, incluindo a distribuição espacial e contagem de artérias e veias deciduais, a topografia de paredes septais e a densidade de árvores vilosas fetais. Foram simulados o fluxo sanguíneo materno, o transporte de solutos dissolvidos e a captação de oxigênio no espaço interviloso. Adicionalmente, os autores desenvolveram e validaram um modelo matemático reduzido analiticamente tratável, permitindo elucidar os direcionadores mecânicos fundamentais do transporte materno-fetal e expor a razão veia-artéria como um indicador-chave da eficiência placentária.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este trabalho dialoga diretamente com a Linha 5 do LaBiOmicS - **Biologia Computacional e IA**, que enfatiza o desenvolvimento de modelos matemáticos e simulações computacionais avançadas para a compreensão de sistemas biológicos complexos. A utilização de modelagem multifísica, algoritmos de CFD e a redução de modelos complexos em arcabouços analíticos refletem a essência da computação científica aplicada à biomedicina. A integração de dados de imagem de alta resolução em pipelines de simulação numérica demonstra a capacidade da bioinformática estrutural e de sistemas em decodificar a relação entre forma e função biológica em larga escala.
