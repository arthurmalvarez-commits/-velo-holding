# 🚀 Guia Passo a Passo - Velo Holding

## Pré-requisitos

Antes de começar, você precisa ter instalado no seu Mac:

1. **Node.js** (versão 18 ou superior)
   - Verifique se já está instalado: digite no terminal `node --version`
   - Se não tiver, baixe em: https://nodejs.org/

2. **npm** (vem junto com Node.js)
   - Verifique se já está instalado: digite no terminal `npm --version`

---

## 📝 Passo 1: Abrir o Terminal

1. Pressione `Command (⌘) + Espaço` para abrir o Spotlight
2. Digite "Terminal" e pressione Enter
3. O Terminal será aberto

---

## 📝 Passo 2: Navegar até a Pasta do Projeto

No terminal, digite os seguintes comandos:

```bash
cd ~/Desktop/projeto-velo-holding
```

Este comando leva você até a pasta do projeto.

**💡 Dica:** Se você não estiver no Desktop, use este comando:
```bash
cd /Users/arthur/Desktop/projeto-velo-holding
```

---

## 📝 Passo 3: Instalar as Dependências

Agora vamos instalar todas as bibliotecas necessárias para o projeto funcionar.

Digite este comando e pressione Enter:

```bash
npm install
```

**⏳ Isso pode levar alguns minutos.** O terminal mostrará várias linhas de instalação. Aguarde até que termine e você veja algo como "added X packages" ou "audited X packages".

**⚠️ Se aparecer algum erro:**
- Verifique se você tem Node.js instalado (`node --version`)
- Tente novamente: `npm install`

---

## 📝 Passo 4: Iniciar o Servidor de Desenvolvimento

Depois que a instalação terminar, digite:

```bash
npm run dev
```

**Você verá uma mensagem parecida com esta:**
```
  ▲ Next.js 14.0.4
  - Local:        https://veloholding.com.br
  - Ready in Xs
```

**🎉 Pronto!** O servidor está rodando!

---

## 📝 Passo 5: Abrir no Navegador

1. Abra seu navegador (Safari, Chrome, Firefox, etc.)
2. Digite na barra de endereços:
   ```
  https://veloholding.com.br
   ```
3. Pressione Enter

**Você verá a Landing Page do projeto!** 🎊

---

## 🎯 Navegando pelo Sistema

### Página Inicial (Landing Page)
- Mostra informações sobre a comissão de 10%
- Links para os dashboards

### Dashboard do Vendedor
- Acesse: https://veloholding.com.br/dashboard/vendedor
- Visualiza vendas, comissões e rendimento (0.03% ao dia)
- Gráficos interativos

### Dashboard do Administrador
- Acesse: https://veloholding.com.br/dashboard/admin
- Visualiza lucro da holding
- Estatísticas gerais

---

## ⏹️ Como Parar o Servidor

Para parar o servidor, volte ao Terminal e pressione:
```
Ctrl + C
```

---

## 🔄 Próximas Vezes

Da próxima vez que quiser rodar o projeto:

1. Abra o Terminal
2. Navegue até a pasta: `cd ~/Desktop/projeto-velo-holding`
3. Inicie o servidor: `npm run dev`
4. Abra no navegador: https://veloholding.com.br

**💡 Não precisa rodar `npm install` novamente, só quando adicionar novas dependências!**

---

## ❓ Problemas Comuns

### "command not found: npm" ou "npm: command not found"
- **Solução:** Você precisa instalar o Node.js primeiro!
- **📖 Leia o guia completo:** Abra o arquivo `INSTALAR-NODE.md` na pasta do projeto
- **Resumo rápido:** Acesse https://nodejs.org/ e baixe a versão LTS (botão grande), depois instale o arquivo .pkg

### "port 3000 already in use"
- **Solução:** Alguém já está usando a porta 3000. Pare o outro servidor ou aguarde alguns minutos.

### "Cannot find module"
- **Solução:** Rode `npm install` novamente na pasta do projeto.

### Página não carrega
- Verifique se o servidor está rodando (você deve ver "Ready" no terminal)
- Certifique-se de acessar https://veloholding.com.br

---

## 📞 Precisa de Ajuda?

Se encontrar algum problema que não está nesta lista, anote a mensagem de erro completa e peça ajuda informando o erro específico.

npm --version
