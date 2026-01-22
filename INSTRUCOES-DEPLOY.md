# Instruções de Deploy - Velo Holding

## Variáveis de Ambiente (Produção)

Defina a variável abaixo no provedor de deploy (ex: Vercel):

```
NEXT_PUBLIC_SITE_URL=https://veloholding.com.br
```

## Vercel

1. Acesse **Project Settings → Environment Variables**
2. Adicione a variável acima
3. Salve e faça **Redeploy**

## Local (opcional)

Crie um arquivo `.env.local` com:

```
NEXT_PUBLIC_SITE_URL=https://veloholding.com.br
```
