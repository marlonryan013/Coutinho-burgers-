<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Coutinho Burgers</title>
  <meta name="description" content="Coutinho Burgers - Hambúrgueres artesanais, batatas crocantes e refrigerantes em Contagem, MG. Faça seu pedido pelo WhatsApp!">
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    /* Efeito dourado brilhante na coroa */
    .golden-crown {
      filter: drop-shadow(0 0 5px gold) drop-shadow(0 0 10px goldenrod);
      animation: shine 3s infinite alternate;
    }

    @keyframes shine {
      from { filter: drop-shadow(0 0 5px gold) drop-shadow(0 0 10px goldenrod); }
      to { filter: drop-shadow(0 0 15px gold) drop-shadow(0 0 25px orange); }
    }

    /* Hover nos cards do cardápio */
    .menu-card:hover {
      transform: scale(1.05);
      transition: transform 0.3s;
    }

    /* Botão flutuante WhatsApp */
    .whatsapp-float {
      position: fixed;
      bottom: 20px;
      right: 20px;
      background-color: #25D366;
      color: white;
      padding: 15px;
      border-radius: 50%;
      box-shadow: 0 5px 15px rgba(0,0,0,0.3);
      z-index: 1000;
      transition: transform 0.3s;
    }

    .whatsapp-float:hover {
      transform: scale(1.1);
    }
  </style>
</head>
<body class="bg-gray-900 text-gray-100">

  <!-- Botão flutuante WhatsApp -->
  <a href="https://wa.me/5531995625543" target="_blank" class="whatsapp-float text-2xl">📲</a>

  <!-- Header com menu sticky -->
  <header class="bg-red-700 text-white p-6 shadow-lg sticky top-0 z-50">
    <nav class="flex justify-between items-center max-w-6xl mx-auto">
      <div class="flex items-center gap-4">
        <img src="https://i.imgur.com/q6L6l8D.png" alt="Logo Coutinho Burgers" class="w-20 golden-crown">
        <h1 class="text-3xl font-bold">Coutinho Burgers</h1>
      </div>
      <div class="space-x-4 font-semibold">
        <a href="#sobre" class="hover:text-yellow-300">Sobre</a>
        <a href="#cardapio" class="hover:text-yellow-300">Cardápio</a>
        <a href="#contato" class="hover:text-yellow-300">Contato</a>
      </div>
    </nav>
    <p class="text-center mt-2">🍔 O melhor hambúrguer da cidade! 🟢 Status: On-line</p>
    <div class="mt-4 flex justify-center gap-4">
      <a href="https://wa.me/5531995625543" target="_blank" class="bg-green-500 hover:bg-green-600 text-white px-6 py-2 rounded-lg shadow">📲 Fazer Pedido</a>
      <a href="tel:+5531995625543" class="bg-blue-500 hover:bg-blue-600 text-white px-6 py-2 rounded-lg shadow">📞 Ligar</a>
    </div>
  </header>

  <!-- Sobre -->
  <section id="sobre" class="max-w-4xl mx-auto p-6 text-center mt-8">
    <h2 class="text-3xl font-bold mb-4">Sobre Nós</h2>
    <p>O <strong>Coutinho Burgers</strong> nasceu para trazer hambúrgueres artesanais, batatas crocantes e aquele sabor que conquista todos os paladares. Atendimento rápido e com muito carinho. ❤️</p>
  </section>

  <!-- Cardápio -->
  <section id="cardapio" class="bg-gray-800 py-10">
    <div class="max-w-5xl mx-auto p-6">
      <h2 class="text-3xl font-bold text-center mb-8">🍽️ Cardápio</h2>
      <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-2 lg:grid-cols-4 gap-6">
        <!-- Combo -->
        <div class="bg-gray-700 rounded-xl shadow p-4 text-center menu-card">
          <img src="https://i.imgur.com/sYw4Z8x.png" alt="Combo: Hambúrguer, Batata e Refrigerante" class="mx-auto rounded-lg mb-4">
          <h3 class="text-xl font-bold">Combo</h3>
          <p class="text-red-400 line-through">R$ 50,00</p>
          <p class="text-green-400 font-bold text-lg">R$ 45,00</p>
          <p class="text-sm text-gray-300">Hambúrguer + Batata + Refrigerante</p>
        </div>
        <!-- Hambúrguer Clássico -->
        <div class="bg-gray-700 rounded-xl shadow p-4 text-center menu-card">
          <img src="https://i.imgur.com/Lc6G9wh.png" alt="Hambúrguer Clássico" class="mx-auto rounded-lg mb-4">
          <h3 class="text-xl font-bold">Hambúrguer Clássico</h3>
          <p class="text-green-400 font-bold text-lg">R$ 35,00</p>
        </div>
        <!-- Batata Frita -->
        <div class="bg-gray-700 rounded-xl shadow p-4 text-center menu-card">
          <img src="https://i.imgur.com/RXlxwNB.png" alt="Batata Frita" class="mx-auto rounded-lg mb-4">
          <h3 class="text-xl font-bold">Batata Frita</h3>
          <p class="text-green-400 font-bold text-lg">R$ 10,00</p>
        </div>
        <!-- Refrigerante -->
        <div class="bg-gray-700 rounded-xl shadow p-4 text-center menu-card">
          <img src="https://i.imgur.com/USf3kSi.png" alt="Refrigerante" class="mx-auto rounded-lg mb-4">
          <h3 class="text-xl font-bold">Refrigerante</h3>
          <p class="text-green-400 font-bold text-lg">R$ 2,00</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Contato -->
  <section id="contato" class="max-w-4xl mx-auto p-6 text-center">
    <h2 class="text-3xl font-bold mb-4">📞 Contato</h2>
    <p class="mb-2">Telefone/WhatsApp: <a href="https://wa.me/5531995625543" class="text-green-400 font-semibold">(31) 99562-5543</a></p>
    <p class="mb-2">📍 Endereço: Av. José Luís da Cunha, 477 - Alvorada, Contagem - MG, 32042-080</p>
    <p>Estamos sempre prontos para atender você! 😋</p>
  </section>

  <!-- Footer -->
  <footer class="bg-red-700 text-white text-center p-4 mt-6">
    <p>© 2025 Coutinho Burgers - Todos os direitos reservados.</p>
  </footer>
</body>
</html>
