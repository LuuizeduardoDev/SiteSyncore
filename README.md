# ⚡ Syncore — Landing Page

> **Sincronia que constrói o futuro.**

---

## 📁 Estrutura do Projeto

```
syncore-landing/
│
├── index.html              → Página principal (HTML)
│
├── css/
│   └── style.css           → Visual completo (cores, layout, animações)
│
├── js/
│   └── main.js             → Interações e animações JavaScript
│
├── assets/
│   └── images/
│       ├── logo-vertical.png      → Logo com ícone em cima e texto embaixo
│       ├── logo-horizontal.png    → Logo com ícone e texto lado a lado
│       ├── logo-icone.png         → Somente o ícone (símbolo do infinito)
│       └── logo_page-*.png        → Todas as páginas da identidade visual
│
└── README.md               → Este arquivo de documentação
```

---

## 🚀 Como abrir no VS Code

1. Abra o **VS Code**
2. Clique em **File > Open Folder**
3. Selecione a pasta `syncore-landing`
4. Instale a extensão **Live Server** (se ainda não tiver)
5. Clique com o botão direito em `index.html` → **Open with Live Server**
6. A página abre no navegador automaticamente! ✅

---

## ✏️ O que você vai precisar editar

### 1. Número do WhatsApp (OBRIGATÓRIO)
Use `Ctrl+H` no VS Code para abrir "Localizar e substituir":
- **Localizar:** `5588999999999`
- **Substituir:** seu número (ex: `5586912345678`)
- Formato: `55` + DDD + número sem espaços ou traços

### 2. Textos principais (`index.html`)
Procure os comentários `📌 EDITE:` no arquivo para achar o que mudar:
- Título do hero (frase de impacto)
- Subtítulo (descrição dos serviços)
- Textos dos cards de serviços
- Números das estatísticas
- Métricas do painel de resultados

### 3. Cores (`css/style.css`)
No topo do arquivo, nas `:root { ... }`:
```css
--cyan: #00AEEF;   /* Azul ciano do ícone */
--blue: #1A56E8;   /* Azul royal do "core" */
```

---

## 🎨 Fontes usadas

| Fonte | Uso | Peso |
|-------|-----|------|
| **Syne** | Títulos e logo | 700, 800 |
| **DM Sans** | Corpo do texto | 300, 400, 500 |

Ambas são carregadas do Google Fonts (conexão à internet necessária).

---

## 📱 A página já é responsiva!

- ✅ Desktop (1920px → 1024px)
- ✅ Tablet (1024px → 768px)
- ✅ Mobile (768px → 320px)

---

## 🌐 Como publicar (hospedar gratuitamente)

### Opção 1 — Netlify (recomendado)
1. Crie uma conta em [netlify.com](https://netlify.com)
2. Arraste a pasta `syncore-landing` para o painel
3. Pronto! Você recebe um link como `syncore.netlify.app`
4. Depois conecte seu domínio personalizado (ex: `syncore.com.br`)

### Opção 2 — GitHub Pages
1. Crie uma conta no [github.com](https://github.com)
2. Crie um repositório público
3. Faça upload dos arquivos
4. Ative GitHub Pages nas configurações

---

## 🛠️ Extensões recomendadas para o VS Code

| Extensão | Para que serve |
|----------|---------------|
| **Live Server** | Ver a página ao vivo no navegador |
| **Prettier** | Formatar o código automaticamente |
| **Auto Rename Tag** | Renomeia tags HTML abertura/fechamento juntas |
| **CSS Peek** | Visualiza o CSS ao passar o mouse no HTML |
| **Color Highlight** | Mostra a cor ao lado do código hexadecimal |

---

## 📞 Suporte

Desenvolvido pela **Syncore** — Sincronia que constrói o futuro.
