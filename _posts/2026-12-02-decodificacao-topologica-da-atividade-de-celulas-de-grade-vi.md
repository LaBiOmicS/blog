---
layout: post
title: "Decodificação Topológica da Atividade de Células de Grade via Path Lifting em Espaços de Cobertura para Navegação Espacial"
date: 2026-12-02 08:00:00 -0300
categories: ["bioinformatica", "ia-em-biologia"]
tags: ["topological-data-analysis", "computational-neuroscience", "machine-learning", "algorithms", "computational-modeling"]
journal: "PLoS computational biology"
doi: "10.1371/journal.pcbi.1014943"
original_url: "https://doi.org/10.1371/journal.pcbi.1014943"
original_title: "Topological decoding of grid cell activity via path lifting to covering spaces"
authors: "Yao YJ, Yoon IHR"
year: 2026
---

A compreensão de como o cérebro processa e decodifica informações espaciais de alta dimensionalidade a partir de populações neuronais permanece como um dos grandes gargalos na neurociência computacional. Embora as células de grade no córtex entorrinal medial forneçam um código espacial periódico organizado próximo a uma variedade toroidal (toroidal manifold), a forma exata como o sistema nervoso utiliza essa geometria para rastrear o posicionamento sem depender de sinais externos continua obscura. A lacuna metodológica reside na ausência de arcabouços analíticos capazes de mapear a dinâmica neural periódica diretamente para o espaço físico sem exigir modelos complexos de treinamento supervisionado.

### O Pipeline, Algoritmo ou Abordagem Computacional
O estudo introduz um arcabouço computacional inovador fundamentado em Análise de Dados Topológicos (TDA) para extrair coordenadas toroidais diretamente da atividade populacional de células de grade. O algoritmo utiliza a técnica matemática de *path-lifting* (levantamento de caminhos) para projetar e reconstruir trajetórias contínuas em espaços de cobertura (*covering spaces*). A pipeline processa dados brutos de disparos neuronais simulados por redes atrativas contínuas e gravações experimentais reais, aplicando transformações afins para recuperar o rastreamento espacial local. A validação demonstrou que o modelo computacional opera de maneira totalmente autônoma, sem necessidade de dados de treinamento prévios ou informações de posição externa, provando a robustez do algoritmo em processar sinais neurais complexos em larga escala.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este trabalho dialoga diretamente com a Linha 5 do LaBiOmicS — Biologia Computacional e IA, destacando-se pelo desenvolvimento de modelos algorítmicos avançados e métodos de decodificação baseados em topologia algébrica. Embora originado na neurociência, o pipeline computacional exemplifica a aplicação de abordagens matemáticas rigorosas para desvendar estados latentes em manifolds de alta dimensionalidade, alinhando-se à missão central do laboratório de promover a bioinformática e a biologia computacional como eixos integradores na análise preditiva de dados biológicos complexos.
