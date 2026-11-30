---
layout: post
title: "nf-hlamajority: Elevando a Precisão da Genotipagem de HLA com um Pipeline Nextflow de Consenso para Predição de Neoantígenos"
date: 2026-11-30 08:00:00 -0300
categories: ["bioinformatica", "reprodutibilidade"]
tags: ["nextflow", "hla-genotyping", "neoantigenos", "benchmarking", "genomica-computacional"]
journal: "Bioinformatics (Oxford, England)"
doi: "10.1093/bioinformatics/btag891"
original_url: "https://doi.org/10.1093/bioinformatics/btag891"
original_title: "nf-hlamajority: an automated Nextflow pipeline for consensus HLA genotyping in neoantigen prediction workflows"
authors: "Ryan K, Smith S, Barkley LR, Broin PÓ"
year: 2026
---

A predição de neoantígenos é um pilar fundamental na imunoterapia do câncer, permitindo a identificação de alvos específicos para o sistema imune do paciente. Um passo crítico nesse processo é a genotipagem precisa dos Antígenos Leucocitários Humanos (HLA), que são essenciais para a apresentação de peptídeos. No entanto, a acurácia da genotipagem de HLA pode variar significativamente entre as diferentes ferramentas computacionais existentes, e a ausência de um pipeline robusto que integre e harmonize essas abordagens tem sido um gargalo computacional. Estudos anteriores demonstraram que uma estratégia de votação por maioria, combinando resultados de múltiplas ferramentas, pode melhorar substancialmente a precisão da genotipagem de HLA. Para preencher essa lacuna, foi desenvolvido o `nf-hlamajority`, um pipeline Nextflow que automatiza a genotipagem consensual de HLA, visando otimizar os fluxos de trabalho de predição de neoantígenos.

### O Pipeline, Algoritmo ou Abordagem Computacional
O `nf-hlamajority` é um pipeline bioinformático implementado em Nextflow, projetado para realizar a genotipagem de HLA de Classe I (genes HLA-A, HLA-B e HLA-C) a partir de dados de sequenciamento de DNA (WES e WGS). A metodologia central do pipeline reside na integração de quatro ferramentas de genotipagem de HLA amplamente reconhecidas: Optitype, Polysolver, HLA*LA e Kourami. Para cada gene HLA, o `nf-hlamajority` emprega uma abordagem de votação por maioria: o genótipo final atribuído é aquele que foi consistentemente identificado pela maioria das ferramentas.

A robustez do `nf-hlamajority` foi rigorosamente avaliada através de benchmarking. Utilizando genótipos derivados de PCR como padrão-ouro, o pipeline foi testado com dados de sequenciamento de exoma completo (WES) e genoma completo (WGS) do Projeto 1000 Genomas, além de dados WES de linhagens celulares NCI-60. Nos dados WES do Projeto 1000 Genomas, o `nf-hlamajority` alcançou uma acurácia notável de 98,9%, 99,0% e 99,1% para os genes HLA-A, B e C, respectivamente, validando a eficácia da abordagem de votação por maioria. Em dados WGS, o desempenho foi comparável ao da melhor ferramenta individual. Para garantir sua aplicabilidade prática, o `nf-hlamajority` foi integrado ao Landscape of Effective Neoantigens Software (LENS), tornando-o acessível para fluxos de trabalho de predição de neoantígenos. O pipeline é de código aberto, licenciado sob MIT, e está disponível publicamente no GitHub e Zenodo, promovendo a transparência e a colaboração.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este trabalho se alinha diretamente com múltiplas linhas de pesquisa do LaBiOmicS, reforçando o princípio fundamental de que a bioinformática e a biologia computacional são o elo principal de todas as análises.

Primeiramente, o desenvolvimento do `nf-hlamajority` se encaixa perfeitamente na linha de **Reprodutibilidade e Replicabilidade**. A utilização do Nextflow como orquestrador do workflow garante a execução consistente e escalável do pipeline, facilitando a reprodutibilidade dos resultados. O benchmarking exaustivo, comparando o desempenho do pipeline com um padrão-ouro e ferramentas individuais, é um pilar da ciência replicável. Além disso, a disponibilização do código-fonte sob uma licença de código aberto (MIT) e em repositórios como GitHub e Zenodo exemplifica a adesão aos princípios da ciência aberta.

Em segundo lugar, o foco na genotipagem de HLA e na predição de neoantígenos estabelece uma forte conexão com a linha de **Genômica Estrutural e Funcional**. A identificação precisa de variantes nos genes HLA é crucial para entender a função imunológica e a resposta a tratamentos, representando uma análise de variação genômica com implicações funcionais diretas.

Por fim, a concepção e implementação de um pipeline que integra múltiplos algoritmos e aplica uma estratégia de consenso (votação por maioria) para melhorar a acurácia é um exemplo claro da linha de **Biologia Computacional e IA**. Embora a votação por maioria seja um algoritmo relativamente simples, sua aplicação estratégica para resolver um problema complexo de genotipagem e a integração em um fluxo de trabalho automatizado demonstram o desenvolvimento de abordagens computacionais inovadoras.
