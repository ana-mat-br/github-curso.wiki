# 📂 Gerenciamento de Repositórios

O gerenciamento de repositórios é uma das habilidades mais importantes ao usar o GitHub. Nesta página, você aprenderá como criar, organizar e configurar seus repositórios de forma eficiente para melhor controle e colaboração.

---

## 🛠️ **Como Criar um Repositório**

### Pelo GitHub (Interface Web):
1. Acesse sua conta no [GitHub](https://github.com).
2. No canto superior direito, clique em **+** e selecione **New Repository**.
3. Preencha as informações:
   - Nome do repositório (ex.: `meu-projeto`).
   - Descrição (opcional).
   - Escolha entre **Público** ou **Privado**.
4. Adicione um arquivo `README.md` (opcional, mas recomendado).
5. Clique em **Create Repository**.

### Pela Linha de Comando (Git):
1. Navegue até a pasta do projeto no terminal.
2. Execute os comandos:
   ```bash
   git init
   git add .
   git commit -m "Primeiro commit"
   git branch -M main
   git remote add origin https://github.com/SEU_USUARIO/NOME_REPOSITORIO.git
   git push -u origin main