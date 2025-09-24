# Análise Comparativa de Heurísticas para o Quebra-Cabeça de 8 com A*

![Linguagem](https://img.shields.io/badge/Linguagem-Python-blue.svg)


## 📄 Introdução

Este projeto apresenta uma implementação do algoritmo de busca A* em Python para solucionar o clássico problema do "Quebra-Cabeça de 8". O foco principal não é apenas a solução do quebra-cabeça, mas sim uma análise do impacto de diferentes funções heurísticas na eficiência computacional do algoritmo.

Foram avaliadas duas heurísticas distintas:
1.  **Número de Peças Fora do Lugar**: Uma heurística simples.
2.  **Distância de Manhattan**: Uma heurística mais informada e precisa.

O objetivo é demonstrar, através de um benchmark exaustivo com todos os **181.440** estados solucionáveis, como a qualidade de uma heurística impacta diretamente o número de nós expandidos e a escalabilidade da busca para problemas de maior complexidade.

## 💡 Conceitos-Chave Abordados

* **Busca Informada (Heurística)**
* **Algoritmo A***: $f(n) = g(n) + h(n)$
* **Admissibilidade e Dominância de Heurísticas**
* **Análise de Complexidade e Desempenho**
* **Visualização de Dados com Matplotlib e Seaborn**


## 📊 Resultados Principais

A análise empírica confirmou de forma conclusiva a superioridade da **Distância Manhattan**. Como uma heurística que **domina** a de **Peças Fora do Lugar**, ela guia o algoritmo A* de forma muito mais eficiente, resultando em uma drástica redução no número de nós expandidos.

O gráfico abaixo ilustra o esforço computacional (nós expandidos). A "Distância de Manhattan" apresenta um crescimento muito mais controlado em comparação com a explosão exponencial da heurística mais simples.

![Escalabilidade das Heurísticas](graficos/densidade_x_performance.png)
