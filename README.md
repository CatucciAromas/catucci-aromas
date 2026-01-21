<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Catucci Aromas</title>
  <style>
    body {
      margin: 0;
      font-family: 'Segoe UI', Arial, sans-serif;
      background-color: #faf7f4;
      color: #4a3f35;
    }
    header {
      background: #d8bfa8;
      padding: 20px;
      text-align: center;
    }
    header h1 {
      margin: 0;
      font-size: 2.2rem;
    }
    nav {
      margin-top: 10px;
    }
    nav a {
      margin: 0 10px;
      text-decoration: none;
      color: #4a3f35;
      font-weight: bold;
    }
    .hero {
      padding: 60px 20px;
      text-align: center;
      background: #f1e7dc;
    }
    .hero h2 {
      font-size: 1.8rem;
      margin-bottom: 10px;
    }
    .section {
      padding: 40px 20px;
      max-width: 1000px;
      margin: auto;
    }
    .products {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 20px;
    }
    .product {
      background: #fff;
      border-radius: 12px;
      padding: 20px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.08);
      text-align: center;
    }
    .product h3 {
      margin-top: 0;
    }
    footer {
      background: #d8bfa8;
      text-align: center;
      padding: 20px;
      margin-top: 40px;
      font-size: 0.9rem;
    }
    .btn {
      display: inline-block;
      margin-top: 10px;
      padding: 10px 18px;
      background: #b08968;
      color: #fff;
      text-decoration: none;
      border-radius: 20px;
    }
  </style>
</head>
<body>

  <header>
    <h1>Catucci Aromas</h1>
    <nav>
      <a href="#sobre">Sobre</a>
      <a href="#produtos">Produtos</a>
      <a href="#contato">Contato</a>
    </nav>
  </header>

  <section class="hero">
    <h2>Sabonetes artesanais feitos à mão, com amor</h2>
    <p>
      Cada sabonete da Catucci Aromas nasce do cuidado, do tempo e do toque humano.
      Produzimos artesanalmente, em pequenos lotes, para transformar o banho em um
      ritual de presença, acolhimento e bem-estar.
    </p>
    <a href="#produtos" class="btn">Descubra a experiência</a>
  </section>

  <section class="section" id="sobre">
    <h2>Nossa essência</h2>
    <p>
      A Catucci Aromas acredita que o autocuidado começa nos detalhes.
      Por isso, cada sabonete é feito totalmente à mão, com ingredientes selecionados,
      processos artesanais e muito carinho em cada etapa.
    </p>
    <p>
      Não produzimos em massa. Produzimos com intenção.
      O resultado são sabonetes únicos, que respeitam a pele e despertam os sentidos,
      criando uma experiência simples, natural e verdadeira.
    </p>
  </section>

  <section class="section" id="produtos">
    <h2>Nossos sabonetes</h2>
    <p>Todos os sabonetes são artesanais, feitos à mão, em pequenos lotes, com ingredientes selecionados e muito cuidado.</p>

    <div class="products">
      <div class="product">
        <h3>🍉 Melancia</h3>
        <p>Hidratação e frescor para a pele. Rico em antioxidantes como vitamina C e licopeno, ajuda na elasticidade e no combate ao envelhecimento precoce.</p>
        <p><strong>Indicado para todos os tipos de pele</strong></p>
        <p><strong>150g • R$ 17,90</strong></p>
        <a class="btn" href="https://wa.me/5518997841955" target="_blank">Comprar pelo WhatsApp</a>
      </div>

      <div class="product">
        <h3>🥭 Maracujá</h3>
        <p>Ação calmante, hidratante e nutritiva. Fragrância relaxante, rica em vitaminas e antioxidantes, com leve esfoliação natural.</p>
        <p><strong>Indicado para todos os tipos de pele</strong></p>
        <p><strong>100g • R$ 16,90</strong></p>
        <a class="btn" href="https://wa.me/5518997841955" target="_blank">Comprar pelo WhatsApp</a>
      </div>

      <div class="product">
        <h3>🍓 Morango</h3>
        <p>Hidrata, nutre e auxilia na renovação da pele. Rico em vitamina C, ajuda a manter a pele saudável, macia e iluminada.</p>
        <p><strong>100g • R$ 16,90</strong></p>
        <a class="btn" href="https://wa.me/5518997841955" target="_blank">Comprar pelo WhatsApp</a>
      </div>

      <div class="product">
        <h3>🍇 Uva</h3>
        <p>Com essência de vinho cabernet e extrato de uva, proporciona relaxamento, sofisticação e ação antioxidante.</p>
        <p><strong>100g • R$ 16,90</strong></p>
        <a class="btn" href="https://wa.me/5518997841955" target="_blank">Comprar pelo WhatsApp</a>
      </div>

      <div class="product">
        <h3>🌿 Alecrim com Sal Grosso</h3>
        <p>Esfoliação profunda, limpeza e revitalização. Estimula a circulação e deixa a pele mais firme e renovada.</p>
        <p><strong>Uso recomendado: até 2x por semana</strong></p>
        <p><strong>100g • R$ 18,90</strong></p>
        <a class="btn" href="https://wa.me/5518997841955" target="_blank">Comprar pelo WhatsApp</a>
      </div>

      <div class="product">
        <h3>🍇 Cachos de Uva</h3>
        <p>Essência de vinho cabernet com extrato de uva. Rico em antioxidantes, hidrata e protege a pele, trazendo uma experiência sofisticada.</p>
        <p><strong>Indicado para todos os tipos de pele</strong></p>
        <p><strong>R$ 32,90</strong></p>
        <a class="btn" href="https://wa.me/5518997841955" target="_blank">Comprar pelo WhatsApp</a>
      </div>
    </div>
  </section>

  <section class="section" id="contato">
    <h2>Contato</h2>
    <p>Entre em contato para encomendas ou dúvidas:</p>
    <p><strong>WhatsApp:</strong> (18) 99784-1955</p>
    <p><strong>Instagram:</strong> @catucciaromas</p>
  </section>

  <footer>
    © 2026 Catucci Aromas • Artesanal, rústico e essencial
  </footer>

</body>
</html>
