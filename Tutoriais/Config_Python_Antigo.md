
# Configurar um ambiente Python compatível com os notebooks

Os notebooks de LDA/MALLET deste projeto utilizam o wrapper legado `LdaMallet` do Gensim. Por isso, eles dependem de versões específicas de bibliotecas e de uma versão antiga do Python.

> **Por que Python 3.8?** Os notebooks especificam `gensim==3.8.3`, cuja API inclui `gensim.models.wrappers.LdaMallet`. Essa combinação legada é a razão para usar Python 3.8 nos notebooks de MALLET. Instalar somente uma versão recente do Python e atualizar o Gensim pode remover esse wrapper e quebrar os imports.
>
> O MALLET em si roda em Java. Python 3.8 é uma exigência de compatibilidade do ambiente Python desses notebooks, não do MALLET.

## 1. Instalar Python 3.8

Instale Python 3.8 para Windows pelo site oficial: [Python 3.8.10](https://www.python.org/downloads/release/python-3810/).

Durante a instalação, habilite o Python Launcher (`py`). Depois, abra um novo PowerShell e confira as versões disponíveis:

```powershell
py -0p
py -3.8 --version
```

O segundo comando deve informar Python 3.8.x. Se Python 3.8 não estiver listado, conclua a instalação ou corrija o caminho antes de continuar.

## 2. Criar um ambiente virtual para o projeto

No PowerShell, navegue até a pasta do projeto e crie um ambiente virtual isolado:

```powershell
cd "CAMINHO\PARA\ProjetoFinalRNAP_UnB2026"
py -3.8 -m venv .venv-mallet
```

Use o Python desse ambiente diretamente para instalar os pacotes, evitando instalar dependências no Python global:

```powershell
.\.venv-mallet\Scripts\python.exe -m pip install --upgrade pip setuptools wheel
```

A ativação do ambiente é opcional. Se preferir ativá-lo no PowerShell:

```powershell
.\.venv-mallet\Scripts\Activate.ps1
```

Se o Windows bloquear a ativação do script, continue usando o caminho direto `.\.venv-mallet\Scripts\python.exe` nos comandos.

## 3. Instalar as dependências usadas pelos notebooks

Os notebooks de MALLET incluem uma célula que instala versões compatíveis com Python 3.8. As versões principais indicadas nela são:

```powershell
.\.venv-mallet\Scripts\python.exe -m pip install `
  gensim==3.8.3 `
  smart_open==5.2.1 `
  numpy==1.23.5 `
  pandas==1.5.3 `
  scikit-learn==1.3.2 `
  matplotlib==3.7.3 `
  seaborn==0.12.2 `
  nltk==3.8.1 `
  datasets==2.14.7 `
  sentence-transformers==2.2.2 `
  accelerate==0.23.0 `
  einops==0.7.0 `
  huggingface_hub==0.19.4
```

Os notebooks também usam `transformers` e `torch`. Instale-os no mesmo ambiente, seguindo as células do notebook e as instruções oficiais do PyTorch para escolher a versão adequada à máquina:

```powershell
.\.venv-mallet\Scripts\python.exe -m pip install "transformers>=4.44.0"
```

A instalação de PyTorch varia conforme o uso de CPU ou GPU e a compatibilidade com os drivers CUDA. Consulte o seletor oficial do [PyTorch](https://pytorch.org/get-started/locally/) antes de instalar.

> Evite atualizar indiscriminadamente as dependências depois da instalação. O notebook pode exigir versões específicas; atualizações podem quebrar a compatibilidade do Gensim legado ou do Hugging Face Hub.

## 4. Registrar o ambiente como kernel do Jupyter

Instale o kernel no ambiente virtual:

```powershell
.\.venv-mallet\Scripts\python.exe -m pip install ipykernel
.\.venv-mallet\Scripts\python.exe -m ipykernel install --user `
  --name projeto-rnap-py38 `
  --display-name "Projeto RNAP - Python 3.8"
```

No VS Code:

1. Abra o notebook.
2. Clique em **Select Kernel**.
3. Escolha **Projeto RNAP - Python 3.8**.
4. Confirme a seleção antes de executar as células.

## 5. Verificar o kernel e o Gensim

Execute esta célula no notebook:

```python
import sys
import gensim

print("Python:", sys.version)
print("Executável:", sys.executable)
print("Gensim:", gensim.__version__)

from gensim.models.wrappers import LdaMallet
print("LdaMallet disponível")
```

Verifique que:

- a versão exibida é Python 3.8.x;
- o executável está dentro de `.venv-mallet`;
- o Gensim é 3.8.3;
- o import de `LdaMallet` funciona.

Se os valores não corresponderem, selecione novamente o kernel correto e reinicie o kernel.

## 6. Executar os notebooks

Depois de selecionar o kernel:

1. Configure o caminho do MALLET conforme [README_MALLET.md](./README_MALLET.md).
2. Execute o notebook de cima para baixo.
3. Se uma célula instalar ou atualizar pacotes, reinicie o kernel quando solicitado.
4. Selecione novamente o kernel **Projeto RNAP - Python 3.8** após reiniciar.

## Problemas comuns

- **`No module named gensim.models.wrappers`:** o kernel está usando uma versão incompatível do Gensim ou do Python.
- **O Python exibido não é 3.8:** selecione o kernel **Projeto RNAP - Python 3.8**.
- **O executável não está em `.venv-mallet`:** o notebook está usando outro ambiente.
- **Import de uma biblioteca falha depois de instalar dependências:** reinicie o kernel e confira as versões dentro do próprio notebook.
- **Erro de instalação de pacote:** confirme que os comandos usam `.\.venv-mallet\Scripts\python.exe` e não outro `pip`.