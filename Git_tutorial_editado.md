# 🧠 Tutorial Git Básico

## 🚀 Iniciar um Repositório

```bash
git init
```

## 👤 Configurar Usuário

```bash
git config --global user.name "Seu nome"
git config --global user.email "seu.email@exemplo.com"
```

## 📦 Adicionar Arquivos

```bash
git add .
```

## ✅ Criar o Primeiro Commit

```bash
git commit -m "Commit Inicial"
```

## 🌐 Conectar Repositório Remoto (Opcional)

```bash
git remote add origin https://github.com/seu-usuario/seu-repositorio.git
git push -u origin main
```

---

## 🌿 Branch (Ramificação)

Uma branch é uma linha independente de desenvolvimento. Permite trabalhar em novas funcionalidades sem afetar o código principal.

### Principais comandos:

```bash
git branch nome-da-branch             # Criar nova branch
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
git add .
git commit -m "Mensagem clara"
git pull origin main
git push origin main
```

---

## ⚠️ Erro: "non-fast-forward"

Esse erro ocorre quando o remoto tem commits que você não possui localmente.

### Solução:

```bash
git pull origin nome-do-branch
git push origin nome-do-branch
```

---

## 🔐 Uso do Repositório

```bash
git remote add origin https://github.com/seu-usuario/seu-repositorio.git
git push -u origin main
```

---

## 🔍 Verificações e Alterações de Remoto

```bash
git branch -vv                   # Verificar upstream da branch atual
git remote show origin          # Ver detalhes do repositório remoto
git rev-parse --abbrev-ref HEAD # Ver nome da branch atual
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