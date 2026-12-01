# KND Estratégia (protótipo)

Plataforma KND de gestão estratégica: cadastro de clientes e planos, Canvas, SWOT pontuada (GUT),
Filosofia, Mapa BSC, Indicadores com FCA, Fechamento pela base de envio KND e Painel KND de benchmark.

## Publicar no GitHub Pages

1. No GitHub (conta `kndconsultoria-dot`), crie um repositório, por exemplo `knd-estrategia`.
2. Envie o arquivo `index.html` (e este `README.md`) para a raiz do repositório: **Add file → Upload files → Commit**.
3. Vá em **Settings → Pages**. Em *Build and deployment*, escolha **Deploy from a branch**, branch **main**, pasta **/ (root)** e clique em **Save**.
4. Em um ou dois minutos o endereço aparece no topo da página de Pages:
   `https://kndconsultoria-dot.github.io/knd-estrategia/`

## Levar os dados que você já cadastrou

Os dados ficam salvos no navegador, separados por endereço. Para trazer o que foi feito no link de teste:

1. No link de teste, entre como **Leandro Peguini** → **Usuários e dados** → **Copiar todos os dados**.
2. No endereço do GitHub, entre como **Leandro Peguini** → **Usuários e dados** → cole no campo **Importar** → **Importar dados colados**.

No GitHub também funciona **Baixar arquivo .json**. Guarde esse arquivo como backup e use-o para carregar os dados
no computador da apresentação.

## Servidor (Supabase)

Esta versão grava os dados no Supabase (projeto `knd-estrategia`). Antes do primeiro uso, rode `supabase_setup.sql`
no SQL Editor do projeto. A primeira conta criada na tela de login vira administrador KND; os demais entram como
gestor, e o administrador define papel e clientes em **Usuários e dados**.

A chave que está no `index.html` é a *publishable* (pública por natureza). Nunca coloque a *secret* no arquivo.

## Limitações desta versão

- Duas pessoas editando o mesmo cliente ao mesmo tempo: vale a última gravação.
- Projeto gratuito do Supabase pausa após 1 semana sem uso (o Supabase avisa por e-mail antes).
- Um repositório público deixa o **código** visível (não os dados). Pages em repositório privado pode exigir plano pago do GitHub.

A versão com servidor (login real, dados compartilhados, PDF/PPTX da RAR) entra quando o servidor for aberto.

## Usar no dia a dia

- **Fechamento (RAR):** suba a base de envio (abas Bancos, Resultado Caixa, Resultado Competência e Faturamento).
  O sistema reconhece as abas, cria os indicadores núcleo num clique e aplica o realizado (e o orçado como meta).
- **Painel KND** (só administrador): faturamento, resultado operacional, margens, caixa e BSC de todos os clientes
  com fechamento importado. "Ocultar nomes" troca os nomes por Cliente A, B, C para mostrar a terceiros.
