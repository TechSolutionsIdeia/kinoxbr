# Site KINOX — base proposta 02 (Cinema) · 20/07/2026

Site institucional multipágina da KINOX, construído sobre a **proposta 02 de hero (Cinema full-bleed)**.
Estático (HTML+CSS+JS puro), dark-first, mobile-first, marca aplicada a partir do `brand.json`.

> **Paleta:** vermelho fogo `#E31B23` (mesma decisão já aplicada na LP e nas propostas de hero).
> ⚠️ O `brand.json` e o manual da marca ainda registram o laranja `#F5410E`. Se o vermelho virar
> decisão oficial de marca, atualizar os dois + a logo PNG (que segue com chama laranja).

## Estrutura

```
site-kinox-20260717/
├── index.html        Home — hero Cinema + trust + problema/virada + linha + specs + CTA
├── a-linha.html      Catálogo completo (6 produtos com foto e CTA individual)
├── projetos.html     Galeria dos projetos reais + como funciona
├── contato.html      Canais + o que ter em mãos + FAQ
├── css/
│   ├── site.css      Design system compartilhado (tokens, componentes, breakpoints)
│   └── site.js       Menu mobile, header ao rolar, reveal on scroll
└── img/              Logo, marca e 7 fotos de projetos reais
```

**Um único CSS para o site todo.** Mexeu em `css/site.css`, mudou nas 4 páginas — é assim que o
site cresce sem virar 4 cópias divergentes.

## Componentes disponíveis no CSS

Já prontos para montar páginas novas sem escrever CSS:

| Componente | Classe | Onde já é usado |
|---|---|---|
| Hero cinema full-bleed | `.hero` + `.hero__bg` | index |
| Hero de página interna | `.phero` + `.crumbs` | a-linha, projetos, contato |
| Botões | `.btn--primary` `.btn--ghost` `.btn--lg` `.btn--block` | todas |
| Faixa de confiança | `.trust` | index |
| Cabeçalho de seção | `.shead` + `.eyebrow--line` | todas |
| Card de produto c/ foto | `.pcard` dentro de `.pgrid` | a-linha |
| Card bento (sem foto) | `.lcard` / `.lcard--feat` dentro de `.lgrid` | index |
| Números/specs | `.spec` dentro de `.specs` | index, a-linha |
| Passos numerados | `.step` dentro de `.sgrid` | projetos |
| Galeria masonry | `.gitem` / `.gitem--tall` dentro de `.gal` | projetos |
| FAQ acordeão | `<details>` dentro de `.faq__list` | contato |
| Lista de contato | `.contact__list` | contato |
| CTA final | `.final` | index, a-linha, projetos |
| Animação ao rolar | `.reveal` (qualquer bloco) | todas |

Espaçamento de seção: `.sec`, `.sec--surface` (fundo elevado), `.sec--fade` (degradê).

## Verificação feita

Medido no Chrome real (DOM, não só screenshot), viewport 375px:

- **0 overflow horizontal** nas 4 páginas (`scrollWidth === clientWidth === 375`)
- **0 imagens quebradas** em todas as páginas
- Menu mobile abre e fecha corretamente
- FAQ com 5 itens, borda e ícone +/− aplicados
- Título do hero em 35.2px no mobile (clamp funcionando), botões dentro da tela

Bugs encontrados e corrigidos durante a construção:
1. O bloco `@media(max-width:900px)` do hero Cinema não tinha sido portado — título estourava no mobile.
2. `.faq details` não casava com o HTML (container é `.faq__list`) — acordeão ficava sem estilo.
3. Regra `.pgrid` de 3 colunas era sobrescrita por ordem de origem — nunca aplicava.
4. `.reveal` escondia conteúdo mesmo sem JS — agora só esconde se a classe `js` estiver presente.
5. Logo é lockup quadrado 1254×1254; a 38px o lettering ficava ilegível → 54px na nav, 76px no rodapé.

> Nota: o Chrome **headless** renderiza errado em viewport mobile (corta o conteúdo). Os screenshots
> headless em 375px enganam — a validação real foi por medição de DOM no navegador. Para prova
> visual mobile, usar o `_wrap-mobile.html` da pasta da LP (iframe 390px) ou o navegador de verdade.

## Rodar localmente

```
py -m http.server 4250 --directory "C:/Users/tales/IDEIA ADS/MARCAS/KINOX/saidas/site-kinox-20260717"
```
Depois abrir `http://localhost:4250`. (Também está em `.claude/launch.json` como **kinox-site**.)

## ⚠️ Pendências antes de publicar

1. **Contatos são placeholder** — trocar nas 4 páginas:
   - WhatsApp `5544900000000` (aparece em ~10 links `wa.me` por página) → número real
   - Telefone exibido `(44) 9 0000-0000`
   - Instagram `@kinoxbrasa`
2. **Fotos de produto** — hoje o catálogo usa fotos de projetos instalados. Quando houver macro real
   de grelha/parrillera na brasa (ver `digital.estilo_fotografia` no brand.json), trocar nos `.pcard__img`.
   Duas fotos estão repetidas no catálogo (gira-grill aparece em Parrilleras e em Kits gira-grill).
3. **Sem preço** — todos os CTAs levam a orçamento aberto no WhatsApp.
4. **Sem prova social** — KINOX ainda não tem Perfil Google/avaliações. Quando tiver, incluir nota e
   depoimentos reais entre a galeria e o CTA. **Não inventar depoimento.**
5. **Textos do catálogo** são propostas de copy — validar as specs técnicas (inox 304, espessuras,
   o que realmente é feito sob medida) com o cliente antes de publicar.
6. **Favicon** usa `img/kinox-mark.png` (1254px) — gerar um `.ico`/PNG 32px de verdade para produção.

## Publicação

É HTML estático — roda em qualquer host:
- Netlify/Vercel: arrastar a pasta
- Hospedagem da Idéia: subir a pasta inteira mantendo a estrutura `css/` e `img/`

Para tráfego pago, divulgar com UTM:
`https://SEU-DOMINIO/?utm_source=instagram&utm_medium=cpc&utm_campaign=inox-churrasco`
