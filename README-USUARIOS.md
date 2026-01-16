# Criação Automática de Usuários de Teste

## Como Usar

### Método 1: Interface HTML (Mais Fácil)

1. Abra o arquivo `create-users.html` diretamente no seu navegador
2. Clique no botão "Criar 4 Usuários de Teste"
3. Aguarde a confirmação visual
4. Pronto!

### Método 2: Linha de Comando

```bash
curl -X POST https://zkyjjcbrfjnldejwnrkb.supabase.co/functions/v1/create-test-users \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6InpreWpqY2JyZmpubGRlanducmtiIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NjgwODE5MDksImV4cCI6MjA4MzY1NzkwOX0.CrlSRwQ9XFUik5T2N7OqzRrrmfZWzCuzM7ZpyMGKc00"
```

## Usuários Criados

O sistema cria automaticamente 4 usuários com diferentes níveis de acesso:

| Perfil | Email | Senha | Acesso |
|--------|-------|-------|--------|
| **Agente** | agente@crmagro.com | agente123 | Leads, Prospects, Clientes (próprios) |
| **Gerente** | gerente@crmagro.com | gerente123 | Visão da equipe + Financeiro |
| **Suporte** | suporte@crmagro.com | suporte123 | Acesso total + Gestão de usuários |
| **Financeiro** | financeiro@crmagro.com | financeiro123 | Clientes + Módulo Financeiro |

## Como Funciona

A Edge Function `create-test-users` utiliza a Admin API do Supabase para:

1. Criar os usuários no sistema de autenticação
2. Confirmar automaticamente os emails
3. Criar os perfis correspondentes na tabela `profiles`
4. Atribuir as permissões corretas baseadas no role

## Recursos

- ✅ Verifica se os usuários já existem antes de criar
- ✅ Cria automaticamente os perfis com roles corretos
- ✅ Confirma emails automaticamente (não precisa verificar inbox)
- ✅ Retorna um relatório detalhado da operação
- ✅ Seguro - usa as credenciais do Supabase automaticamente

## Troubleshooting

### "Usuário já existe"
- Tudo certo! O sistema detectou que o usuário já foi criado anteriormente
- Você pode fazer login normalmente com as credenciais

### Erro de conexão
- Verifique se está conectado à internet
- Confirme que o projeto Supabase está ativo

### Erro de autenticação
- Verifique se as credenciais do Supabase no `.env` estão corretas
- A Edge Function deve estar devidamente implantada no Supabase
