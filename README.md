# Velo Holding - Sistema de Gestão

Sistema de gestão desenvolvido com Next.js, Tailwind CSS e Lucide React para gerenciar vendas, comissões e lucros da Velo Holding.

## Funcionalidades

- **Landing Page**: Página inicial profissional explicando a comissão de 10%
- **Dashboard do Vendedor**: Visualização de vendas, comissões e rendimento (0.03% ao dia)
- **Dashboard do Administrador**: Visualização do lucro da holding e estatísticas gerais

## Tecnologias

- Next.js 14
- React 18
- TypeScript
- Tailwind CSS
- Lucide React (ícones)
- Recharts (gráficos)

## Instalação e Execução

### Passo 1: Instalar as dependências

```bash
npm install
```

### Passo 2: Executar o projeto em modo de desenvolvimento

```bash
npm run dev
```

### Passo 3: Acessar o projeto

Abra o navegador e acesse: [https://veloholding.com.br](https://veloholding.com.br)

## Estrutura do Projeto

```
projeto-velo-holding/
├── app/
│   ├── dashboard/
│   │   ├── admin/
│   │   │   └── page.tsx        # Dashboard do Administrador
│   │   └── vendedor/
│   │       └── page.tsx        # Dashboard do Vendedor
│   ├── globals.css             # Estilos globais
│   ├── layout.tsx              # Layout principal
│   └── page.tsx                # Landing Page
├── components/
│   ├── SalesChart.tsx          # Componente de gráfico de vendas
│   └── ProfitChart.tsx         # Componente de gráfico de lucro
└── package.json
```

## Scripts Disponíveis

- `npm run dev` - Inicia o servidor de desenvolvimento
- `npm run build` - Gera a build de produção
- `npm run start` - Inicia o servidor de produção
- `npm run lint` - Executa o linter








