# Configuração de Secrets do Supabase

Este documento explica quais variáveis de ambiente (secrets) precisam ser configuradas nas Edge Functions do Supabase.

## ⚠️ IMPORTANTE: ERP_VENDEDOR_ID NÃO É MAIS NECESSÁRIO

O sistema **NÃO** requer mais a secret `ERP_VENDEDOR_ID` no Supabase. Os IDs de vendedor agora são gerenciados por usuário na tabela `user_vendedor_ids` do banco de dados.

## Secrets Necessárias

Configure as seguintes secrets nas Edge Functions do Supabase:

### 1. ERP_API_URL (Opcional)
- **Descrição**: URL base da API do ERP
- **Valor padrão**: `https://arabella-pulverable-davon.ngrok-free.dev/api/vendas_completo`
- **Quando configurar**: Apenas se a URL da API for diferente do padrão

### 2. ERP_API_KEY (Obrigatória)
- **Descrição**: Chave de autenticação para a API do ERP
- **Valor**: `a4d8c7f12e3b4c9a9f6e9e2a1b4d7c8f2a3e6d1f8b9c0a2e5f7a8d9c3e4b`
- **Quando configurar**: Sempre (obrigatória para autenticar na API do ERP)

### 3. ERP_INTERCOMPANY (Opcional)
- **Descrição**: Nome da intercompany para filtrar dados
- **Valor padrão**: `VENDAS`
- **Quando configurar**: Apenas se a intercompany for diferente de "VENDAS"

## Como Configurar as Secrets

As secrets do Supabase são configuradas automaticamente pela plataforma. Você não precisa fazer configuração manual.

## Gerenciamento de IDs de Vendedor

Os IDs de vendedor são gerenciados através da interface do sistema:

1. Acesse a página "Sincronização ERP"
2. Use o componente "Gerenciador de IDs de Vendedor"
3. Adicione os IDs de vendedor que deseja sincronizar
4. Marque os IDs como ativos/inativos conforme necessário

Cada usuário pode ter múltiplos IDs de vendedor associados, que são armazenados na tabela `user_vendedor_ids`.

## Variáveis de Ambiente do Frontend

O arquivo `.env` do frontend contém as seguintes variáveis:

```env
# Supabase (obrigatórias)
VITE_SUPABASE_URL=https://zkyjjcbrfjnldejwnrkb.supabase.co
VITE_SUPABASE_ANON_KEY=sua_anon_key_aqui

# ERP API Configuration (opcional - valores padrão existem)
VITE_ERP_API_URL=https://arabella-pulverable-davon.ngrok-free.dev/api/vendas_completo
VITE_ERP_API_KEY=a4d8c7f12e3b4c9a9f6e9e2a1b4d7c8f2a3e6d1f8b9c0a2e5f7a8d9c3e4b
VITE_ERP_INTERCOMPANY=VENDAS

# NÃO É MAIS NECESSÁRIO
# VITE_ERP_VENDEDOR_ID=11577  # ❌ Esta variável foi removida
```

## Migração de Sistemas Antigos

Se você estava usando `ERP_VENDEDOR_ID` anteriormente:

1. ✅ Remova a secret `ERP_VENDEDOR_ID` do Supabase
2. ✅ Configure os IDs de vendedor através da interface do sistema
3. ✅ Os IDs serão salvos na tabela `user_vendedor_ids`
4. ✅ O sistema usará automaticamente esses IDs nas requisições

## Troubleshooting

### Erro: "vendedorId é obrigatório"

Este erro ocorre quando você tenta sincronizar dados sem ter IDs de vendedor configurados. Para resolver:

1. Vá para a página "Sincronização ERP"
2. Use o botão "Adicionar ID" no gerenciador
3. Adicione pelo menos um ID de vendedor ativo
4. Tente a sincronização novamente

### Erro: "vendedorIds é obrigatório"

Este erro ocorre quando você tenta testar a API sem selecionar IDs. Para resolver:

1. Certifique-se de ter IDs ativos configurados
2. Selecione pelo menos um ID para o teste
3. Execute o teste novamente
