# ProjetoFinalRNAP_UnB2026


Programa de Pós-Graduação em Informática — Universidade de Brasília (UnB)  
Aluno: **Rafael Berto Pereira**  
Disciplina: Redes Neurais e Aprendizado Profundo — 2026.2
Professor da Disciplina: Prof. Dr. Díbio Leandro Borges 

## Visão geral

O projeto investiga quais atributos explicam as preferências humanas utilizadas no alinhamento de modelos de linguagem. A análise combina:

- Modelagem de tópicos com **MALLET/LDA**;
- Representações semânticas de respostas;
- **Sparse Autoencoders (SAE)**;
- Regressão logística para classificação das preferências;
- Um modelo de linguagem para interpretar os conceitos aprendidos;
- Comparação do impacto de diferentes números de tópicos.

A pergunta central é:

> Em que medida a incorporação de análise de tópicos a representações de SAE aprimora a precisão preditiva e a explicabilidade dos modelos de preferência humana, e de que forma a granularidade dos tópicos impacta o desempenho em diferentes datasets de RLHF?

## Metodologia

O pipeline experimental utiliza os seguintes componentes:

1. Carrega dados de preferência da plataforma **WIMHF**.
2. Divide os dados em treino e validação por componentes conectados, evitando vazamento quando o mesmo prompt aparece em diferentes exemplos.
3. Extrai e compara respostas associadas às alternativas A e B.
4. Treina um modelo LDA utilizando o MALLET.
5. Representa os documentos pelas distribuições de tópicos.
6. Treina um SAE Top-K com 32 características latentes e esparsidade K = 4.
7. Prediz preferências humanas com regressão logística.
8. Interpreta as características relevantes usando o modelo Qwen.
9. Compara o desempenho obtido com 0, 50, 100 e 200 tópicos.

### A Importância do MALLET na Modelagem de Tópicos

 O MALLET (MAchine Learning for Language Toolkit) desempenha um papel estratégico e fundamental no pipeline experimental. Realiza inferência por Amostragem de Gibbs (Gibbs Sampling). Diferente das implementações convencionais de LDA baseadas em Variational Bayes (VB), o MALLET utiliza amostragem de Gibbs compilada em Java/C. Isso proporciona uma convergência significativamente mais estável, menor perplexidade e tópicos semanticamente mais coerentes em corpora extensos de preferências humanas (como o WIMHF).

## Estrutura do projeto

```text
ProjetoFinalRNAP_UnB2026/
├── Baseline/
│   ├── Simple_WIMHFv2_chatArena.ipynb
│   ├── Simple_WIMHFv2_comunnity_alignment.ipynb
│   └── Simple_WIMHFv2_reddit.ipynb
├── Analise_K_Topicos_SAE_Projeto/
│   ├── Topicos_fullprompt_WIMHF_chatArena_50T.ipynb
│   ├── Topicos_fullprompt_WIMHF_chatArena_100T.ipynb
│   ├── Topicos_fullprompt_WIMHF_chatArena_200T.ipynb
│   ├── Topicos_fullprompt_WIMHF_community_50T.ipynb
│   ├── Topicos_fullprompt_WIMHF_community_100T.ipynb
│   ├── Topicos_fullprompt_WIMHF_community_200T.ipynb
│   ├── Topicos_fullprompt_WIMHF_reddit_50T.ipynb
│   ├── Topicos_fullprompt_WIMHF_reddit_100T.ipynb
│   └── Topicos_fullprompt_WIMHF_reddit_200T.ipynb
└── graph-generator.ipynb
```

## Conjuntos de dados

Os experimentos usam os seguintes dados do WIMHF:

- **Chat Arena**
- **Community Alignment**
- **Reddit**

Os arquivos são obtidos diretamente do Hugging Face:

```text
hf://datasets/rmovva/wimhf-data/data/chatbot_arena.json
hf://datasets/rmovva/wimhf-data/data/community_alignment.json
hf://datasets/rmovva/wimhf-data/data/reddit.json
```

## Experimentos

Os notebooks de linha de base implementam uma versão simplificada da metodologia WIMHF com SAE e texto natural para interpretar as características aprendidas.

Os notebooks do diretório `Analise_K_Topicos_SAE_Projeto` adicionam modelos LDA/MALLET com:

- 50 tópicos;
- 100 tópicos;
- 200 tópicos.

O notebook `graph-generator.ipynb` gera gráficos comparando o número de tópicos com:

- AUC do SAE;
- Acurácia de classificação.

## Requisitos

Os notebooks foram preparados para execução no Windows com:

- Python 3.8;
- Jupyter Notebook ou JupyterLab;
- Java;
- MALLET 2.1.1;
- Acesso à internet para download dos modelos e conjuntos de dados;
- Acesso à memória suficiente para modelos e embeddings;
- GPU recomendada para execução do modelo de linguagem.

O MALLET esperado pelos notebooks pode estar localizado em:

```text
C:\mallet-2.1.1\bin\mallet.bat
```

Principais dependências:

```text
gensim==3.8.3
numpy==1.23.5
pandas==1.5.3
scikit-learn==1.3.2
matplotlib==3.7.3
seaborn==0.12.2
nltk==3.8.1
datasets==2.14.7
sentence-transformers
transformers>=4.44.0
torch
accelerate
einops
huggingface_hub
``>

Os notebooks incluem células de instalação automática das dependências. Como algumas versões entram em conflito, pode ser necessário reiniciar o kernel após instalar os pacotes.

## Execução

1. Clone ou baixe o repositório.
2. Instale o MALLET e confirme o caminho do executável.
3. Abra o notebook correspondente ao conjunto de dados desejado.
4. Execute as células de instalação e reinicie o kernel quando solicitado.
5. Execute o notebook em ordem.
6. Utilize `graph-generator.ipynb` para comparar os resultados consolidados.

Exemplo de configuração do modelo LDA:

```python
NUM_TOPICS = 100
```

Exemplo de configuração do SAE:

```python
M = 32  # Número de características latentes
K = 4   # Número máximo de características ativadas
```

## Tecnologias utilizadas

- **MALLET/LDA:** descoberta de tópicos;
- **Nomic Embed Text v1.5:** embedding das respostas;
- **Sparse Autoencoder:** aprendizagem de características esparsas;
- **Matryoshka Loss:** treinamento em diferentes níveis de capacidade;
- **Regressão logística:** avaliação das preferências humanas;
- **Qwen 2.5-1.5B-Instruct:** geração de descrições interpretáveis;
- **Scikit-learn, PyTorch e Sentence Transformers:** infraestrutura de aprendizado;
- **Matplotlib e Seaborn:** visualização dos experimentos.

## Resultados esperados

Os resultados permitem avaliar:

- se características temáticas tornam as explicações de preferências mais interpretáveis;
- a influência do número de tópicos na AUC e na acurácia;
- quais conceitos os SAEs associam à premiação de uma resposta;
- a consistência dos padrões entre conjuntos de dados distintos;
- possíveis diferenças entre abordagens baseadas em embeddings e tópicos.

## Referências

Movva, R.; Milli, S.; Min, S.; and Pierson, E. **What’s In My Human Feedback? Learning Interpretable Descriptions of Preference Data.** ICLR, 2026.

Zhang, J. et al. **Data Selection for LLM Alignment Using Fine-Grained Preferences.** ICLR, 2026.

Li, D.; Chen, C.; and Wu, C. **Preference Leakage: A Contamination Problem in LLM-as-a-judge.** arXiv:2502.01534, 2025.

Qin, J.; Chen, C.; and Wu, C. **A LLM-Refined Dynamic Topic Clustering Framework for Business Forecasts with Large Corpora.** ICLR, 2026.


