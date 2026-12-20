# Manual de Identidade Visual · Neogrifo Studio

Página única com as regras visuais da Neogrifo: logo, respiro, usos proibidos, cores, tipografia, imagem, vídeo, aplicações, checklist e arquivos para download.

- **Uso:** interno. O link é aberto, mas a página não aparece no Google (`noindex` no `vercel.json`, no `public/_headers` e no `robots.txt`).
- **Publicação:** Vercel, ligada a este repositório. Todo envio para a branch `main` atualiza o site sozinho em cerca de 1 minuto.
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

**Pelo Claude (recomendado):** abra uma conversa no projeto da Neogrifo e peça, por exemplo: "No repositório neogrifo/manual-identidade, troque o texto X por Y e envie para a main". O Claude clona, altera, confere e envia. A Vercel publica sozinha.

**À mão, pelo GitHub:** abra `public/index.html` no github.com, clique no lápis (Edit), altere, escreva uma descrição curta da mudança e confirme em "Commit changes". Para trocar um logo, use "Add file > Upload files" dentro de `public/logos/` com o mesmo nome do arquivo.

**Antes de enviar, confira:**
1. Não há travessões nem emojis no texto (padrão de escrita da Neogrifo).
2. A página abre no celular e no computador sem erro.
3. O link do grupo da equipe continua funcionando depois de 1 minuto.

**Para desfazer:** na Vercel, abra o projeto, vá em Deployments, escolha a versão anterior e use "Promote to Production". No GitHub, o histórico de commits mostra o que mudou em cada versão.

## Histórico

- dez/2026: primeira versão, construída sobre o Manual de Marca v2 (jul/2026) e atualizada para o logo de dez/2026.
