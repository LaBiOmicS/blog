---
layout: post
title: "Compactação de Modelos Baseados no AlphaFold para Predição Estrutural Específica de Domínios: O Caso do MHC-Peptídeo"
date: 2026-12-16 08:00:00 -0300
categories: ["bioinformatica", "ia-em-biologia"]
tags: ["alphafold", "machine-learning", "protein-structure", "bioinformatics", "optimization"]
journal: "Bioinformatics (Oxford, England)"
doi: "10.1093/bioinformatics/btag703"
original_url: "https://doi.org/10.1093/bioinformatics/btag703"
original_title: "On the Compressibility of Domain-Specific AlphaFold Models: A Case Study in MHC-Peptide Structure Prediction"
authors: "Kalitin D, Beigi FA, Glukhov E, Zhu Y, Stepanenko D, et al."
year: 2026
---

Apesar do revolucionário impacto de modelos de predição de estrutura proteica em larga escala, como o AlphaFold 2, a sua dependência de intensa parametrização e de Alinhamentos de Sequências Múltiplas (MSAs) acarreta custos computacionais proibitivos para análises em alto rendimento. Em famílias proteicas estruturalmente hiperconservadas, como as proteínas do Complexo Principal de Histocompatibilidade (MHC), grande parte dessa complexidade algorítmica e dos recursos computacionais expendidos revela-se redundante. O presente estudo aborda esse gargalo ao investigar se modelos especializados por domínio podem sofrer compressão estrutural expressiva sem perda significativa de acurácia preditiva.

### O Pipeline, Algoritmo ou Abordagem Computacional
Os autores desenvolveram o MHC-Fine Light, uma versão altamente comprimida e otimizada derivada do modelo base MHC-Fine. A estratégia metodológica consistiu em introduzir ruído progressivo nas entradas de MSA, reduzir as ativações associadas e incorporar conexões de salto (*skip connections*), culminando em uma arquitetura completamente independente de dados de MSA. Adicionalmente, a redução racional do número de blocos Evoformer otimizou drasticamente o fluxo de dados. A validação computacional demonstrou que o MHC-Fine Light reduz o tempo de inferência em 50%, alcança um desvio quadrático médio (RMSD) mediano de Cα para peptídeos de 1,136 Å e gera 79,49% das predições com RMSD inferior a 2 Å. Todo o código-fonte e os pesos dos modelos encontram-se disponíveis publicamente via Zenodo e Bitbucket para reprodutibilidade da pesquisa.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este trabalho dialoga diretamente com a Linha de Pesquisa **5. Biologia Computacional e IA** do LaBiOmicS, que prioriza o desenvolvimento de algoritmos otimizados, modelos de aprendizado de máquina e aplicações de inteligência artificial em biologia estrutural. A capacidade de comprimir modelos baseados em deep learning — como o AlphaFold — reduz barreiras de infraestrutura de hardware e viabiliza o processamento em larga escala, alinhando-se também com as diretrizes de **6. Reprodutibilidade e Replicabilidade**, ao disponibilizar código aberto e fluxos computacionais eficientes para a comunidade científica.
