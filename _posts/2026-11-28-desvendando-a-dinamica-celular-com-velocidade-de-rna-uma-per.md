---
layout: post
title: "Desvendando a Dinâmica Celular com Velocidade de RNA: Uma Perspectiva Bioinformática de Modelos Cinéticos a Redes Neurais Profundas e Modelos de Fundação"
date: 2026-11-28 08:00:00 -0300
categories: ["transcriptomica", "ia-em-biologia"]
tags: ["rna-velocity", "scrnaseq", "deep-learning", "modelos-de-fundacao", "dinamica-transcricional"]
journal: "Nature methods"
doi: "10.1038/s41592-026-03387-1"
original_url: "https://doi.org/10.1038/s41592-026-03387-1"
original_title: "Mechanism-grounded RNA velocity: from kinetic models to deep learning and foundation models"
authors: "Li Y, Wu X, Luo Y"
year: 2026
---

A sequenciação de RNA de célula única (scRNA-seq) revolucionou nossa capacidade de caracterizar estados celulares com resolução sem precedentes. No entanto, uma limitação inerente a essa tecnologia é que ela captura apenas um "instantâneo" estático do perfil de expressão gênica de uma célula, dificultando a inferência de processos dinâmicos como diferenciação celular ou progressão de doenças. A "velocidade de RNA" (RNA velocity) surge como uma abordagem computacional engenhosa para superar essa limitação, estimando a taxa instantânea de mudança na expressão gênica ao utilizar as proporções de mRNA *spliced* (maduro) e *unspliced* (recém-transcrito). Desde sua introdução, diversos *frameworks* computacionais foram desenvolvidos, mas a inferência robusta permanece um desafio devido a suposições cinéticas simplificadas, consideração limitada de redes regulatórias gênicas e incorporação insuficiente de restrições de trajetória de desenvolvimento. Este artigo revisa os avanços recentes na inferência da velocidade de RNA e propõe caminhos para uma abordagem mais fundamentada em mecanismos biológicos.

### O Pipeline, Algoritmo ou Abordagem Computacional
A metodologia central da velocidade de RNA baseia-se na premissa de que a relação entre as formas *unspliced* e *spliced* do mRNA pode ser usada para inferir a direção e a magnitude das mudanças na expressão gênica. Inicialmente, modelos baseados em equações diferenciais ordinárias (EDOs) determinísticas foram empregados para modelar a cinética de transcrição, *splicing* e degradação do mRNA. Embora inovadores, esses modelos frequentemente dependiam de suposições simplificadas sobre as taxas cinéticas e a independência entre os genes.
Com o tempo, o campo evoluiu para incluir abordagens probabilísticas, que permitem a quantificação da incerteza nas estimativas, e, mais recentemente, métodos baseados em *deep learning*. As redes neurais profundas oferecem a capacidade de capturar relações não lineares complexas e dependências de ordem superior nos dados de scRNA-seq, potencialmente superando as limitações dos modelos cinéticos mais simples.
O artigo destaca a necessidade de uma "velocidade de RNA fundamentada em mecanismos" (*mechanism-grounded RNA velocity*), que visa integrar conhecimento biológico mais profundo nas abordagens computacionais. Isso inclui a incorporação de:
1.  **Conhecimento de redes regulatórias gênicas (GRNs)**: Utilizando informações sobre interações entre fatores de transcrição e seus alvos para refinar as previsões de dinâmica gênica.
2.  **Restrições de trajetória de desenvolvimento**: Incorporando dados ou conhecimentos prévios sobre as vias de diferenciação celular para guiar a inferência da velocidade.
3.  **Contexto espacial**: Integrando dados de transcriptômica espacial para considerar como a localização celular influencia a dinâmica transcricional.
4.  **Modelos de fundação de célula única (*single-cell foundation models*)**: Aproveitando o poder de modelos de IA de grande escala pré-treinados em vastos conjuntos de dados de célula única para inferir padrões complexos e generalizáveis de dinâmica celular.
Esses avanços prometem maior precisão, robustez e interpretabilidade biológica, expandindo significativamente a utilidade da velocidade de RNA para desvendar mecanismos de doenças em tecidos complexos.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este trabalho se alinha diretamente com duas das principais linhas de pesquisa do LaBiOmicS. Primeiramente, a **Transcriptômica e Expressão Gênica** é o cerne do estudo, pois a velocidade de RNA é uma ferramenta fundamental para analisar a dinâmica da expressão gênica em nível de célula única. A capacidade de inferir a direção das mudanças transcricionais é crucial para identificar estados celulares transicionais, prever destinos celulares e desvendar redes de co-expressão gênica em processos biológicos complexos, como desenvolvimento e doenças. A discussão sobre a integração de redes regulatórias gênicas aprimora a compreensão dos mecanismos subjacentes à expressão.
Em segundo lugar, a linha de **Biologia Computacional e IA** é central para a evolução metodológica apresentada. O artigo detalha a progressão de modelos cinéticos determinísticos para abordagens probabilísticas e, notavelmente, para o uso de *deep learning* e o conceito emergente de *single-cell foundation models*. Isso reflete o compromisso do LaBiOmicS com o desenvolvimento e aplicação de algoritmos avançados, *machine learning* e *deep learning* para extrair insights biológicos de dados ômicos em larga escala. A busca por maior robustez, precisão e interpretabilidade através da integração de conhecimento biológico e modelos de IA de ponta é um pilar fundamental da nossa pesquisa em Biologia Computacional.
