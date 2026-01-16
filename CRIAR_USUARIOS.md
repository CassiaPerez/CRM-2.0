# Criar Usuários de Teste - CRM Agro

## ✨ Método AUTOMÁTICO (Recomendado)

### Opção 1: Usando o Arquivo HTML

1. Abra o arquivo `create-users.html` no seu navegador
2. Clique no botão "Criar 4 Usuários de Teste"
3. Aguarde a confirmação
4. Pronto! Todos os usuários foram criados automaticamente

### Opção 2: Chamando a Edge Function Diretamente

Execute no terminal ou em uma ferramenta como Postman/Insomnia:

```bash
curl -X POST \
  https://zkyjjcbrfjnldejwnrkb.supabase.co/functions/v1/create-test-users \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6InpreWpqY2JyZmpubGRlanducmtiIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NjgwODE5MDksImV4cCI6MjA4MzY1NzkwOX0.CrlSRwQ9XFUik5T2N7OqzRrrmfZWzCuzM7ZpyMGKc00" \
  -H "Content-Type: application/json"
```

---

## 📋 Método Manual (Alternativo)

### Passo 1: Criar Usuários na Autenticação

Acesse o Dashboard do Supabase: https://supabase.com/dashboard

1. Vá para **Authentication** > **Users** no menu lateral
2. Clique em **Add User** > **Create new user**
3. Crie os seguintes usuários:

#### Usuário 1 - Agente
- **Email**: `agente@crmagro.com`
- **Password**: `agente123`
- ✅ **Auto Confirm User** (marque esta opção)

#### Usuário 2 - Gerente
- **Email**: `gerente@crmagro.com`
- **Password**: `gerente123`
- ✅ **Auto Confirm User**

#### Usuário 3 - Suporte
- **Email**: `suporte@crmagro.com`
- **Password**: `suporte123`
- ✅ **Auto Confirm User**

#### Usuário 4 - Suporte Financeiro
- **Email**: `financeiro@crmagro.com`
- **Password**: `financeiro123`
- ✅ **Auto Confirm User**

### Passo 2: Criar Perfis com SQL Helper

Execute este SQL no **SQL Editor**:

```sql
DO $$
DECLARE
  v_agente_id uuid;
  v_gerente_id uuid;
  v_suporte_id uuid;
  v_financeiro_id uuid;
BEGIN
  SELECT id INTO v_agente_id FROM auth.users WHERE email = 'agente@crmagro.com';
  SELECT id INTO v_gerente_id FROM auth.users WHERE email = 'gerente@crmagro.com';
  SELECT id INTO v_suporte_id FROM auth.users WHERE email = 'suporte@crmagro.com';
  SELECT id INTO v_financeiro_id FROM auth.users WHERE email = 'financeiro@crmagro.com';

  INSERT INTO profiles (id, email, full_name, role, phone, active)
  VALUES (v_agente_id, 'agente@crmagro.com', 'João Silva (Agente)', 'agente', '(11) 98765-4321', true)
  ON CONFLICT (id) DO UPDATE SET full_name = EXCLUDED.full_name, role = EXCLUDED.role;

  INSERT INTO profiles (id, email, full_name, role, phone, active)
  VALUES (v_gerente_id, 'gerente@crmagro.com', 'Maria Santos (Gerente)', 'gerente', '(11) 98765-4322', true)
  ON CONFLICT (id) DO UPDATE SET full_name = EXCLUDED.full_name, role = EXCLUDED.role;

  INSERT INTO profiles (id, email, full_name, role, phone, active)
  VALUES (v_suporte_id, 'suporte@crmagro.com', 'Carlos Oliveira (Suporte)', 'suporte', '(11) 98765-4323', true)
  ON CONFLICT (id) DO UPDATE SET full_name = EXCLUDED.full_name, role = EXCLUDED.role;

  INSERT INTO profiles (id, email, full_name, role, phone, active)
  VALUES (v_financeiro_id, 'financeiro@crmagro.com', 'Ana Costa (Suporte Financeiro)', 'suporte_financeiro', '(11) 98765-4324', true)
  ON CONFLICT (id) DO UPDATE SET full_name = EXCLUDED.full_name, role = EXCLUDED.role;
END $$;
```

## Credenciais de Acesso

Após criar os usuários, você poderá fazer login com:

| Perfil | Email | Senha |
|--------|-------|-------|
| **Agente** | agente@crmagro.com | agente123 |
| **Gerente** | gerente@crmagro.com | gerente123 |
| **Suporte** | suporte@crmagro.com | suporte123 |
| **Financeiro** | financeiro@crmagro.com | financeiro123 |

## Permissões por Perfil

### Agente
- ✅ Dashboard
- ✅ Leads (próprios)
- ✅ Prospects (próprios)
- ✅ Clientes (próprios)
- ✅ Propriedades
- ✅ Agenda
- ✅ Interações
- ✅ Pipeline
- ❌ Financeiro
- ❌ Usuários

### Gerente
- ✅ Dashboard
- ✅ Leads (equipe)
- ✅ Prospects (equipe)
- ✅ Clientes (equipe)
- ✅ Propriedades
- ✅ Agenda (equipe)
- ✅ Interações (equipe)
- ✅ Pipeline (equipe)
- ✅ Financeiro
- ❌ Usuários

### Suporte
- ✅ Acesso Total a Todos os Módulos
- ✅ Gestão de Usuários
- ✅ Configurações do Sistema

### Suporte Financeiro
- ✅ Dashboard
- ✅ Clientes
- ✅ Financeiro
- ✅ Relatórios Financeiros
- ❌ Leads, Prospects, Propriedades
- ❌ Usuários

## Testando o Sistema

1. Acesse a aplicação em desenvolvimento: `npm run dev`
2. Faça login com qualquer uma das credenciais acima
3. Navegue pelos módulos disponíveis para o seu perfil
4. Teste a criação de leads, interações, etc.

## Observações

- As senhas são simples para facilitar os testes
- Em produção, use senhas fortes e unique por usuário
- Os usuários podem alterar suas senhas após o primeiro login
