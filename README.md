# Editor-de-Texto-9000
Um editor de texto leve desenvolvido em Python e Tkinter que utiliza uma Pilha com Lista Encadeada implementada do zero ('push' / 'pop') para gerenciar o histórico de edições e um modelo local via Ollama para resumir o que mudou toda vez que você pressiona -CTRL + Z-.

---

## Pré-requisitos:

1. **Python 3.8+** instalado no computador.
   * *Usuários Linux:* Caso o Tkinter não venha instalado por padrão, instale-o com:
     ```bash
     sudo apt-get install python3-tk
     ```
2. **Ollama** instalado e em execução em segundo plano.
   * Baixe em [ollama.com](https://ollama.com).

---

## Instalação e Configuração:

1. **Baixe o modelo de IA** no terminal (o modelo padrão configurado no código é o `llama3.2`):
   ```bash
   ollama pull llama3.2
   ```

2. **Instale a biblioteca Python do Ollama:**
   ```bash
   pip install ollama
   ```

---

## Como Executar:

1. Certifique-se de que o **Ollama** está aberto e rodando no seu computador.
2. Abra o terminal (ou Prompt de Comando) e acesse a pasta onde o arquivo `text_editor.py` foi salvo:
   ```bash
   cd caminho/para/sua/pasta
   ```
3. Execute o programa:
   * **Windows:**
     ```bash
     python text_editor.py
     ```
   * **macOS / Linux:**
     ```bash
     python3 text_editor.py
     ```

---

## Como Usar:

* **Digite normalmente** no painel superior do editor.
* **Pressione `Ctrl + Z`** para desfazer a última alteração — o painel inferior exibirá automaticamente um resumo em uma frase explicando o que mudou no documento.
* **Pressione `Ctrl + Y`** para refazer uma ação desfeita.
* Utilize o menu **Arquivo** (`Novo`, `Abrir`, `Salvar`, `Sair`) para gerenciar seus arquivos `.txt`.
