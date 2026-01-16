# 🚀 Início Rápido - CRM Agro

## ✅ Usuários de Teste CRIADOS!

Os 4 usuários de teste já foram criados com sucesso no sistema:

| Perfil | Email | Senha |
|--------|-------|-------|
| **Agente** | agente@crmagro.com | agente123 |
| **Gerente** | gerente@crmagro.com | gerente123 |
| **Suporte** | suporte@crmagro.com | suporte123 |
| **Financeiro** | financeiro@crmagro.com | financeiro123 |

## 🎯 Como Começar

### 1. Verificar os Usuários (Opcional)

Abra o arquivo `verify-users.html` no navegador para confirmar que todos os usuários foram criados corretamente.

### 2. Iniciar a Aplicação

O dev server já está rodando automaticamente. Acesse:
- **URL Local**: Verifique o terminal para o endereço (geralmente http://localhost:5173)

### 3. Fazer Login

Use qualquer uma das credenciais acima para testar diferentes níveis de acesso.

## 📋 Níveis de Acesso

### 🔵 Agente (agente@crmagro.com)
- Dashboard pessoal
- Leads próprios
- Prospects próprios
- Clientes próprios
- Propriedades
- Agenda pessoal
- Interações
- Pipeline

### 🟣 Gerente (gerente@crmagro.com)
- Tudo do Agente +
- Visão de toda a equipe
- Módulo Financeiro
- Relatórios gerenciais

### 🟢 Suporte (suporte@crmagro.com)
- Acesso total ao sistema
- Gestão de usuários
- Configurações
- Administração completa

### 🟠 Financeiro (financeiro@crmagro.com)
- Dashboard
- Clientes
- Módulo Financeiro completo
- Relatórios financeiros

## 🔄 Recriar Usuários

Se precisar recriar os usuários:

1. Abra `create-users.html` no navegador
2. Clique em "Criar 4 Usuários de Teste"
3. O sistema detectará usuários existentes automaticamente

## 📚 Documentação

- `CRIAR_USUARIOS.md` - Guia completo de criação de usuários
- `README-USUARIOS.md` - Documentação da Edge Function
- `verify-users.html` - Ferramenta de verificação

## 🛠️ Ferramentas Disponíveis

### create-users.html
Interface visual para criar os 4 usuários de teste automaticamente.

### verify-users.html
Verifica e lista todos os usuários de teste criados no sistema.

### Edge Function
URL: `https://zkyjjcbrfjnldejwnrkb.supabase.co/functions/v1/create-test-users`

Pode ser chamada via:
- Interface HTML (create-users.html)
- API REST (curl, Postman, etc)
- Código JavaScript/TypeScript

## ✨ Próximos Passos

1. Faça login com diferentes perfis para testar as permissões
2. Explore os módulos disponíveis
3. Crie alguns leads e prospects de teste
4. Teste o fluxo completo: Lead → Prospect → Cliente
5. Experimente o sistema de agenda e interações

## 🆘 Suporte

Se encontrar algum problema:

1. Verifique se os usuários foram criados: abra `verify-users.html`
2. Verifique a conexão com o Supabase
3. Confirme que as variáveis de ambiente estão corretas no `.env`
4. Veja os logs do navegador (F12) para mais detalhes

---

**Pronto para começar! 🎉**

Faça login com qualquer uma das credenciais acima e explore o CRM Agro.
