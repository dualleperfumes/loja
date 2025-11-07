# ⚡ Guia Rápido - DUALLE Perfumes (Versão Final - Checkout WhatsApp)

Este guia é para a versão final do seu e-commerce, com a estrutura de código limpa, produtos atualizados, página de detalhes e a jornada de checkout otimizada para o WhatsApp.

## 🚀 Estrutura do Projeto

O projeto agora está focado na jornada de compra simplificada:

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
│   └── carrinho.js      <-- Lógica da Página de Carrinho e Checkout WhatsApp
├── index.html           <-- Página Inicial
├── loja.html            <-- Página da Loja (Produtos)
├── produto.html         <-- Página de Detalhes do Produto
└── carrinho.html        <-- **Página de Carrinho e Coleta de Dados**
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

## 📞 Checkout Otimizado via WhatsApp

A jornada de compra agora coleta os dados essenciais antes de enviar a mensagem:

1.  **Página de Carrinho (`carrinho.html`):** O cliente revisa o pedido e preenche o formulário de **"Dados para Envio"** (Nome, Endereço e CEP).
2.  **Botão "Finalizar Pedido (WhatsApp)":** Ao clicar, o JavaScript no `js/carrinho.js` valida se os campos foram preenchidos e monta uma mensagem completa com:
    *   **Dados do Cliente:** Nome, Endereço, CEP.
    *   **Itens do Pedido:** Lista de produtos e quantidades.
    *   **Total do Pedido.**
3.  **Redirecionamento:** O cliente é redirecionado para o seu WhatsApp com a mensagem pronta para envio.

### ⚠️ O que você precisa fazer:

*   **Mudar o número do WhatsApp:** Se precisar, edite a variável `WHATSAPP_NUMBER` no topo do arquivo `js/main.js`.
*   **Publicar:** Substitua os arquivos do seu site por este novo ZIP.

**Seu site está pronto para ser publicado!** 🎉
