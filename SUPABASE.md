# Sincronização do app Treinos com o Supabase

O app guarda tudo no aparelho e, com a sincronização ligada, copia cada alteração para uma tabela no Supabase. A nuvem vira o backup automático, e qualquer aparelho com o mesmo login vê os mesmos dados.

Use um projeto **pessoal** do Supabase, separado dos projetos da AF.

## 1. Criar o projeto
1. Entre em supabase.com e crie um projeto novo (o plano grátis basta).
2. O plano grátis pausa projetos sem uso por cerca de uma semana. Usando o app com frequência, isso não acontece; se acontecer, é só reativar no painel.

## 2. Criar a tabela (SQL Editor → New query → colar e rodar)
```sql
create table if not exists public.treino_kv (
  user_id    uuid not null default auth.uid() references auth.users(id) on delete cascade,
  key        text not null,
  value      text,
  updated_at timestamptz not null default now(),
  synced_at  timestamptz not null default now(),
  primary key (user_id, key)
);
create index if not exists treino_kv_synced on public.treino_kv (user_id, synced_at);

alter table public.treino_kv enable row level security;
create policy "treino: ler o que é meu"      on public.treino_kv for select using (auth.uid() = user_id);
create policy "treino: gravar o que é meu"   on public.treino_kv for insert with check (auth.uid() = user_id);
create policy "treino: alterar o que é meu"  on public.treino_kv for update using (auth.uid() = user_id) with check (auth.uid() = user_id);
grant select, insert, update on public.treino_kv to authenticated;

-- vale a edição mais recente de cada item; synced_at marca quando chegou na nuvem
create or replace function public.treino_kv_touch() returns trigger language plpgsql as $$
begin
  if tg_op = 'UPDATE' and new.updated_at < old.updated_at then
    return old;
  end if;
  new.synced_at := clock_timestamp();
  return new;
end $$;
drop trigger if exists treino_kv_touch on public.treino_kv;
create trigger treino_kv_touch before insert or update on public.treino_kv
  for each row execute function public.treino_kv_touch();
```

## 3. Criar seu usuário
1. Authentication → Users → Add user → Create new user: seu e-mail e uma senha, com "Auto Confirm User" marcado.
2. Authentication → Sign In / Providers: desligue "Allow new users to sign up", para ninguém mais criar conta no seu projeto.

## 4. Pegar o endereço e a chave pública
Project Settings → API (ou "API Keys"): copie a **Project URL** e a chave **anon** (ou **publishable**). Essa chave é pública por natureza; quem protege os dados é o login e as regras da tabela.

## 5. Ligar no app
No app, aba Histórico → "Sincronização na nuvem": cole o endereço e a chave, digite o e-mail e a senha e toque em Conectar.
- O primeiro aparelho a conectar envia todo o histórico.
- Num aparelho novo, o que já está na nuvem prevalece, e o que só existia nele é enviado.
- A senha não fica salva no app, só a sessão.
