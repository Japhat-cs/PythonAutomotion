# PythonAutomotion 🤖🐍
## Automação de Tarefas e Processamento de Dados

Este projeto foi desenvolvido para automatizar processos de entrada de dados e interação com interfaces de utilizador, utilizando scripts em **Python**.

### 📋 Funcionalidades
- **Automação de Interface (Bot)**: Interação automática com sistemas para cadastro ou manipulação de informações.
- **Processamento de CSV**: Leitura e tratamento de dados de produtos para integração em massa.
- **Mapeamento de Coordenadas**: Ferramenta auxiliar para identificar posições no ecrã para cliques precisos.

### 🛠️ Tecnologias Utilizadas
- **Python 3.x**: Linguagem principal.
- **PyAutoGUI**: Biblioteca para automação de mouse e teclado.
- **Pandas**: Para a leitura e manipulação do arquivo `produtos.csv`.

### 📂 Estrutura de Arquivos
- `autobot.py`: O script principal que executa a lógica de automação.
- `pegar_posicao.py`: Script utilitário para capturar as coordenadas (X, Y) do ecrã.
- `produtos.csv`: Base de dados utilizada nos testes de automação.

### ⚙️ Como Utilizar
1. **Instale as dependências:**
   ```bash
   pip install pyautogui pandas
   ```
2. **Configure as posições:**
   Execute o `pegar_posicao.py` para mapear os campos do sistema que deseja automatizar.
3. **Execute o bot:**
   ```bash
   python autobot.py
   ```

### 🧠 Competências de ADS Exercitadas
- **Automação de Processos**: Redução de erros humanos e aumento de produtividade.
- **Lógica de Programação**: Controlo de fluxo e temporização entre ações de interface.
- **Tratamento de Dados**: Integração entre ficheiros estruturados (CSV) e sistemas externos.

---
Desenvolvido por Bruno Andrade | ADS 2024
