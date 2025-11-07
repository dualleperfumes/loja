# ⚡ Guia Rápido - DUALLE Perfumes (Versão Reconstruída)

Este guia é para a versão reconstruída do seu e-commerce, com a estrutura de código mais limpa e o bug de produtos corrigido.

## 🚀 Estrutura do Projeto

O projeto agora está organizado da seguinte forma:

```
dualle_rebuild/
├── images/
│   ├── dualle-logo.png
│   ├── dualle-icon.png
│   └── placeholder.svg  <-- Substitua este pelas suas imagens!
├── css/
│   └── styles.css       <-- Estilos e cores
├── js/
│   ├── main.js          <-- Lógica do Carrinho e Checkout via WhatsApp
│   ├── products_data.js <-- **AQUI ESTÃO TODOS OS SEUS PRODUTOS**
│   └── shop.js          <-- Lógica da Loja, Filtros e Renderização
├── index.html           <-- Página Inicial
└── loja.html            <-- Página da Loja (Produtos)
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
  price: 299, // Preço em Reais (sem R$ ou vírgulas)
  category: "Feminino", // Feminino, Masculino, Unissex, Premium
  type: "Eau de Parfum", // Eau de Parfum, Eau de Toilette, Colonia
  imageUrl: "images/nome-da-sua-imagem.png" // **Caminho para a imagem na pasta images/**
}
```

### 🖼️ Como Adicionar Imagens:

1.  Coloque suas imagens (PNG, JPEG) na pasta **`images/`**.
2.  Atualize o campo `imageUrl` no `js/products_data.js` com o nome do arquivo (ex: `"images/meu-perfume.png"`).

## 📞 Checkout via WhatsApp

A função de checkout está totalmente configurada para o WhatsApp no arquivo **`js/main.js`**.

*   O botão "Finalizar Compra (WhatsApp)" no carrinho gera uma mensagem com o resumo do pedido (produtos, quantidades, total) e o redireciona para o seu número.
*   **Se precisar mudar o número do WhatsApp**, edite a variável `WHATSAPP_NUMBER` no topo do arquivo `js/main.js`.

```javascript
const WHATSAPP_NUMBER = "558499332400"; // Mude este número!
```

## 🎨 Mudar Cores

1.  **Abra:** `css/styles.css`
2.  **Edite** as variáveis de cor no topo do arquivo:

```css
:root {
    --ouro-luxuoso: #C6A664;
    --azul-noite: #0C1A2A;
    /* ... outras cores ... */
}
```

## ✅ Checklist Final

*   [ ] Substituiu as imagens placeholder na pasta `images/`?
*   [ ] Atualizou o `imageUrl` no `js/products_data.js` para apontar para suas novas imagens?
*   [ ] O número do WhatsApp está correto em `js/main.js`?

**Seu site está pronto para ser publicado!** 🎉
