# MonteAro — Site e E-commerce

Site institucional da Monte-Aro para venda de pneus, aros e acessórios automotivos.

O projeto foi desenvolvido por um grupo de amigos durante o primeiro semestre do curso de Ciência da Computação, como uma aplicação prática dos fundamentos de desenvolvimento web.

## Tecnologias

- HTML5
- CSS3
- JavaScript
- LocalStorage para persistência de dados como substituição a um banco de dados
- Firebase Authentication

## Funcionalidades

- Página inicial com banner, benefícios, destaques e catálogo
- Catálogos de pneus, aros, acessórios e marcas
- Páginas individuais de produtos
- Carrinho de compras com cálculo do valor total
- Login e perfil de usuário
- Proteção da página de perfil
- Dados do perfil armazenados no navegador por meio do LocalStorage
- Central de suporte com dúvidas frequentes

## Estrutura do projeto

```text
MonteAro/
├── Inicio/
│   └── inicio.html             Página inicial
├── Pneus/
│   ├── pagPneus.html           Catálogo de pneus
│   └── *.html                  Páginas dos produtos
├── Aros/
│   ├── aros.html               Catálogo de aros
│   └── *.html                  Páginas dos produtos
├── Acessórios/
│   ├── Acessórios.html         Catálogo de acessórios
│   └── style.css
├── Marcas/
│   ├── Marcas.html             Catálogo de marcas
│   └── Marcas.css
├── Carrinho/
│   ├── carrinho.html           Página do carrinho
│   ├── styles.css              Estilos do carrinho
│   ├── cabecalho.css           Cabeçalho da página
│   ├── script.js               Lógica do carrinho
│   └── carrinho.js             Contador e adição de produtos
├── Login/
│   ├── login.html
│   ├── style.css
│   ├── login.js                Autenticação e mensagens
│   └── firebase-config.js      Configuração do Firebase
├── Perfil/
│   ├── perfil.html             Perfil protegido por login
│   ├── script.js
│   └── css/style.css
├── Suporte/
│   ├── suporte.html
│   └── suporte.css
├── css/
│   ├── style.css               Estilos principais
│   ├── catalogo.css            Grade dos catálogos
│   └── produto.css             Página de produto
└── imagens/                    Logos, banners e fotos dos produtos
```

## Como executar

Este projeto não possui dependências ou processo de compilação.

1. Faça o download ou clone deste repositório.
2. Abra a pasta do projeto.
3. Execute o arquivo `MonteAro/Inicio/inicio.html` em um navegador.

Para uma experiência melhor durante o desenvolvimento, utilize uma extensão de servidor local, como Live Server no VS Code.

## Persistência dos dados

Como substituição a um banco de dados, o projeto utiliza o LocalStorage do navegador para armazenar informações persistentes localmente, como os dados do perfil. Os dados permanecem no navegador do usuário e não são compartilhados automaticamente entre dispositivos.

## Firebase

A tela de login utiliza o Firebase Authentication. Para configurar o projeto:

1. Crie um projeto no [Firebase Console](https://console.firebase.google.com/).
2. Registre o aplicativo web no projeto.
3. Informe as credenciais em `Login/firebase-config.js`.
4. Ative o método de login usado pela aplicação no Firebase Authentication.

Não envie ao repositório credenciais privadas, configurações administrativas ou arquivos sensíveis.

## Status do projeto

Projeto acadêmico concluído, mantido para estudo e demonstração de conceitos de HTML, CSS, JavaScript e autenticação.
