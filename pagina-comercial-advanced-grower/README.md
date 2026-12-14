# Advanced Grower Control — Página Comercial

Landing page comercial (site estático) da plataforma **Advanced Grower Control**.

É um pacote **100% estático**: HTML + CSS + JavaScript e imagens locais.
Não precisa de servidor, banco de dados nem build. Basta abrir ou hospedar.

---

## Como visualizar

1. Extraia o conteúdo do `.zip`.
2. Dê **duplo clique em `index.html`** (abre no navegador).
3. Ou, se preferir servir localmente:

```bash
# Python
python -m http.server 8000

# Node
npx serve .
```

Depois acesse `http://localhost:8000`.

---

## Estrutura do pacote

```
pagina-comercial-advanced-grower/
├── index.html                        # Página completa (HTML + CSS + JS embutidos)
├── README.md                         # Este arquivo
└── images/
    ├── logo-advanced-grower-control.webp
    └── screens/                      # 11 telas reais da plataforma
        ├── cultivo-madres.png
        ├── cultivo-indoor-vega.png
        ├── cultivo-indoor-flora.png
        ├── cultivo-outdoor.png
        ├── mineral.png
        ├── organico.png
        ├── deficiencias.png
        ├── analise-solo.png
        ├── calculadora-substrato.png
        └── meteorologia.png
```

---

## Seções da página

1. **Navbar** com logo + navegação por âncoras.
2. **Hero** — headline, benefícios e print real da plataforma.
3. **Faixa de números** (módulos, programas, fontes, semanas).
4. **Problema → Solução** (antes / com a plataforma).
5. **Como funciona** (3 passos).
6. **Módulos** — Agricultura (8 subseções), Calendário, Meteorologia, Portal.
7. **Orgânico** — KNF/JADAM, fermentados, insumos MAPA.
8. **Mineral em destaque** — calendário automático de fertilização.
9. **Galeria "Por dentro"** — 10 telas reais, com ampliação (lightbox).
10. **Diferenciais** — IA, calculadora, substratos, fisiologia, multiusuário, idiomas.
11. **Para quem** — produtores (B2C) e empresas/associações (B2B).
12. **Segurança & dados**.
13. **Planos** — Essencial, Profissional, Associação/Empresa.
14. **FAQ** — acordeão.
15. **CTA final + Rodapé**.

---

## Como hospedar

Qualquer serviço de hospedagem estática funciona. Exemplos:

- **Netlify / Vercel**: arraste a pasta no painel (deploy sem configuração).
- **GitHub Pages**: suba os arquivos no repositório e ative o Pages.
- **cPanel / hospedagem comum**: envie `index.html` + pasta `images/` para `public_html`.
- **Cloudflare Pages**: conecte o repositório ou faça upload direto.

---

## Personalização rápida

| O que mudar | Onde |
|---|---|
| Nome/contato de vendas | `index.html` → links `href="#contato"` e textos dos planos |
| Valores dos planos | `index.html` → seção `#planos` (hoje "Sob consulta") |
| Cores | `index.html` → bloco `:root` no `<style>` |
| Logo | substitua `images/logo-advanced-grower-control.webp` |
| Telas | substitua arquivos em `images/screens/` (mesmos nomes) |
| Textos | diretamente no `index.html` |

---

## Observações técnicas

- **Responsivo** (desktop, tablet e celular).
- Sem dependências externas (sem CDN, sem fontes externas) — funciona offline.
- Acessibilidade: navegação por teclado, `aria-label`, contraste e `prefers-reduced-motion`.
- Imagens dos prints são ilustrativas da plataforma.

---

© 2026 Advanced Grower Control. Todos os direitos reservados.
