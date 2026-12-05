# Instalação do MALLET no Windows

Este tutorial explica como instalar o MALLET para executar os notebooks de modelagem de tópicos do projeto.

> **Importante:** o MALLET é executado em Java. A versão antiga do Python não é um requisito do MALLET em si; ela é necessária para compatibilidade com a versão legada do Gensim usada nos notebooks.

## 1. Instalar o Java

Instale um JDK compatível e confirme que o comando `java` está disponível no terminal:

```powershell
java -version
```

Se o comando não for reconhecido, configure o Java no `PATH` do Windows e abra um novo terminal.

## 2. Baixar e extrair o MALLET

1. Baixe o pacote **MALLET 2.1.1** no site oficial: [MALLET](https://mallet.cs.umass.edu/).
2. Extraia o conteúdo para um caminho simples, por exemplo:

   ```text
   C:\mallet-2.1.1
   ```

3. Confirme que este arquivo existe:

   ```text
   C:\mallet-2.1.1\bin\mallet.bat
   ```

Evite mover ou renomear a pasta depois de configurá-la nos notebooks. Se escolher outro caminho, atualize `MALLET_HOME` e `mallet_path` no notebook.

## 3. Configurar o caminho no notebook

Os notebooks que treinam LDA com MALLET configuram o caminho de forma semelhante a esta:

```python
import os

os.environ["MALLET_HOME"] = r"C:\mallet-2.1.1"
os.environ["MALLET_MEMORY"] = "4G"

mallet_path = os.path.join(
    os.environ["MALLET_HOME"],
    r"bin\mallet.bat"
)

if not os.path.exists(mallet_path):
    raise FileNotFoundError(
        f"MALLET não encontrado: {mallet_path}"
    )
```

Aumentar `MALLET_MEMORY` pode ajudar a evitar falta de memória durante o treinamento. Ajuste o valor de acordo com a memória disponível no computador.

## 4. Confirmar a integração com o Gensim

Os notebooks de tópicos importam o wrapper legado `LdaMallet`:

```python
from gensim.models.wrappers import LdaMallet
```

Se esse import falhar, verifique se o notebook está usando o ambiente Python configurado no tutorial [README_AMBIENTE_PYTHON.md](./README_AMBIENTE_PYTHON.md). A versão do MALLET e a versão do Python/Gensim são requisitos separados: o executável Java pode estar instalado corretamente mesmo quando o wrapper Python não está disponível.

## 5. Executar um notebook

1. Abra um notebook de `Analise_K_Topicos_SAE_Projeto`.
2. Selecione o kernel do ambiente configurado para o projeto.
3. Execute as células em ordem.
4. Confirme que a célula de configuração informa que `mallet.bat` existe.
5. Execute a célula de treinamento LDA.

Para conferir o número de tópicos configurado, procure por `NUM_TOPICS` no notebook. Há experimentos com 50, 100 e 200 tópicos.

## Problemas comuns

- **`mallet.bat` não encontrado:** confira o caminho e ajuste `MALLET_HOME`.
- **`java` não reconhecido:** instale/configure o JDK e reinicie o terminal ou o VS Code.
- **Erro ao importar `LdaMallet`:** selecione o kernel correto e confira a versão do Gensim.
- **Erro de memória:** reduza a carga do experimento ou ajuste `MALLET_MEMORY`, considerando a memória disponível.
- **Instalou pacotes, mas o notebook continua usando versões antigas:** reinicie o kernel e confirme que o kernel selecionado pertence ao ambiente esperado.
