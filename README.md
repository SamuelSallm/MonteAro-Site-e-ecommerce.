# MonteAro-Site-e-ecommerce.
Site institucional de Pneus, aros e acessórios da Monte-Aro. Feito por um grupo de amigos durante o primeiro semestre da faculdade - Ciência da Computação. Utilizando HTML, CSS e JavaScript.

Base estrutural do site ->
MonteAro/
├── Inicio/
│   └── inicio.html            Página inicial (banner, benefícios, destaques, catálogo, marcas)
├── Pneus/
│   ├── pagPneus.html          Catálogo completo de pneus
│   └── 13 páginas de produto (michelin-primacy-4.html, pirelli-cinturato-p7.html, ...)
├── Aros/
│   ├── aros.html              Catálogo de aros
│   └── 4 páginas de produto (aro-14-chevrolet.html, aro-15-volkswagen.html, ...)
├── Acessórios/
│   ├── Acessórios.html        Página de acessórios
│   └── style.css
├── Marcas/
│   ├── Marcas.html            Catálogo de marcas (Pirelli, Michelin, Goodyear, Bridgestone)
│   └── Marcas.css
├── Carrinho/
│   ├── carrinho.html          Página do carrinho (3 ofertas + lista + total)
│   ├── styles.css             Estilos próprios do carrinho
│   ├── cabecalho.css          Cabeçalho do site isolado para esta página
│   ├── script.js              Lógica do carrinho desta página
│   ├── carrinho.js            Script compartilhado por todas as páginas (contador + adicionar)
│   └── fundoMonteAro4k.jpg.jpeg
├── Login/
│   ├── login.html             Tela de login
│   ├── style.css
│   ├── login.js               Entrada, saída e mensagens de erro
│   ├── firebase-config.js     Inicialização do Firebase
│   └── proteger-perfil.js     Protege a página de perfil
├── Perfil/
│   ├── perfil.html            Perfil do usuário (protegido por login)
│   ├── script.js              Foto, "Meus Dados" e dados salvos no navegador
│   ├── css/style.css
│   └── img/
├── Suporte/
│   ├── suporte.html           Central de relacionamento / dúvidas frequentes
│   └── suporte.css
├── css/
│   ├── style.css              Base do site: paleta, cabeçalho, rodapé, cards
│   ├── catalogo.css           Grade dos catálogos
│   └── produto.css            Página de produto (foto, ficha técnica)
└── imagens/                   Logos, banners e fotos dos produtos
