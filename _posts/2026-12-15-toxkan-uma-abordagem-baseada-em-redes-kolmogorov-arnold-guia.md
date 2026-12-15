---
layout: post
title: "ToxKAN: Uma Abordagem Baseada em Redes Kolmogorov-Arnold Guiadas por Conhecimento para a Predição Mecanística de Toxicidade de Fármacos"
date: 2026-12-15 08:00:00 -0300
categories: ["bioinformatica", "ia-em-biologia"]
tags: ["kolmogorov-arnold", "machine-learning", "expressao-genica", "biologia-computacional", "deep-learning"]
journal: "Bioinformatics (Oxford, England)"
doi: "10.1093/bioinformatics/btag940"
original_url: "https://doi.org/10.1093/bioinformatics/btag940"
original_title: "ToxKAN: A Knowledge-Guided Kolmogorov-Arnold Framework for Mechanistic Drug Toxicity Prediction"
authors: "Zhang Z, Cao Y, Shen S, Zhang X, He S, et al."
year: 2026
---

A predição precisa da toxicidade de compostos químicos é um dos pilares mais críticos e desafiadores no desenvolvimento de novos fármacos e na avaliação de segurança clínica. Historicamente, a modelagem computacional em toxicologia tem enfrentado um persistente compromisso (trade-off) entre a alta capacidade preditiva de algoritmos de aprendizado profundo (deep learning) e a interpretabilidade mecanicista oferecida por modelos estatísticos tradicionais. Essa dicotomia compromete a adoção irrestrita de ferramentas de inteligência artificial em processos regulatórios, onde a compreensão biológica subjacente ao evento tóxico é tão essencial quanto a acurácia numérica da predição. Para superar esse gargalo, o estudo apresenta o ToxKAN, uma arquitetura computacional inovadora que integra dados de estruturas químicas e perfis de expressão gênica guiados por Vias de Adverse Outcomes (AOP).

### O Pipeline, Algoritmo ou Abordagem Computacional
O framework ToxKAN baseia-se em Redes Kolmogorov-Arnold (KANs) guiadas por conhecimento prévio, rompendo com a tradicional arquitetura baseada estritamente em Perceptrons Multicamadas (MLPs). O pipeline computacional integra representações de grafos moleculares (estruturas químicas) a dados de transcriptômica de alto rendimento (perfis de expressão gênica), mapeando vias biológicas associadas a eventos adversos. Através da flexibilidade matemática das funções ativacionais aprendíveis nas arestas das redes KAN, o modelo consegue mapear caminhos de raciocínio hierárquico biologicamente coerentes. Além disso, o algoritmo é capaz de priorizar genes centrais de toxicidade mesmo em cenários de baixo sinal estatístico, onde análises diferenciais de expressão gênica convencionais frequentemente falham, gerando representações latentes estruturadas em torno de mecanismos toxicológicos reais.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este trabalho dialoga diretamente com a Linha 5 (Biologia Computacional e IA) e com a Linha 2 (Transcriptômica e Expressão Gênica) do LaBiOmicS. Ao propor uma inovação algorítmica profunda — substituindo MLPs por KANs orientadas por conhecimento biológico — o ToxKAN exemplifica o desenvolvimento de modelos avançados de aprendizado de máquina aplicados à integração de dados ômicos em larga escala. A capacidade da ferramenta de extrair redes de co-expressão e identificar biomarcadores e genes alvo em perfis transcricionais complexos reforça a missão do laboratório em desenvolver e aplicar a bioinformática como o elo principal na decodificação de mecanismos moleculares e na interpretabilidade de modelos computacionais preditivos.
