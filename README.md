# halloweedtoken.github.io
[index.html.html](https://github.com/user-attachments/files/23162654/index.html.html)
<!doctype html>
<html lang="fr">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Halloweed — Crypto token</title>
  <meta name="description" content="Halloweed — token communautaire. Découvrez la tokenomics, la roadmap et comment participer.">
  <link rel="icon" href="data:;base64,iVBORw0KGgo="> <!-- remplacer avec votre favicon -->
  <style>
    :root{
      --bg:#0f1724;
      --card:#0b1220;
      --accent1:#9bde7a;
      --accent2:#7fd3ff;
      --glass: rgba(255,255,255,0.04);
      --muted: #9aa4b2;
      --radius:16px;
      --maxw:1100px;
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    }
    *{box-sizing:border-box}
    body{margin:0;background:linear-gradient(180deg,#071028 0%, #071426 60%);color:#e6eef8;min-height:100vh;}
    .container{max-width:var(--maxw);margin:0 auto;padding:28px}

    header{display:flex;align-items:center;justify-content:space-between;padding:10px 0}
    .brand{display:flex;gap:12px;align-items:center}
    .logo{width:56px;height:56px;border-radius:12px;background:linear-gradient(135deg,var(--accent1),var(--accent2));display:flex;align-items:center;justify-content:center;font-weight:700;color:#042;box-shadow:0 6px 18px rgba(0,0,0,0.5)}
    nav{display:flex;gap:14px;align-items:center}
    nav a{color:var(--muted);text-decoration:none;font-weight:600}
    .btn{background:linear-gradient(90deg,var(--accent1),var(--accent2));color:#042;padding:10px 16px;border-radius:12px;text-decoration:none;font-weight:700;display:inline-flex;align-items:center;gap:8px}

    main .hero{display:grid;grid-template-columns:1fr 420px;gap:28px;align-items:center;padding:36px 0}
    .hero .left h1{font-size:40px;margin:0 0 12px;line-height:1.03}
    .hero .left p{color:var(--muted);margin:0 0 18px}
    .ctas{display:flex;gap:12px}
    .card{background:var(--card);border-radius:var(--radius);padding:18px;box-shadow:0 8px 30px rgba(2,6,23,0.6);}
    .stats{display:flex;gap:12px;flex-wrap:wrap}
    .stat{flex:1;min-width:120px;padding:12px;background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));border-radius:12px}
    .stat h3{margin:0;font-size:18px}
    .stat p{margin:6px 0 0;color:var(--muted)}

    section{margin:32px 0}
    .grid-2{display:grid;grid-template-columns:1fr 1fr;gap:18px}
    .tokenomics table{width:100%;border-collapse:collapse}
    .tokenomics th, .tokenomics td{padding:10px;text-align:left;border-bottom:1px dashed rgba(255,255,255,0.03)}

    .roadmap{display:flex;flex-direction:column;gap:12px}
    .roadmap .item{background:var(--glass);padding:12px;border-radius:12px}

    footer{padding:24px 0;color:var(--muted);display:flex;justify-content:space-between;flex-wrap:wrap;gap:12px}

    /* responsive */
    @media (max-width:920px){
      .hero{grid-template-columns:1fr}
      nav{display:none}
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="brand">
        <div class="logo">HW</div>
        <div>
          <div style="font-weight:800">Halloweed</div>
          <div style="font-size:12px;color:var(--muted)">Token communautaire</div>
        </div>
      </div>
      <nav>
        <a href="#about">À propos</a>
        <a href="#tokenomics">Tokenomics</a>
        <a href="#roadmap">Roadmap</a>
        <a href="#contact">Contact</a>
        <a class="btn" href="#buy">Acheter</a>
      </nav>
    </header>

    <main>
      <section class="hero">
        <div class="left">
          <h1>Halloweed — Le token communautaire pour une nouvelle ère verte</h1>
          <p>Halloweed (HW) combine utilité, fun et engagement communautaire. Rejoins la communauté, consulte la tokenomics et participe à la roadmap.</p>
          <div class="ctas">
            <a class="btn" href="#buy">Acheter HW</a>
            <a style="background:transparent;border:1px solid rgba(255,255,255,0.06);padding:10px 14px;border-radius:12px;color:var(--muted);text-decoration:none" href="#whitepaper">Whitepaper</a>
          </div>
          <div style="margin-top:20px;color:var(--muted);font-size:14px">Contrat: <span id="contract">0xREPLACE_WITH_YOUR_CONTRACT</span></div>
        </div>

        <aside class="card">
          <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:12px">
            <div>
              <div style="font-size:12px;color:var(--muted)">Prix (simulé)</div>
              <div style="font-weight:800;font-size:18px">$0.000000</div>
            </div>
            <div style="text-align:right">
              <div style="font-size:12px;color:var(--muted)">Market Cap</div>
              <div style="font-weight:700">—</div>
            </div>
          </div>

          <div class="stats">
            <div class="stat">
              <h3>Total supply</h3>
              <p id="supply">1,000,000,000 HW</p>
            </div>
            <div class="stat">
              <h3>Burned</h3>
              <p>10% initial burn</p>
            </div>
            <div class="stat">
              <h3>Liquidity</h3>
              <p>Locked 12 months</p>
            </div>
          </div>

          <div style="margin-top:14px;display:flex;gap:8px">
            <a class="btn" href="#buy">Buy on DEX</a>
            <a style="padding:10px 12px;border-radius:10px;background:transparent;border:1px solid rgba(255,255,255,0.04);color:var(--muted);text-decoration:none" href="#explorer">Explorer</a>
          </div>
        </aside>
      </section>

      <section id="about" class="card">
        <h2>À propos de Halloweed</h2>
        <p style="color:var(--muted)">Halloweed est un token créé pour soutenir des projets verts, des événements communautaires et des airdrops pour holders. Ce site est une vitrine — remplacez les informations ci‑dessous par vos données officielles (contrat, liens, whitepaper).</p>

        <div class="grid-2" style="margin-top:18px">
          <div>
            <h3>Vision</h3>
            <p style="color:var(--muted)">Construire une communauté engagée autour d'initiatives durables et de divertissement crypto.</p>
          </div>
          <div>
            <h3>Utilité</h3>
            <ul style="color:var(--muted);"><li>Staking</li><li>Récompenses communautaires</li><li>Partenariats événementiels</li></ul>
          </div>
        </div>
      </section>

      <section id="tokenomics" class="card tokenomics">
        <h2>Tokenomics</h2>
        <table>
          <thead>
            <tr><th>Élément</th><th>Détails</th></tr>
          </thead>
          <tbody>
            <tr><td>Total Supply</td><td id="tokSupply">1,000,000,000 HW</td></tr>
            <tr><td>Initial Burn</td><td>100,000,000 HW (10%)</td></tr>
            <tr><td>Liquidity</td><td>50% locked</td></tr>
            <tr><td>Dev & Marketing</td><td>10%</td></tr>
            <tr><td>Community Rewards</td><td>30%</td></tr>
          </tbody>
        </table>
      </section>

      <section id="roadmap" class="card">
        <h2>Roadmap</h2>
        <div class="roadmap">
          <div class="item"><strong>Phase 1</strong> — Lancement, listing DEX, site et whitepaper</div>
          <div class="item"><strong>Phase 2</strong> — Airdrops, partenariats, campagnes sociales</div>
          <div class="item"><strong>Phase 3</strong> — Staking, évènements réels, liste CEX (objectif)</div>
        </div>
      </section>

      <section id="team" class="card">
        <h2>Équipe & Contacts</h2>
        <p style="color:var(--muted)">Renseignez ici les pseudonymes des fondateurs, liens (Twitter, Discord) et adresse e‑mail pour contact.</p>
        <div style="display:flex;gap:12px;margin-top:12px;flex-wrap:wrap">
          <div style="padding:12px;background:var(--glass);border-radius:12px;min-width:200px">
            <div style="font-weight:700">Fondateur 1</div>
            <div style="color:var(--muted);font-size:13px">@founder1</div>
          </div>
          <div style="padding:12px;background:var(--glass);border-radius:12px;min-width:200px">
            <div style="font-weight:700">Communauté</div>
            <div style="color:var(--muted);font-size:13px">Discord / Telegram</div>
          </div>
        </div>
      </section>

      <section id="contact" class="card">
        <h2>Contact</h2>
        <p style="color:var(--muted)">Pour partenariats, médias et questions: <strong>contact@halloweed.example</strong> (remplacer par votre e‑mail)</p>
      </section>

      <section id="whitepaper" class="card">
        <h2>Whitepaper (extrait)</h2>
        <p style="color:var(--muted)">Ajoutez votre whitepaper complet ici ou fournissez un lien de téléchargement. Exemple: objectifs, mécanismes de token, sécurité, audits.</p>
      </section>

      <section id="buy" class="card">
        <h2>Acheter Halloweed</h2>
        <p style="color:var(--muted)">Pour acheter: copiez l'adresse de contrat ci‑dessus et utilisez un DEX (ex: Uniswap/PancakeSwap selon la blockchain). Remplacez l'adresse du contrat dans le site avec votre adresse officielle avant de communiquer.</p>
        <p style="color:#ffcc66;font-weight:700">Important: n'envoyez jamais directement d'ETH/BNB à une adresse sans vérifier le contrat et les instructions officielles.</p>
      </section>

    </main>

    <footer>
      <div>© Halloweed — Tous droits réservés</div>
      <div style="display:flex;gap:10px;align-items:center">
        <a href="#" style="color:var(--muted);text-decoration:none">Twitter</a>
        <a href="#" style="color:var(--muted);text-decoration:none">Discord</a>
        <a href="#" style="color:var(--muted);text-decoration:none">Explorer</a>
      </div>
    </footer>
  </div>

  <script>
    // Exemple simple pour permettre modification facile
    const REPLACE_CONTRACT = '0xREPLACE_WITH_YOUR_CONTRACT';
    document.getElementById('contract').textContent = REPLACE_CONTRACT;
    document.getElementById('supply').textContent = '1,000,000,000 HW';
    document.getElementById('tokSupply').textContent = '1,000,000,000 HW';

    // Small clipboard helper
    document.getElementById('contract').addEventListener('click', async ()=>{
      try{
        await navigator.clipboard.writeText(REPLACE_CONTRACT);
        alert('Adresse copiée dans le presse‑papier');
      }catch(e){alert('Impossible de copier — copiez manuellement')}
    })
  </script>
</body>
</html>
