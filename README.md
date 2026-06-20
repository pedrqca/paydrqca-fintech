# PayDrqca - Dashboard SaaS Dark Mode 🌑

Design de Interface (Dashboard Front-End) desenvolvido para a Fintech **PayDrqca**, adotando um visual estrito de Dark Mode alinhado a um portfólio pessoal e inspirado em interfaces de ferramentas modernas para desenvolvedores e SaaS, como Vercel, Linear, Stripe Dashboard e GitHub Dark.

## 🎨 Identidade Visual
A interface baseia-se num contraste de fundos escuros (`#0B0F19`) e painéis levemente mais claros (`#161B26`), delimitados por bordas finas e precisas (`#242C3D`). A estética dispensa sombras pesadas e gradientes, substituindo-os por um estilo *flat* premium. O roxo (`#8B5CF6`) guia a atenção do usuário como a principal cor de marca.

## ⚙️ Características Técnicas
- **Tailwind CSS Customizado**: Configurações rigorosas inseridas diretamente pelo arquivo HTML garantindo fidelidade absoluta da paleta, sem requerer o processo de *build* do Node.js.
- **Tabela Hover-State**: Linhas de tabelas destacam-se discretamente no mouse *over* com `hover:bg-white/5`, no exato padrão usado por dashboards premium.
- **Tipografia Afiada**: Fonte Inter combinada com antialiasing otimizado via CSS para legibilidade impecável no escuro.
- **Mobile First**: Menu inferior simulando PWA (Progressive Web App) nativo e barra lateral (*Sidebar*) ativando no layout desktop (`md:`).

## 🚀 Como visualizar
1. Salve ambos os arquivos, assegurando a estrutura:
   - `/index.html`
   - `/css/style.css`
2. Clique duplo no arquivo `index.html` para abri-lo de imediato no navegador. (Não é necessário servidor local).