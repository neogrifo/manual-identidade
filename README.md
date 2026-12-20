# Manual de Identidade Visual · Neogrifo Studio

Página única com as regras visuais da Neogrifo: logo, respiro, usos proibidos, cores, tipografia, imagem, vídeo, aplicações, checklist e arquivos para download.

- **Uso:** interno. O link é aberto, mas a página não aparece no Google (`noindex` no `vercel.json`, no `public/_headers` e no `robots.txt`).
- **Publicação:** Cloudflare (hospedagem adotada pela Neogrifo em 20/12/2026) e Vercel, as duas ligadas a este repositório. Todo envio para a branch `main` atualiza os dois endereços sozinho em cerca de 1 minuto.
  - Cloudflare: https://neogrifo-marca.neogrifo.workers.dev (Worker `neogrifo-marca`, conta nogueirasnb@gmail.com).
  - Vercel: https://neogrifo-marca.vercel.app.
- **Documentos relacionados:** missão, visão e valores estão na "Plataforma de Marca - 12-2026 - Neogrifo" (Google Docs, pasta 03 Marketing da Agência). A concepção e as decisões deste manual estão no projeto "Neogrifo Studio - Planejamento" do Claude, documento "Manual de Identidade Visual - Concepção - 12-2026 - Neogrifo".

## Estrutura

| Caminho | O que é |
|---|---|
| `public/index.html` | A página inteira: textos, estilos (no `<style>`) e comportamentos (no `<script>` do fim). |
| `public/logos/` | 12 versões oficiais do logo em SVG e PNG: `neogrifo-{lateral,vertical,simbolo}-{preta,branca,azul,azul-claro}`. |
| `public/fonts/` | Michroma e Plus Jakarta Sans em woff2, hospedadas aqui para não depender do Google Fonts. |
| `vercel.json` | Configuração da Vercel: pasta publicada, bloqueio de indexação e cache. |
| `wrangler.jsonc` e `public/_headers` | Configuração da Cloudflare: pasta publicada, bloqueio de indexação e cache. |
| `robots.txt` | Bloqueio de indexação para buscadores. |

## Onde mudar cada coisa no `public/index.html`

| Quero mudar | Onde procurar |
|---|---|
| Uma cor da marca | `:root` no início do `<style>` (variáveis `--preto`, `--azul` etc.) e a lista `cores` no `<script>` (cartões da seção 04). |
| As combinações de contraste | A lista `combos` no `<script>`. A nota segue a fórmula de contraste da WCAG 2.1. |
| Um texto de qualquer seção | Busque o próprio texto. Cada seção começa com um comentário, como `<!-- CORES -->`. |
| Itens do checklist | Seção `<!-- CHECKLIST -->`, um `<label>` por item. |
| Padrão técnico ou guarda de material | Seção `<!-- VÍDEO -->`, cartões `.specs` e `.keep`. |
| Trocar um logo | Substitua o arquivo em `public/logos/` mantendo o mesmo nome. Gere o PNG a partir do SVG (altura de 600 px). |
| Itens do menu do topo | `<nav class="top">`. O `href` deve ser igual ao `id` da seção. |

## Como fazer uma mudança

Há três caminhos. Em todos, o que vale é o conteúdo da branch `main`: a Cloudflare e a Vercel publicam sozinhas o que estiver nela.

**1. Pelo Claude (recomendado):** abra uma conversa no projeto "Neogrifo Studio - Planejamento" e peça a mudança com suas palavras, por exemplo: "No manual de identidade, troque o texto X por Y". O Claude clona este repositório, altera, confere e envia para a `main`. Em cerca de 1 minuto os dois endereços estão atualizados, e o Claude confere a página publicada.

**2. Pelo Claude in Chrome (tarefas de painel):** para o que não está no código, como ligar um domínio próprio, trocar configurações da Cloudflare ou da Vercel, ou autorizar o GitHub, o Claude opera o painel no seu Chrome. Você só entra quando o site pede login, senha ou confirmação de identidade. O Claude também tem o conector da Cloudflare, que consulta e altera a conta diretamente, sempre com a sua aprovação para cada alteração.

**3. À mão, pelo GitHub:** abra `public/index.html` no github.com, clique no lápis (Edit), altere, escreva uma descrição curta da mudança e confirme em "Commit changes". Para trocar um logo, use "Add file > Upload files" dentro de `public/logos/` com o mesmo nome do arquivo.

**Onde o Claude busca as instruções:** este README (estrutura, onde mudar cada coisa e regras de conferência), o documento "Manual de Identidade Visual - Concepção - 12-2026 - Neogrifo" no projeto do Claude (decisões da marca) e a seção 9 do documento "Análise de Hospedagem e Infraestrutura Web - 12-2026 - Neogrifo" no Drive (histórico da hospedagem). Mudanças de regra entram primeiro nesses documentos e depois na página.

**Antes de enviar, confira:**
1. Não há travessões nem emojis no texto (padrão de escrita da Neogrifo).
2. A página abre no celular e no computador sem erro.
3. Os dois endereços mostram a mudança depois de 1 minuto.

**Para desfazer:** peça ao Claude para reverter o último envio (ele cria um novo envio que desfaz o anterior, e os dois endereços voltam juntos). Pelos painéis: na Cloudflare, abra o Worker `neogrifo-marca` em Workers & Pages, aba Deployments, e use "Rollback" na versão anterior; na Vercel, abra o projeto, vá em Deployments, escolha a versão anterior e use "Promote to Production". Reverter só em um painel deixa os endereços diferentes até o próximo envio. No GitHub, o histórico de commits mostra o que mudou em cada versão.

## Histórico

- dez/2026: primeira versão, construída sobre o Manual de Marca v2 (jul/2026) e atualizada para o logo de dez/2026.
- 20/12/2026: publicação também na Cloudflare, adotada como hospedagem da Neogrifo; instruções de atualização pelo Claude, pelo Claude in Chrome e pelo GitHub.
