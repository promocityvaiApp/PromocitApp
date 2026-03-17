# Promocitapp - Landing Page

Landing page persuasiva e responsiva para o aplicativo Promocitapp, focada em gerar leads e conversões no WhatsApp.

## 📁 Estrutura de Arquivos

```
promocitapp/
├── index.html      # Página principal
├── style.css       # Estilos responsivos
├── script.js       # Interações e formulário
├── logo.png        # Logo do Promocitapp
└── README.md       # Este arquivo
```

## 🚀 Como Publicar Online

### Opção 1: Netlify (Recomendado - Grátis)

1. Acesse [netlify.com](https://netlify.com) e crie uma conta gratuita
2. Na dashboard, clique em **"Add new site"** → **"Deploy manually"**
3. Arraste e solte a pasta `promocitapp` inteira
4. Pronto! Seu site estará online em segundos
5. O Netlify vai gerar um link tipo: `https://promocitapp-abc123.netlify.app`
6. (Opcional) Configure um domínio personalizado em **Domain settings**

### Opção 2: Vercel (Grátis)

1. Acesse [vercel.com](https://vercel.com) e faça login com GitHub
2. Clique em **"Add New..."** → **"Project"**
3. Escolha **"Import Git Repository"** ou use **"Upload"**
4. Faça upload da pasta `promocitapp`
5. Clique em **"Deploy"**
6. Seu site estará online em: `https://promocitapp.vercel.app`

### Opção 3: GitHub Pages (Grátis)

1. Crie um repositório no GitHub
2. Faça upload dos arquivos para o repositório
3. Vá em **Settings** → **Pages**
4. Em "Source", selecione **"Deploy from a branch"**
5. Selecione a branch **main** e pasta **/(root)**
6. Clique em **Save**
7. Seu site estará em: `https://seuusername.github.io/promocitapp`

### Opção 4: Hospedagem Compartilhada (cPanel)

1. Compacte todos os arquivos em um `.zip`
2. Acesse o cPanel da sua hospedagem
3. Vá em **File Manager** → **public_html**
4. Faça upload do arquivo `.zip` e extraia
5. Seu site estará no seu domínio principal

## 📱 Funcionalidades

### Botões de Conversão
Todos os botões levam para o WhatsApp com mensagens pré-definidas:

| Botão | Mensagem |
|-------|----------|
| Quero divulgar meu produto | "Olá, quero divulgar meu produto no Promocitapp..." |
| Quero ser entregador | "Olá, quero me cadastrar como entregador no Promocitapp..." |
| Quero acessar promoções | "Olá, quero ver as promoções disponíveis no Promocitapp." |

### Formulário de Contato
- Validação de campos
- Máscara automática para WhatsApp: `(42) 99999-9999`
- Envio direto para WhatsApp com todas as informações

### Design Responsivo
- **Mobile-first**: Otimizado para celulares
- **Tablet**: Adaptação para telas médias
- **Desktop**: Layout expandido

### Recursos Visuais
- Animações suaves de entrada
- Efeitos hover nos botões
- Scroll indicator no hero
- Botão flutuante do WhatsApp
- Scroll animations nas seções

## 🎨 Cores Utilizadas

| Cor | Hex | Uso |
|-----|-----|-----|
| Azul Principal | `#2563eb` | Botões, links, destaques |
| Azul Claro | `#3b82f6` | Gradientes, hover |
| Azul Escuro | `#1d4ed8` | Hover de botões |
| Ciano | `#06b6d4` | Gradientes secundários |
| WhatsApp | `#25d366` | Botão flutuante |
| Cinza 900 | `#0f172a` | Textos principais |
| Cinza 500 | `#64748b` | Textos secundários |

## 🔧 Personalização

### Alterar Número do WhatsApp
Edite o arquivo `index.html` e substitua `5542999067042` pelo novo número em todos os links `wa.me`.

### Alterar Cores
Edite as variáveis CSS no início do arquivo `style.css`:

```css
:root {
    --primary: #2563eb;      /* Cor principal */
    --primary-dark: #1d4ed8; /* Cor escura */
    --primary-light: #3b82f6;/* Cor clara */
}
```

### Alterar Textos
Edite diretamente no arquivo `index.html`:
- `.headline` - Título principal
- `.subheadline` - Subtítulo
- `.section-title` - Títulos das seções

## 📊 SEO

A página já inclui:
- Meta tags de descrição
- Meta viewport para mobile
- Estrutura semântica HTML5
- Alt text nas imagens
- Links com `rel="noopener"` para segurança

## ♿ Acessibilidade

- Contraste adequado de cores
- Focus visível em todos elementos interativos
- Suporte a `prefers-reduced-motion`
- Suporte a `prefers-contrast: high`
- Labels em todos os campos de formulário

## 📞 Suporte

Para dúvidas ou sugestões, entre em contato pelo WhatsApp:
**+55 42 99906-7042**

---

© 2025 Promocitapp - Todos os direitos reservados
