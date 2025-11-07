# ⚡ Guia Rápido - DUALLE Perfumes (Versão Final)

Este guia é para a versão final do seu e-commerce, com a estrutura de código limpa, produtos atualizados, página de detalhes e a jornada de checkout automatizada.

## 🚀 Estrutura do Projeto

O projeto agora inclui as novas páginas de jornada de compra:

```
dualle_rebuild/
├── images/
│   ├── ... (Suas imagens)
├── css/
│   └── styles.css       <-- Estilos e cores
├── js/
│   ├── main.js          <-- Lógica do Carrinho (Adicionar/Remover)
│   ├── products_data.js <-- **AQUI ESTÃO TODOS OS SEUS PRODUTOS**
│   ├── shop.js          <-- Lógica da Loja e Filtros
│   ├── product_detail.js<-- Lógica da Página de Detalhes
│   ├── carrinho.js      <-- Lógica da Página de Carrinho
│   └── checkout.js      <-- Lógica da Página de Checkout (Integração MP)
├── index.html           <-- Página Inicial
├── loja.html            <-- Página da Loja (Produtos)
├── produto.html         <-- **Nova Página de Detalhes do Produto**
├── carrinho.html        <-- **Nova Página de Carrinho**
└── checkout.html        <-- **Nova Página de Checkout**
```

## 🛍️ Adicionar/Editar Produtos

Todos os seus produtos estão no arquivo **`js/products_data.js`**.

1.  **Abra:** `js/products_data.js`
2.  **Localize** o array `const products = [...]`.
3.  **Adicione ou edite** um produto usando a seguinte estrutura:

```javascript
{
  id: 32, // **IMPORTANTE: Use o próximo ID disponível e único!**
  name: "Nome do Seu Perfume",
  price: 299.00, // Preço em Reais (sem R$ ou vírgulas)
  category: "Feminino", // Feminino, Masculino, Unissex, Premium
  type: "Eau de Parfum", // Eau de Parfum, Eau de Toilette, Colonia
  imageUrl: "images/nome-da-sua-imagem.png" // **Caminho para a imagem na pasta images/**
}
```

### 🖼️ Funcionalidade de Detalhes do Produto

*   Ao clicar em um produto na `loja.html`, você será redirecionado para a `produto.html`.
*   Nesta página, ao clicar na imagem principal, ela será expandida (zoom).

## 💳 Gateway de Pagamento (Mercado Pago)

A jornada de compra agora está automatizada, seguindo o modelo que você forneceu:

1.  **Carrinho (`carrinho.html`):** O cliente revisa o pedido.
2.  **Checkout (`checkout.html`):** O cliente preenche os dados de contato e endereço.

**Atenção:** A melhor solução para automatizar o checkout em um site estático é o **Mercado Pago Checkout Pro**. No entanto, o Checkout Pro exige que a **preferência de pagamento** seja criada em um **servidor (backend)** por questões de segurança.

*   **O que foi feito:** O arquivo `js/checkout.js` está preparado para coletar os dados do cliente e do pedido.
*   **Próximo Passo (Seu):** Para que o botão "Finalizar Pedido e Pagar" funcione de verdade, você precisará de um pequeno serviço de backend (ex: uma função serverless) que receba os dados do `checkout.js` e use a API do Mercado Pago para gerar o link de pagamento (`preference_id`) e redirecionar o cliente.

**Alternativa Simples (Recomendada para Início):**

Se você não quiser configurar um backend agora, você pode voltar a usar o **Checkout via WhatsApp** (função `generateWhatsAppLink` no `js/main.js`) e remover o link para `checkout.html` do `carrinho.html`.

## ✅ Checklist Final

*   [ ] Substituiu as imagens placeholder na pasta `images/`?
*   [ ] Atualizou o `imageUrl` no `js/products_data.js` para apontar para suas novas imagens?
*   [ ] O número do WhatsApp está correto em `js/main.js`?
*   [ ] **Decidiu** se vai implementar o backend para o Mercado Pago ou usar o Checkout via WhatsApp?

**Seu site está pronto para ser publicado!** 🎉
