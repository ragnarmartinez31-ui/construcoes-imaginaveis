# construcoes-imaginaveis
<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#14251f">
  <meta name="description" content="Descubra 8 projetos econômicos, com passo a passo, materiais, orçamentos e checklists para renovar sua casa em fins de semana.">
  <title>Construções Imagináveis | Transforme sua casa</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Manrope:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    :root{--ink:#17251f;--muted:#63716a;--green:#245c43;--lime:#d5f36a;--cream:#f7f6f0;--line:#e7e8df;--white:#fff}
    *{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:var(--cream);color:var(--ink);font-family:"DM Sans",sans-serif;line-height:1.6}
    a{color:inherit;text-decoration:none}.wrap{width:min(1140px,calc(100% - 40px));margin:auto}
    .top{background:#14251f;color:#eaf1e9;text-align:center;padding:9px 14px;font-size:12px;letter-spacing:.08em}
    header{background:rgba(247,246,240,.94);position:sticky;top:0;z-index:20;border-bottom:1px solid var(--line);backdrop-filter:blur(12px)}
    .nav{height:76px;display:flex;align-items:center;justify-content:space-between;gap:20px}.brand{font:800 16px Manrope,sans-serif;letter-spacing:.07em;line-height:1.05}.brand span{display:block;color:var(--green)}
    .navlinks{display:flex;align-items:center;gap:26px;font-size:13px;color:#48564e}.navcta,.btn{display:inline-flex;align-items:center;justify-content:center;background:var(--lime);color:#19251d;border-radius:999px;padding:14px 22px;font-weight:800;font-size:14px;transition:.2s;box-shadow:0 8px 24px #17251f12}.navcta:hover,.btn:hover{transform:translateY(-2px);filter:brightness(.97)}
    .hero{padding:66px 0 74px;background:radial-gradient(circle at 82% 22%,#e5edcf 0,transparent 34%),linear-gradient(135deg,#f7f6f0,#eef1e8)}
    .hero-grid{display:grid;grid-template-columns:1.02fr .98fr;align-items:center;gap:54px}.eyebrow{display:inline-flex;gap:9px;align-items:center;color:var(--green);font-size:11px;font-weight:800;letter-spacing:.14em;text-transform:uppercase}.dot{width:8px;height:8px;background:#84a94c;border-radius:50%}
    h1,h2,h3{font-family:Manrope,sans-serif;line-height:1.12;letter-spacing:-.04em}h1{font-size:clamp(42px,5.2vw,66px);margin:20px 0 18px;font-weight:800}h1 em{font-style:normal;color:var(--green)}.lead{font-size:18px;color:#58665e;max-width:550px;margin:0 0 27px}
    .hero-actions{display:flex;gap:12px;align-items:center;flex-wrap:wrap}.btn{padding:17px 25px}.secondary{font-size:13px;font-weight:700;color:var(--green);padding:12px}.trust{display:flex;gap:17px;flex-wrap:wrap;margin-top:23px;color:#647169;font-size:12px}.trust span:before{content:"✓";color:var(--green);font-weight:900;margin-right:6px}
    .hero-photo{position:relative}.hero-photo img{width:100%;height:490px;object-fit:cover;border-radius:28px;display:block;box-shadow:0 24px 65px #17251f24}.photo-note{position:absolute;bottom:20px;left:-20px;background:#fff;padding:16px 19px;border-radius:16px;box-shadow:0 10px 30px #17251f18;font-size:12px;color:#657168}.photo-note strong{display:block;color:var(--ink);font:800 19px Manrope}
    section{padding:82px 0}.section-head{text-align:center;max-width:680px;margin:0 auto 38px}.kicker{color:var(--green);font-size:11px;font-weight:800;letter-spacing:.15em;text-transform:uppercase}.section-head h2{font-size:clamp(30px,4vw,44px);margin:12px 0}.section-head p{color:var(--muted);margin:0}
    .projects{display:grid;grid-template-columns:repeat(4,1fr);gap:15px}.project{background:#fff;border:1px solid var(--line);border-radius:18px;padding:23px 19px;min-height:155px}.project .num{color:#8aa15e;font:800 12px Manrope;letter-spacing:.12em}.project h3{font-size:17px;margin:12px 0 7px}.project p{font-size:12px;color:var(--muted);margin:0}
    .band{background:#172b23;color:#f5f6ed}.band-grid{display:grid;grid-template-columns:.85fr 1.15fr;gap:55px;align-items:center}.band h2{font-size:clamp(31px,4vw,46px);margin:13px 0}.band p{color:#c6d0c7}.ticks{display:grid;grid-template-columns:1fr 1fr;gap:15px}.tick{border:1px solid #ffffff25;border-radius:14px;padding:17px;font-size:14px}.tick b{display:block;color:var(--lime);font-size:12px;margin-bottom:5px}
    .offer{background:#eef0e7}.offer-card{display:grid;grid-template-columns:1fr 1fr;background:#fff;border-radius:26px;overflow:hidden;box-shadow:0 20px 55px #17251f12}.offer-img{min-height:440px}.offer-img img{width:100%;height:100%;object-fit:cover;display:block}.offer-copy{padding:42px;align-self:center}.offer-copy h2{font-size:34px;margin:12px 0}.price-line{display:flex;align-items:baseline;gap:12px;margin:20px 0}.old{color:#929b94;text-decoration:line-through}.price{font:800 42px Manrope;color:var(--green)}.offer-copy ul{padding:0;list-style:none;color:#56645c;font-size:14px}.offer-copy li{margin:10px 0}.offer-copy li:before{content:"✓";font-weight:900;color:var(--green);margin-right:9px}.wide{width:100%;margin-top:12px}.smallprint{font-size:11px;color:#7a857d;text-align:center;margin-top:12px}
    .audience{display:grid;grid-template-columns:repeat(4,1fr);gap:15px}.audience article{padding:22px;background:#fff;border-radius:16px;border:1px solid var(--line)}.audience .emoji{font-size:24px}.audience h3{font-size:16px;margin:10px 0 5px}.audience p{font-size:12px;color:var(--muted);margin:0}
    .faq{max-width:780px;margin:auto}.faq details{background:#fff;border:1px solid var(--line);border-radius:13px;margin:10px 0;padding:18px 20px}.faq summary{font-weight:700;cursor:pointer}.faq p{color:var(--muted);font-size:14px;margin-bottom:0}
    .final{background:#dff0b7;text-align:center;padding:70px 0}.final h2{font-size:clamp(32px,4vw,48px);max-width:700px;margin:12px auto}.final p{color:#56634f;margin:0 auto 24px}
    footer{background:#14251f;color:#c3cec5;padding:30px 0;font-size:12px}.foot{display:flex;justify-content:space-between;gap:20px;flex-wrap:wrap}.foot strong{color:white}.disclaimer{max-width:760px;color:#9eaca2;margin-top:14px;font-size:11px}

    /* Conteúdo interativo e animações originais */
    .fun-zone{background:#fff}
    .motion-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}
    .motion-card{border:1px solid var(--line);border-radius:20px;overflow:hidden;background:#f7f8f2}
    .motion-scene{height:205px;position:relative;overflow:hidden;background:linear-gradient(#cde6ef 0 66%,#9dbb8a 66%);isolation:isolate}
    .sun{position:absolute;width:42px;height:42px;border-radius:50%;background:#ffe28a;top:20px;right:28px;box-shadow:0 0 0 12px #ffe28a33}
    .cloud{position:absolute;top:35px;left:-100px;width:78px;height:22px;background:#fff;border-radius:30px;animation:cloudMove 14s linear infinite}
    .cloud:before,.cloud:after{content:"";position:absolute;background:#fff;border-radius:50%}
    .cloud:before{width:30px;height:30px;left:13px;top:-13px}.cloud:after{width:24px;height:24px;right:12px;top:-8px}
    @keyframes cloudMove{to{transform:translateX(460px)}}
    .house-shape{position:absolute;bottom:27px;left:50%;transform:translateX(-50%);width:145px;height:92px;background:#f2d7ae;border:3px solid #765d48;box-shadow:inset 0 -8px #d3b28b}
    .roof{position:absolute;bottom:115px;left:50%;transform:translateX(-50%);width:0;height:0;border-left:91px solid transparent;border-right:91px solid transparent;border-bottom:58px solid #a95f45}
    .door{position:absolute;bottom:0;left:56px;width:28px;height:49px;background:#795b43;border:2px solid #5c4635}
    .window{position:absolute;top:22px;right:17px;width:30px;height:27px;background:#a8dce8;border:3px solid #fff;box-shadow:inset 13px 0 #fff}
    .brick-wall{position:absolute;bottom:25px;left:50%;transform:translateX(-50%);width:190px;height:88px;background:repeating-linear-gradient(0deg,transparent 0 20px,#9b624b 20px 23px),repeating-linear-gradient(90deg,#d98d69 0 44px,#9b624b 44px 47px);border:3px solid #9b624b;animation:wallRise 4s ease-in-out infinite alternate}
    @keyframes wallRise{from{clip-path:inset(65% 0 0)}to{clip-path:inset(0)}}
    .crane{position:absolute;left:23%;bottom:25px;width:8px;height:145px;background:#e5ad3c}
    .crane:before{content:"";position:absolute;top:0;left:-5px;width:155px;height:7px;background:#e5ad3c}
    .crane:after{content:"";position:absolute;top:5px;left:130px;width:3px;height:75px;background:#5d6b60;animation:hook 3s ease-in-out infinite alternate;transform-origin:top}
    @keyframes hook{to{transform:translateY(20px)}}
    .scene-label{position:absolute;bottom:9px;left:12px;background:#14251fdd;color:#fff;padding:5px 9px;border-radius:99px;font-size:10px;letter-spacing:.08em}
    .motion-copy{padding:18px}.motion-copy h3{font-size:17px;margin:0 0 7px}.motion-copy p{font-size:12px;color:var(--muted);margin:0}
    .poll-wrap{display:grid;grid-template-columns:.8fr 1.2fr;gap:30px;align-items:start}
    .poll-intro{position:sticky;top:100px}.poll-intro h2{font-size:36px;margin:12px 0}.poll-intro p{color:var(--muted)}
    .poll-card{border:1px solid var(--line);background:#f8f9f4;border-radius:20px;padding:25px}
    .poll-card h3{font-size:21px;margin:0 0 8px}.poll-sub{font-size:12px;color:var(--muted);margin-bottom:20px}
    .poll-option{display:block;width:100%;text-align:left;background:#fff;border:1px solid #dfe5d9;border-radius:12px;padding:14px 15px;margin:10px 0;font:600 14px "DM Sans";color:var(--ink);cursor:pointer;position:relative;overflow:hidden}
    .poll-option:disabled{cursor:default;opacity:1}.poll-option .bar{position:absolute;inset:0 auto 0 0;background:#dff0b7;z-index:0;width:0;transition:width .5s}.poll-option .option-text{position:relative;z-index:1;display:flex;justify-content:space-between;gap:10px}
    .poll-option.selected{border-color:#789b55}.poll-note{font-size:11px;color:#748078;margin-top:15px}.poll-status{font-size:13px;color:var(--green);font-weight:700;min-height:20px}
    @media(max-width:850px){.motion-grid{grid-template-columns:1fr 1fr}.poll-wrap{grid-template-columns:1fr}.poll-intro{position:static}}
    @media(max-width:560px){.motion-grid{grid-template-columns:1fr}.motion-scene{height:190px}.poll-card{padding:18px}}

    @media(max-width:850px){.hero-grid,.band-grid,.offer-card{grid-template-columns:1fr}.hero{padding:46px 0}.hero-photo img{height:350px}.photo-note{left:12px}.projects,.audience{grid-template-columns:repeat(2,1fr)}.band-grid{gap:25px}.offer-img{min-height:280px}.offer-copy{padding:30px}}
    @media(max-width:560px){.wrap{width:min(100% - 28px,1140px)}.nav{height:65px}.navlinks{display:none}.navcta{font-size:12px;padding:11px 15px}.hero h1{font-size:43px}.lead{font-size:16px}.hero-actions .btn{width:100%}.trust{gap:9px}.projects,.audience,.ticks{grid-template-columns:1fr 1fr}section{padding:60px 0}.project{padding:17px 14px}.project h3{font-size:15px}.offer-copy h2{font-size:29px}.price{font-size:37px}}
  </style>
</head>
<body>
  <div class="top">IDEIAS PRÁTICAS • PROJETOS ECONÔMICOS • MAIS CONFORTO EM CASA</div>
  <header><div class="wrap nav">
    <a class="brand" href="#">CONSTRUÇÕES <span>IMAGINÁVEIS</span></a>
    <nav class="navlinks"><a href="#projetos">O que você vai transformar</a><a href="#guia">Conheça o guia</a><a href="#animacoes">Animações</a><a href="#enquetes">Enquetes</a><a href="#duvidas">Dúvidas</a></nav>
    <a class="navcta" href="#guia">VER O GUIA ↗</a>
  </div></header>
  <main>
    <section class="hero"><div class="wrap hero-grid">
      <div>
        <div class="eyebrow"><i class="dot"></i> SUA CASA, DO SEU JEITO</div>
        <h1>Uma casa mais bonita começa com <em>boas ideias.</em></h1>
        <p class="lead">Descubra 8 projetos econômicos para renovar ambientes com planejamento, materiais e passo a passo — sem precisar encarar uma reforma completa.</p>
        <div class="hero-actions"><a class="btn" href="#guia">QUERO CONHECER O GUIA →</a><a class="secondary" href="#projetos">Ver os 8 projetos ↓</a></div>
        <div class="trust"><span>Pagamento pela Kiwify</span><span>Acesso conforme a oferta</span><span>Leitura digital</span></div>
      </div>
      <div class="hero-photo">
        <img src="https://images.unsplash.com/photo-1600210492486-724fe5c67fb0?auto=format&fit=crop&w=1200&q=85" alt="Sala de estar renovada com decoração contemporânea">
        <div class="photo-note"><strong>8 projetos</strong>para inspirar a transformação do seu lar</div>
      </div>
    </div></section>

    <section id="projetos"><div class="wrap">
      <div class="section-head"><div class="kicker">IDEIAS QUE CABEM NO PLANEJAMENTO</div><h2>O que você vai aprender a transformar</h2><p>Um guia organizado para ajudar você a escolher por onde começar e planejar cada melhoria.</p></div>
      <div class="projects">
        <article class="project"><div class="num">PROJETO 01</div><h3>Fachada renovada</h3><p>Valorize a entrada e a primeira impressão da casa.</p></article>
        <article class="project"><div class="num">PROJETO 02</div><h3>Jardim e quintal</h3><p>Crie um espaço externo mais agradável e funcional.</p></article>
        <article class="project"><div class="num">PROJETO 03</div><h3>Pintura interna</h3><p>Planeje cores e pintura para renovar os ambientes.</p></article>
        <article class="project"><div class="num">PROJETO 04</div><h3>Iluminação</h3><p>Use a luz para mudar o clima e o conforto do espaço.</p></article>
        <article class="project"><div class="num">PROJETO 05</div><h3>Entrada e varanda</h3><p>Deixe os espaços de chegada mais acolhedores.</p></article>
        <article class="project"><div class="num">PROJETO 06</div><h3>Cozinha renovada</h3><p>Atualize detalhes sem necessariamente trocar tudo.</p></article>
        <article class="project"><div class="num">PROJETO 07</div><h3>Banheiro renovado</h3><p>Pequenas melhorias para um visual mais atual.</p></article>
        <article class="project"><div class="num">PROJETO 08</div><h3>Organização</h3><p>Melhore o armazenamento e aproveite melhor os espaços.</p></article>
      </div>
    </div></section>

    <section class="band"><div class="wrap band-grid">
      <div><div class="kicker" style="color:#d5f36a">MAIS ORGANIZAÇÃO, MENOS IMPROVISO</div><h2>Planeje antes de colocar a mão na massa.</h2><p>O guia reúne orientações para você visualizar etapas, levantar materiais e organizar seu projeto com mais clareza.</p></div>
      <div class="ticks">
        <div class="tick"><b>01 / PLANEJAMENTO</b>Plano de 4 fins de semana para distribuir as etapas.</div>
        <div class="tick"><b>02 / MATERIAIS</b>Listas para ajudar a preparar suas compras.</div>
        <div class="tick"><b>03 / ORÇAMENTO</b>Referências para organizar os custos do projeto.</div>
        <div class="tick"><b>04 / EXECUÇÃO</b>Checklists para acompanhar o que falta fazer.</div>
      </div>
    </div></section>

    <section class="offer" id="guia"><div class="wrap">
      <div class="section-head"><div class="kicker">ESCOLHA SUA EDIÇÃO</div><h2>Comece com o projeto que faz sentido para você</h2><p>Escolha o idioma e confira os detalhes na página segura de pagamento.</p></div>
      <div class="offer-card">
        <div class="offer-img"><img src="https://images.unsplash.com/photo-1600607687939-ce8a6c25118c?auto=format&fit=crop&w=1200&q=85" alt="Ambiente residencial moderno e aconchegante"></div>
        <div class="offer-copy">
          <div class="kicker">EDIÇÃO EM PORTUGUÊS</div>
          <h2>Guia de Transformação da Casa no Fim de Semana</h2>
          <p style="color:#66736b">8 projetos econômicos para renovar fachada, jardim, cozinha, banheiro e muito mais.</p>
          <div class="price-line"><span class="old">De R$ 47,00</span><span class="price">R$ 10,90</span></div>
          <ul><li>8 ideias de transformação</li><li>Materiais, orçamentos e checklists</li><li>Plano de 4 fins de semana</li><li>Pagamento processado pela Kiwify</li></ul>
          <a class="btn wide" href="https://pay.kiwify.com.br/Y95xgNG" target="_blank" rel="noopener">QUERO A EDIÇÃO EM PORTUGUÊS →</a>
          <div class="smallprint">Você será direcionado para a página de pagamento da Kiwify.</div>
          <hr style="border:0;border-top:1px solid #e8ebe4;margin:25px 0">
          <div class="kicker">ENGLISH EDITION</div>
          <h3 style="font-size:20px;margin:8px 0">The Weekend Home Makeover Playbook</h3>
          <p style="font-size:13px;color:#66736b">8 budget-friendly home improvement projects, with steps, materials and checklists.</p>
          <div class="price-line"><span class="price" style="font-size:30px">$9.90</span></div>
          <a class="btn wide" style="background:#e8eee1" href="https://pay.kiwify.com.br/UnFv8QM" target="_blank" rel="noopener">BUY THE ENGLISH EDITION →</a>
        </div>
      </div>
    </div></section>

    <section><div class="wrap">
      <div class="section-head"><div class="kicker">FEITO PARA QUEM QUER COMEÇAR</div><h2>Este guia pode ajudar você se…</h2></div>
      <div class="audience">
        <article><div class="emoji">🏡</div><h3>Quer renovar aos poucos</h3><p>Prefere melhorias planejadas em vez de uma reforma completa.</p></article>
        <article><div class="emoji">🔑</div><h3>Mora de aluguel</h3><p>Busca ideias de mudanças simples e reversíveis, quando permitidas.</p></article>
        <article><div class="emoji">💡</div><h3>Precisa de inspiração</h3><p>Quer organizar as ideias e decidir qual ambiente priorizar.</p></article>
        <article><div class="emoji">🧰</div><h3>Está começando</h3><p>Precisa de uma sequência clara para planejar os primeiros passos.</p></article>
      </div>
    </div></section>


    <section class="fun-zone" id="animacoes"><div class="wrap">
      <div class="section-head"><div class="kicker">UM INTERVALO CRIATIVO</div><h2>Veja uma ideia ganhar forma</h2><p>Pequenas cenas animadas criadas especialmente para esta página — sem clipes, personagens ou músicas protegidas de terceiros.</p></div>
      <div class="motion-grid">
        <article class="motion-card"><div class="motion-scene"><div class="sun"></div><div class="cloud"></div><div class="roof"></div><div class="house-shape"><div class="door"></div><div class="window"></div></div><span class="scene-label">PROJETO • FACHADA</span></div><div class="motion-copy"><h3>Uma fachada renovada</h3><p>Imagine cores, entrada e detalhes transformando a primeira impressão da casa.</p></div></article>
        <article class="motion-card"><div class="motion-scene"><div class="sun"></div><div class="cloud"></div><div class="brick-wall"></div><span class="scene-label">ETAPA • ALVENARIA</span></div><div class="motion-copy"><h3>Construção passo a passo</h3><p>Uma animação ilustrativa mostrando uma parede sendo construída por etapas.</p></div></article>
        <article class="motion-card"><div class="motion-scene"><div class="sun"></div><div class="cloud"></div><div class="crane"></div><div style="position:absolute;bottom:25px;left:0;right:0;height:15px;background:#b5a58b"></div><span class="scene-label">IDEIA • PLANEJAMENTO</span></div><div class="motion-copy"><h3>Do plano à obra</h3><p>Organização, materiais e etapas ajudam a visualizar o projeto antes de começar.</p></div></article>
      </div>
      <p class="smallprint">Estas são animações CSS originais, não vídeos reais de execução. São ilustrações para entretenimento e inspiração.</p>
    </div></section>

    <section style="background:#f0f1e9" id="enquetes"><div class="wrap poll-wrap">
      <div class="poll-intro"><div class="kicker">SUA OPINIÃO CONTA</div><h2>Ajude a escolher o próximo conteúdo!</h2><p>Vote nas enquetes e veja o resultado aqui na página. É rápido e não precisa informar seus dados.</p></div>
      <div style="display:grid;gap:18px">
        <div class="poll-card" data-poll="room">
          <h3>Qual ambiente você renovaria primeiro?</h3><div class="poll-sub">Enquete 01 • Escolha uma opção</div>
          <button class="poll-option" data-choice="Cozinha"><span class="bar"></span><span class="option-text"><span>🍳 Cozinha</span><b class="percent"></b></span></button>
          <button class="poll-option" data-choice="Banheiro"><span class="bar"></span><span class="option-text"><span>🚿 Banheiro</span><b class="percent"></b></span></button>
          <button class="poll-option" data-choice="Fachada"><span class="bar"></span><span class="option-text"><span>🏡 Fachada</span><b class="percent"></b></span></button>
          <button class="poll-option" data-choice="Quintal"><span class="bar"></span><span class="option-text"><span>🌿 Quintal e jardim</span><b class="percent"></b></span></button>
          <div class="poll-status" aria-live="polite"></div><div class="poll-note">Os resultados deste protótipo ficam salvos somente neste navegador.</div>
        </div>
        <div class="poll-card" data-poll="content">
          <h3>Que tipo de vídeo você gostaria de ver?</h3><div class="poll-sub">Enquete 02 • Escolha uma opção</div>
          <button class="poll-option" data-choice="Antes e depois"><span class="bar"></span><span class="option-text"><span>✨ Antes e depois</span><b class="percent"></b></span></button>
          <button class="poll-option" data-choice="Passo a passo"><span class="bar"></span><span class="option-text"><span>🧱 Construção passo a passo</span><b class="percent"></b></span></button>
          <button class="poll-option" data-choice="Decoração econômica"><span class="bar"></span><span class="option-text"><span>🪴 Decoração econômica</span><b class="percent"></b></span></button>
          <div class="poll-status" aria-live="polite"></div><div class="poll-note">A votação é demonstrativa e não é um sistema de pesquisa online compartilhado.</div>
        </div>
      </div>
    </div></section>

    <section id="duvidas" style="background:#f0f1e9"><div class="wrap">
      <div class="section-head"><div class="kicker">ANTES DE COMPRAR</div><h2>Perguntas frequentes</h2></div>
      <div class="faq">
        <details><summary>O que está incluído no guia?</summary><p>São 8 projetos econômicos, com orientações passo a passo, materiais, referências de orçamento, checklists e um plano de 4 fins de semana, conforme a descrição da oferta.</p></details>
        <details><summary>Como faço para comprar?</summary><p>Clique no botão da edição desejada. Você será direcionado à página de pagamento da Kiwify para conferir as condições e concluir a compra.</p></details>
        <details><summary>Como recebo o material?</summary><p>As informações de acesso e entrega são apresentadas pela Kiwify durante e após a compra. Confira seu e-mail e as instruções exibidas na plataforma.</p></details>
        <details><summary>O guia substitui um profissional?</summary><p>Não. O material é educativo e voltado a planejamento e melhorias leves. Serviços elétricos, hidráulicos, gás, estrutura e qualquer atividade de risco devem ser avaliados e executados por profissionais habilitados.</p></details>
      </div>
    </div></section>

    <section class="final"><div class="wrap"><div class="kicker">SEU PRÓXIMO PROJETO COMEÇA COM UMA IDEIA</div><h2>Que tal dar o primeiro passo para deixar sua casa mais do seu jeito?</h2><p>Conheça o guia e escolha a edição ideal para você.</p><a class="btn" href="#guia">VER AS EDIÇÕES DISPONÍVEIS →</a></div></section>
  </main>
  <footer><div class="wrap">
    <div class="foot"><div><strong>CONSTRUÇÕES IMAGINÁVEIS</strong><br>Ideias práticas para transformar seu lar.</div><div>© 2026 Construções Imagináveis</div></div>
    <p class="disclaimer">Conteúdo educativo. Resultados, custos, prazos e adequação variam conforme o imóvel, os materiais e a execução. Este guia não substitui avaliação ou serviço de profissional habilitado para elétrica, hidráulica, gás, estrutura ou outras atividades que exijam qualificação técnica. Imagens ilustrativas.</p>
  </div></footer>

<script>
(function(){
  document.querySelectorAll('[data-poll]').forEach(function(card){
    var poll=card.getAttribute('data-poll');
    var storageKey='ci-poll-'+poll;
    var vote=null;
    try{vote=localStorage.getItem(storageKey)}catch(e){}
    var buttons=[...card.querySelectorAll('.poll-option')];
    function showResults(){
      var totals={};
      buttons.forEach(function(b){totals[b.dataset.choice]=1});
      var sum=buttons.length;
      buttons.forEach(function(b){
        var chosen=b.dataset.choice===vote;
        b.disabled=!!vote;
        b.classList.toggle('selected',chosen);
        b.querySelector('.bar').style.width=(100/sum)+'%';
        b.querySelector('.percent').textContent=chosen?'Seu voto':'';
      });
      card.querySelector('.poll-status').textContent=vote?'Obrigado por participar! Seu voto foi registrado neste navegador.':'';
    }
    buttons.forEach(function(b){
      b.addEventListener('click',function(){
        if(vote)return;
        vote=b.dataset.choice;
        try{localStorage.setItem(storageKey,vote)}catch(e){}
        showResults();
      });
    });
    showResults();
  });
})();
</script>

</body>
</html>