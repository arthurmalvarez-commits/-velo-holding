# 📦 Como Instalar o Node.js no Mac

O Node.js é necessário para rodar o projeto. Siga estes passos simples:

## 🎯 Método 1: Usando o Site Oficial (Recomendado)

### Passo 1: Baixar o Node.js

1. Abra seu navegador (Safari, Chrome, etc.)
2. Acesse este site: **https://nodejs.org/**
3. Você verá dois botões grandes:
   - **LTS** (recomendado - versão estável)
   - **Current** (versão mais recente)
4. Clique no botão **LTS** (deixa o mouse em cima do botão grande verde/azul que diz "LTS")
5. O download começará automaticamente

### Passo 2: Instalar o Node.js

1. Abra a pasta **Downloads** (ou onde o arquivo foi baixado)
2. Procure por um arquivo chamado algo como: `node-v20.x.x.pkg`
3. Dê um duplo clique no arquivo `.pkg`
4. Siga as instruções do instalador:
   - Clique em **Continuar**
   - Clique em **Instalar**
   - Você pode precisar digitar sua senha do Mac
   - Aguarde a instalação terminar

### Passo 3: Verificar se Funcionou

1. Abra o **Terminal** (Command + Espaço, digite "Terminal")
2. Digite este comando e pressione Enter:
   ```bash
   node --version
   ```
3. Se aparecer algo como `v20.x.x`, está funcionando! ✅

4. Agora digite:
   ```bash
   npm --version
   ```
5. Se aparecer um número (como `10.x.x`), está tudo certo! ✅

---

## 🎯 Método 2: Usando Homebrew (Alternativa)

Se você já tem o Homebrew instalado, pode usar:

1. Abra o Terminal
2. Digite:
   ```bash
   brew install node
   ```
3. Aguarde a instalação

**Nota:** Se você não sabe o que é Homebrew, use o Método 1 que é mais simples!

---

## ✅ Depois de Instalar

Depois que o Node.js estiver instalado, volte para o terminal e execute:

```bash
cd ~/Desktop/projeto-velo-holding
npm install
npm run dev
```

---

## ❓ Problemas?

### "Ainda aparece 'command not found'"
- Feche e reabra o Terminal completamente
- Tente novamente: `node --version`

### "Preciso da minha senha?"
- Sim, é normal pedir senha do administrador para instalar programas

### "Não encontro o arquivo .pkg"
- Verifique a pasta Downloads
- Procure por arquivos que começam com "node"








