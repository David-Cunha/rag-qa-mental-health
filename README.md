# 🧠 RAG-QA-Mental-Health: Sistema de Q&A sobre Saúde Mental com RAG

![Python](https://img.shields.io/badge/Python-3.9%2B-blue.svg)
![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-Models%20%7C%20Datasets-yellow.svg)
![Transformers](https://img.shields.io/badge/Transformers-4.x-orange.svg)
![FAISS](https://img.shields.io/badge/FAISS-CPU-green.svg)
![License: MIT](https://img.shields.io/badge/License-MIT-purple.svg)

Um sistema inteligente de Perguntas e Respostas (Q&A) que utiliza a arquitetura **Retrieval-Augmented Generation (RAG)** para fornecer respostas precisas e contextualmente relevantes a questões sobre saúde mental. Este projeto demonstra a combinação de um sistema de busca vetorial eficiente com o poder de um modelo de linguagem generativo.

## 🎯 O Problema

A busca por informações confiáveis sobre saúde mental online pode ser desafiadora. Muitas vezes, os resultados são genéricos ou não respondem diretamente às dúvidas dos usuários. Este projeto aborda esse problema criando um sistema que não apenas busca informações, mas também as sintetiza em uma resposta coesa e natural, utilizando uma base de conhecimento curada.

## 🛠️ Arquitetura e Metodologia

Este projeto implementa um pipeline completo de RAG, dividido em duas etapas principais:

1.  **Retrieval (Recuperação):** Utilizando um modelo de *Sentence Transformers* (`all-MiniLM-L6-v2`), convertemos tanto as perguntas dos usuários quanto uma base de dados de FAQs sobre saúde mental em embeddings vetoriais de alta dimensão. Em seguida, usamos o **FAISS (Facebook AI Similarity Search)** para criar um índice vetorial que permite uma busca por similaridade semântica de forma ultrarrápida. Dada uma nova pergunta, o sistema recupera os `k` documentos mais relevantes (os "vizinhos mais próximos" no espaço vetorial).

2.  **Generation (Geração):** O contexto recuperado na etapa anterior é então injetado em um *prompt* estruturado e fornecido a um modelo de linguagem generativo (`google/flan-t5-small`). O modelo utiliza esse contexto para gerar uma resposta precisa e bem fundamentada, evitando alucinações e garantindo que a informação seja relevante para a pergunta do usuário.

### Fluxo do Processo
```
Pergunta do Usuário ➡️ Encoder (SentenceTransformer) ➡️ Busca Vetorial (FAISS) ➡️ Documentos Relevantes ➡️ Prompt Aumentado ➡️ Modelo Gerador (Flan-T5) ➡️ Resposta Final
```

## 📚 Dataset

O sistema foi treinado e indexado utilizando o dataset **[Mental Health FAQ](https://huggingface.co/datasets/tolu07/Mental_Health_FAQ)**, disponível no Hugging Face Hub. Este dataset contém uma coleção de perguntas e respostas comuns sobre diversos tópicos de saúde mental, servindo como uma base de conhecimento sólida e confiável.

## 🚀 Tecnologias Utilizadas

-   **Modelos de Linguagem:**
    -   `sentence-transformers/all-MiniLM-L6-v2`: Para a geração de embeddings de texto.
    -   `google/flan-t5-small`: Para a geração de respostas a partir do contexto.
-   **Busca Vetorial:**
    -   `faiss-cpu`: Para indexação e busca de similaridade em alta velocidade.
-   **Ecossistema Hugging Face:**
    -   `transformers`: Para carregar e utilizar os modelos de linguagem.
    -   `datasets`: Para carregar e manipular a base de conhecimento.
-   **Manipulação de Dados:**
    -   `pandas` e `numpy`.
-   **Ambiente de Execução:**
    -   Google Colab com `Python`.

## ⚙️ Como Executar o Projeto

Este projeto foi desenvolvido como um notebook do Google Colab, tornando sua replicação simples e direta.

### Pré-requisitos
1.  Uma conta Google para acessar o Colab.
2.  Credenciais da API do Kaggle (usuário e chave) salvas como *secrets* no Colab (`KAGGLE_USERNAME`, `KAGGLE_KEY`).
3.  Um token de acesso do Hugging Face Hub salvo como *secret* no Colab (`HUGGINGFACE_HUB_TOKEN`) caso deseje fazer upload de modelos.

### Passos para Execução
1.  **Clone o repositório:**
    ```bash
    git clone [https://github.com/David-Cunha/rag-qa-mental-health.git](https://github.com/David-Cunha/rag-qa-mental-health.git)
    ```
2.  **Abra no Google Colab:**
    - Faça o upload do arquivo `RAG.ipynb` para o seu Google Drive e abra-o com o Colab.
    - Ou, diretamente pelo GitHub, acessando o [Google Colab](https://colab.research.google.com) e selecionando `Arquivo > Abrir notebook > GitHub`, e então colando a URL do repositório.

3.  **Instale as dependências:**
    A primeira célula do notebook contém todos os comandos `!pip install` necessários.

4.  **Execute as células:**
    Execute as células em sequência para baixar o dataset, gerar os embeddings, criar o índice FAISS e interagir com o sistema.

## 📊 Exemplo de Interação

Veja um exemplo de como o sistema funciona na prática:

**🤔 Pergunta:**
`What is anxiety?`

**📚 Contexto Encontrado (recuperado pelo FAISS):**
> 1. What is anxiety? Anxiety is a feeling of unease, such as worry or fear, that can be mild or severe. Everyone has feelings of anxiety at some point in their life. For example, you may feel worried...
> 2. What is an anxiety disorder? An anxiety disorder is a type of mental health condition. If you have an anxiety disorder, you may respond to certain things and situations with fear and dread. You may...
> 3. What are the signs of an anxiety disorder? It's normal to feel anxious from time to time. But you may have an anxiety disorder if you often feel anxious and it impacts your daily life...

**🤖 Resposta Gerada (pelo Flan-T5 com base no contexto):**
> `Anxiety is a feeling of unease, such as worry or fear, that can be mild or severe.`

## 🌟 Próximos Passos e Contribuições

Este projeto serve como uma base sólida para a construção de sistemas de Q&A mais robustos. Melhorias futuras podem incluir:
-   **Fine-tuning** de um modelo LLM com dados específicos de saúde mental.
-   Implementação de uma **interface de usuário** (com Streamlit ou Gradio).
-   Expansão da base de conhecimento com mais documentos.
-   Avaliação do sistema com métricas de RAG como `faithfulness` e `answer relevancy`.

Contribuições e sugestões são bem-vindas! Sinta-se à vontade para abrir uma *issue* ou um *pull request*.

---
**Autor:** David Nascimento
