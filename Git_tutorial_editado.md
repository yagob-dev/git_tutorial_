# 🧠 Tutorial Git Básico

## 🚀 Iniciar um Repositório

```bash
git init      # Inicia um novo repositório Git na pasta atual.
```

## 👤 Configurar Usuário

```bash
git config --global user.name "Seu nome"                # Define o nome que aparecerá nos seus commits

git config --global user.email "seu.email@exemplo.com"  # Define o e-mail que será associado aos seus commits
```

## 📦 Adicionar Arquivos

```bash
git add .    # Adiciona TODOS os arquivos modificados e novos à área de preparação.
```

## ✅ Criar o Primeiro Commit

```bash
git commit -m "Sua mensagem de commit aqui"    # Salva as alterações que estão na área de preparação com uma mensagem descritiva.
```

## 🌐 Conectar Repositório Remoto (Opcional)

```bash
git remote add origin https://github.com/seu-usuario/seu-repositorio.git   # Conecta seu repositório local a um repositório remoto (geralmente chamado de "origin").
git push -u origin main                                  # Define a branch remota como o destino padrão para a sua branch atual (necessário apenas na primeira vez).

```

---

## 🌿 Branch (Ramificação)

Uma branch é uma linha independente de desenvolvimento. Permite trabalhar em novas funcionalidades sem afetar o código principal.

### Principais comandos:

```bash
git branch nome-da-branch            # Criar nova branch
git checkout nome-da-branch          # Mudar para branch existente
git switch nome-da-branch            # Alternativa ao checkout
git checkout -b nome-da-branch       # Criar e mudar para nova branch
git branch                           # Listar todas as branches
git merge nome-da-branch             # Mesclar branch à atual
```

---

## 📌 Commit

Um commit registra modificações feitas nos arquivos e cria um ponto na história do projeto.

### Comandos úteis:

```bash
git commit -m "Descrição das alterações"   # Criar commit
git status                                 # Ver status das alterações
git add nomedoarquivo.html                 # Adicionar arquivo específico
git log                                    # Histórico completo
git log --oneline                          # Histórico resumido
git diff                                   # Ver diferenças
git restore                                # Restaurar alterações não salvas
git commit --amend                         # Alterar último commit
git reset --soft HEAD~1                    # Desfazer último commit (mantendo alterações)
git reset --hard HEAD~1                    # Desfazer commit e alterações
git commit --amend -m "nova mensagem"      # Editar nome do último commit
```

---

## 📤 Enviar Commit para o Remoto

```bash
git push origin nome-da-branch         # Enviar commits
git push -u origin nome-do-branch      # Definir upstream (primeira vez)
git push --force                       # Enviar forçadamente
git push --force-with-lease            # Alternativa mais segura
```

### Verificações antes de enviar:

```bash
git remote -v           # Lista repositórios remotos
git status              # Mostra se seu branch está à frente do remoto
git log --oneline       # Confirma quais commits serão enviados
```

---

## 🔁 Fluxo Completo Típico

```bash
git add .                         # 1. Adiciona suas alterações para a área de preparação.
git commit -m "Mensagem clara"    # 2. Salva as alterações com uma mensagem clara.
git pull origin main              # 3. Baixa as atualizações do remoto para evitar conflitos.
git push origin main              # 4. Envia seus commits para o repositório remoto.
```

---

## ⚠️ Erro: "non-fast-forward"

Esse erro ocorre quando o remoto tem commits que você não possui localmente.

### Solução:

```bash
git pull origin nome-do-branch   # 1. Baixe e mescle as alterações remotas.
git push origin nome-do-branch   # 2. Agora que você está atualizado, envie suas alterações.

```

---

## 🔐 Uso do Repositório

```bash
git remote add origin https://github.com/seu-usuario/seu-repositorio.git   # Conecta seu repositório local a um repositório remoto (geralmente chamado de "origin").
git push -u origin main                                  # Define a branch remota como o destino padrão para a sua branch atual (necessário apenas na primeira vez).  
```

---

## 🔍 Verificações e Alterações de Remoto

```bash
git branch -vv                    # Verificar upstream da branch atual
git remote show origin            # Ver detalhes do repositório remoto
git rev-parse --abbrev-ref HEAD   # Ver nome da branch atual
```

### Remover ou alterar remoto:

```bash
git branch --unset-upstream                     # Remover upstream
git remote remove origin                        # Remover completamente
git remote rename origin antigo-origin          # Renomear remoto
git remote add origin https://github.com/usuario/novo-repositorio.git
git push -u origin main                         # Definir novo upstream
git remote -v                                   # Verificar alterações
```