# 📍 Percepção de IA e Privacidade em Jogos Geolocalizados

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Jupyter](https://img.shields.io/badge/Made%20with-Jupyter-orange)
![Status](https://img.shields.io/badge/Status-Research-green)
![Subject](https://img.shields.io/badge/Assunto-Computação%20Ubíqua-purple)

Este repositório contém o código-fonte, os dados e a análise estatística desenvolvida para o artigo **"Percepções de usuários sobre jogos geolocalizados e o uso de inteligência artificial: um estudo exploratório"**.

O projeto investiga como jogadores de *Location-Based Games* (como Pokémon GO) percebem a atuação de algoritmos de Inteligência Artificial e como lidam com questões de privacidade e compartilhamento de localização.

---

## 📋 Sobre o Projeto

Jogos Geolocalizados (LBSGs) transformaram o espaço urbano em tabuleiros digitais. No entanto, a tecnologia que torna isso possível muitas vezes é "invisível". Este estudo exploratório, realizado com **112 participantes**, buscou responder:

1.  A experiência do jogador facilita a percepção da IA?
2.  O conhecimento técnico em TI quebra a imersão ou torna a IA mais óbvia?
3.  O medo da vigilância (privacidade) impede as pessoas de jogarem?

A análise foi conduzida utilizando uma abordagem mista (**Quantitativa** via testes estatísticos e **Qualitativa** via análise de conteúdo).

---

## 🛠️ Tecnologias e Bibliotecas

A análise foi realizada inteiramente em **Python** utilizando o Google Colab. As principais bibliotecas utilizadas foram:

* **Pandas & Numpy:** Manipulação e limpeza dos dados brutos.
* **Scipy (Stats):** Testes de hipóteses (Qui-Quadrado de Pearson, Teste Exato de Fisher).
* **Matplotlib & Seaborn:** Visualização de dados (Gráficos de Barras, Pizza, Heatmaps).
* **WordCloud:** Visualização qualitativa inicial.

---

## 📂 Estrutura do Repositório

```bash
├── data/
│   ├── raw_data.csv          # Dados brutos anonimizados do questionário
│   └── processed_data.csv    # Dados limpos prontos para análise
├── notebooks/
│   └── analise_estatistica.ipynb  # O código principal (Google Colab)
├── docs/
│   └── artigo_draft.pdf      # (Opcional) Versão preliminar do artigo
├── images/                   # Gráficos gerados para o artigo
│   ├── distribuicao_genero.png
│   ├── heatmap_h1.png
│   └── ...
└── README.md