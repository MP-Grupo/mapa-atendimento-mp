# Ficha S1 · Sala de reunião: fechar a porta aberta (para aprovar no domingo, 30/11)

**Problema (confirmado em 28/11, só leitura):** a função `_sala_codigo_ok` do banco responde `true` para qualquer código. Resultado: qualquer pessoa com a chave pública do site (que está no `config.js`, por natureza pública) consegue **listar**, **criar** e **apagar** reservas da sala, sem login e sem o código do escritório. O `sala.html` ainda usa o código "livre" quando ninguém digitou nenhum, e funciona.

O que **não** vaza: cliente, pasta e link das reservas (a listagem pública já devolve esses campos em branco) e as funções internas (`sala_listar_interno`, `sala_editar`, `sala_codigo_interno`), que exigem login da equipe.

## O que muda (só banco, 3 funções; nenhuma tabela, nenhum dado)

1. `_sala_codigo_ok` passa a comparar com o código guardado em `sala_config` (tabela que já existe, 1 linha, coluna `codigo`; hoje tem um código preenchido).
2. `sala_cancelar` passa a exigir **login da equipe ou o código certo**. Hoje aceita qualquer coisa.
3. `sala_reservar` e `sala_listar` já chamam `_sala_codigo_ok`; passam a funcionar de verdade com a mudança 1. Sem mexer nelas.
4. Trocar o código em `sala_config` (o Gabriel escolhe; sem nome do escritório, 6 a 10 letras e números) e avisar Rafa e Lys do novo código. Quem já tinha o código antigo salvo no celular vai ver a tela "Código do escritório" uma vez e digitar o novo.

O `sala.html` **não precisa mudar**: quando o código está errado, ele já apaga o salvo e mostra a tela para digitar (`codigo_invalido`). Só o cancelamento mostra "Não consegui cancelar." para quem estiver sem código, que é o comportamento certo.

## SQL (o Gabriel roda no SQL Editor do Supabase, projeto eawyjhuwcxwcmqjspvrr, depois do "aprovado")

```sql
-- 1. O código passa a valer de verdade (comparação sem diferença de maiúsculas e sem espaços nas pontas).
create or replace function public._sala_codigo_ok(p_codigo text)
returns boolean
language sql stable security definer
set search_path to 'public'
as $$
  select exists (
    select 1 from public.sala_config c
    where c.id = 1
      and coalesce(c.codigo,'') <> ''
      and lower(trim(c.codigo)) = lower(trim(coalesce(p_codigo,'')))
  )
$$;

-- 2. Cancelar só com login da equipe ou com o código certo.
create or replace function public.sala_cancelar(p_codigo text, p_id uuid)
returns jsonb
language plpgsql security definer
set search_path to 'public'
as $$
begin
  if coalesce(public.meu_papel(),'') not in ('master','socio','equipe')
     and not public._sala_codigo_ok(p_codigo) then
    return jsonb_build_object('erro','Código do escritório inválido.');
  end if;
  delete from public.sala_reservas where id = p_id;
  return jsonb_build_object('ok', true);
end $$;

-- 3. Código novo (trocar NOVO-CODIGO antes de rodar; sem aspas a mais).
update public.sala_config set codigo = 'NOVO-CODIGO' where id = 1;
```

## Conferência depois de rodar (eu faço, só leitura)

- `select public._sala_codigo_ok('qualquer')` deve dar `false`; com o código novo, `true`.
- Pelo site público (`sala.html`), sem código: a tela "Código do escritório" aparece; com o código novo: lista normal.
- Pelo Mapa logado: Sala de reunião continua igual (usa `sala_listar_interno`).

## Desfazer em 1 passo

Rodar de novo a versão antiga das duas funções (guardada aqui para o caso de precisar):

```sql
create or replace function public._sala_codigo_ok(p_codigo text) returns boolean
language sql stable security definer set search_path to 'public' as $$ select true $$;
```

e, para `sala_cancelar`, a versão sem a checagem de login (só `if not public._sala_codigo_ok(p_codigo) then …`). O código em `sala_config` volta com um `update` para o valor antigo (anotar antes de trocar).

## Aviso para Rafa e Lys (1 linha, o Gabriel manda)

"Pessoal, a agenda da sala ganhou um código novo: NOVO-CODIGO. Na primeira vez que abrir, ela pede o código; depois fica salvo."
