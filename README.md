# Análise de Ocorrências Criminais com Redes Complexas e Cadeias de Markov

Projeto desenvolvido para a disciplina de Redes Complexas da Universidade de São Paulo (USP).

## 📖 Sobre o projeto

Este projeto aplica conceitos de **Redes Complexas**, **Processamento de Linguagem Natural (PLN)** e **Cadeias de Markov** para analisar ocorrências criminais.

As descrições dos crimes são transformadas em embeddings utilizando modelos pré-treinados de linguagem. A partir da similaridade semântica entre as ocorrências, é construída uma rede onde cada nó representa um registro criminal e as conexões representam a semelhança entre eles.

Após a construção da rede, são realizadas análises estruturais e a criação de uma matriz de transição baseada em Cadeias de Markov.

---

## 🎯 Objetivos

- Representar ocorrências criminais como uma Rede Complexa;
- Calcular similaridades semânticas entre descrições de crimes;
- Construir um grafo baseado nas similaridades encontradas;
- Analisar propriedades da rede;
- Gerar uma matriz de transição utilizando Cadeias de Markov;
- Explorar padrões presentes nos dados.

---

## 🛠 Tecnologias Utilizadas

- Python
- Google Colab
- Pandas
- NumPy
- NetworkX
- Sentence Transformers
- Scikit-learn
- Matplotlib

---

## 📂 Base de Dados

Foi utilizada uma base contendo registros de ocorrências criminais, incluindo:

- Descrição da ocorrência;
- Município;
- Demais informações relevantes para análise.

---

## ⚙️ Metodologia

O projeto segue as seguintes etapas:

1. Carregamento e preparação dos dados;
2. Geração de embeddings utilizando Sentence Transformers;
3. Cálculo da similaridade por cosseno entre as descrições;
4. Construção da Rede Complexa utilizando NetworkX;
5. Geração da matriz de adjacência;
6. Normalização da matriz para obtenção da matriz de transição;
7. Aplicação de Cadeias de Markov para análise da rede.

---

## 📊 Principais Bibliotecas

- pandas
- numpy
- networkx
- sentence-transformers
- scikit-learn
- matplotlib

---

## 📈 Resultados

O projeto demonstra como técnicas de Processamento de Linguagem Natural podem ser combinadas com Redes Complexas para representar e analisar relações entre ocorrências criminais.

A construção do grafo permite identificar conexões entre registros semelhantes e utilizar Cadeias de Markov para explorar possíveis padrões de transição na rede.

---

## 🚀 Como executar

1. Clone este repositório:

```bash
git clone https://github.com/seu-usuario/analise-ocorrencias-criminais.git
```

2. Instale as dependências:

```bash
pip install -r requirements.txt
```

3. Abra o notebook no Google Colab ou Jupyter Notebook.

---

## 👨‍💻 Autor

**André Dalla Déa Trombini**

Graduando em Sistemas de Informação  
Universidade de São Paulo (USP)
