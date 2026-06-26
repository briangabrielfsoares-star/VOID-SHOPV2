# SHOPVOID Marketplace V4.1 — Admin seguro

Projeto clean em preto, branco e cinza, pronto para subir no GitHub e publicar na Vercel.

## O que tem nesta versão

- Marca SHOPVOID.
- Layout limpo, responsivo e organizado.
- Botões centralizados.
- Som de clique em botões e ações.
- Animações em cards, modais, carrinho, toasts e transições.
- Catálogo com 36 produtos e imagens SVG locais.
- Busca, categorias, ofertas, novidades, importados e mais vendidos.
- Carrinho funcional em localStorage.
- Checkout com Pix direto e Mercado Pago preparado.
- Pedidos salvos localmente.
- Painel admin com visão geral, editar produto, excluir produto, criar produto, pedidos, reclamações, outros sites e configurações.
- Login admin corrigido: sem e-mail preenchido, sem atalho de admin e com verificação via rota segura `/api/admin-login`.
- Central "Reclame aqui" para clientes abrirem solicitações.
- Área para divulgar outros sites da marca Void.

## Dados configurados

- Pix: briangabrielfsoares@gmail.com
- Recebedor Pix: Brian Gabriel Freitas Soares
- Admin: Brian
- E-mail admin: briangabrielfsoares@gmail.com
- Frete grátis: acima de R$120
- Reembolso grátis: até 4 dias
- Moeda principal: BRL

## Como abrir localmente

Você pode abrir o arquivo `index.html` direto no navegador.

Para testar a rota de API do Mercado Pago localmente, use:

```bash
npm install -g vercel
vercel dev
```

## Como publicar na Vercel

1. Suba esta pasta em um repositório no GitHub.
2. Entre na Vercel.
3. Clique em Add New Project.
4. Selecione o repositório.
5. Publique.

## Como ativar Mercado Pago real

No painel da Vercel, adicione as variáveis:

```env
MERCADO_PAGO_ACCESS_TOKEN=APP_USR_SEU_ACCESS_TOKEN_AQUI
NEXT_PUBLIC_BASE_URL=https://seu-projeto.vercel.app
ADMIN_EMAIL=briangabrielfsoares@gmail.com
ADMIN_NAME=Brian
ADMIN_ACCESS_CODE=crie-um-codigo-forte-aqui
```

O site já tem a rota `/api/create-payment`, que cria a preferência de pagamento no Mercado Pago.

## Segurança

Não coloque senha de Gmail, token do Mercado Pago, dados de cartão ou documentos pessoais no GitHub.

Cartão deve ser processado pelo ambiente seguro do Mercado Pago, não por formulário próprio do site.


## Correção do acesso admin

Na versão anterior, o e-mail admin aparecia preenchido no login e havia um atalho de demonstração. Isso foi removido.

Agora:

1. O login comum é somente para cliente.
2. O e-mail admin não aparece preenchido.
3. O painel admin exige e-mail + código de acesso.
4. O código de acesso fica em `ADMIN_ACCESS_CODE` nas variáveis da Vercel.
5. Não use senha de Gmail como código do site.

Para acessar o admin depois de publicar:

1. Configure `ADMIN_EMAIL`, `ADMIN_NAME` e `ADMIN_ACCESS_CODE` na Vercel.
2. Acesse `https://seu-site.vercel.app/#/admin`.
3. Digite o e-mail admin e o código criado por você.

Observação: esta versão ainda salva produtos e pedidos no navegador com `localStorage`. Para marketplace real com vários usuários, o próximo passo é Firebase Auth + Firestore + regras de segurança.
