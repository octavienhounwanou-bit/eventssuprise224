<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Events Surprise 224 - Conakry</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;600;700&family=Jost:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
:root{--gold:#C9A84C;--gold2:#F0D47A;--dark:#120E05;--dark2:#1E1608;--cream:#FFF9EE;--text:#3a2e18;}
*{margin:0;padding:0;box-sizing:border-box;}
html{scroll-behavior:smooth;}
body{font-family:'Jost',sans-serif;background:var(--cream);color:var(--text);overflow-x:hidden;}
nav{position:fixed;top:0;width:100%;z-index:1000;background:rgba(18,14,5,0.97);border-bottom:1px solid rgba(201,168,76,0.2);display:flex;align-items:center;justify-content:space-between;padding:12px 40px;}
.nav-brand{display:flex;align-items:center;gap:10px;}
.nav-logo{width:44px;height:44px;border-radius:50%;background:var(--gold);display:flex;align-items:center;justify-content:center;font-size:1.3rem;border:2px solid var(--gold2);}
.nav-brand span{font-family:'Cormorant Garamond',serif;font-size:1.15rem;color:var(--gold2);font-weight:600;}
.nav-links a{color:rgba(255,255,255,0.75);text-decoration:none;margin-left:22px;font-size:0.82rem;font-weight:500;letter-spacing:1px;text-transform:uppercase;transition:color 0.2s;}
.nav-links a:hover{color:var(--gold);}
.nav-cta{background:var(--gold)!important;color:var(--dark)!important;padding:8px 20px;border-radius:6px;font-weight:700!important;}
.hero{min-height:100vh;background:linear-gradient(160deg,#120E05 0%,#1E1608 40%,#2C1A06 100%);display:flex;align-items:center;justify-content:center;text-align:center;padding:120px 20px 80px;position:relative;overflow:hidden;}
.hero::before{content:'';position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);width:600px;height:600px;background:radial-gradient(circle,rgba(201,168,76,0.12) 0%,transparent 65%);border-radius:50%;}
.hero-content{position:relative;z-index:2;max-width:680px;}
.hero-icon{width:100px;height:100px;border-radius:50%;background:linear-gradient(135deg,var(--gold),var(--gold2));display:flex;align-items:center;justify-content:center;font-size:2.5rem;margin:0 auto 24px;border:3px solid rgba(255,255,255,0.2);box-shadow:0 0 40px rgba(201,168,76,0.3);}
.badge{display:inline-block;background:rgba(201,168,76,0.15);color:var(--gold);border:1px solid rgba(201,168,76,0.4);border-radius:100px;padding:6px 20px;font-size:0.72rem;letter-spacing:3px;text-transform:uppercase;font-weight:600;margin-bottom:20px;}
h1{font-family:'Cormorant Garamond',serif;font-size:clamp(3rem,9vw,5.5rem);color:var(--gold2);line-height:1;margin-bottom:8px;font-weight:700;}
.hero h2{font-family:'Cormorant Garamond',serif;font-size:clamp(1.3rem,4vw,2rem);color:rgba(255,255,255,0.55);font-weight:400;margin-bottom:20px;font-style:italic;}
.hero p{color:rgba(255,255,255,0.65);font-size:1.05rem;line-height:1.8;max-width:480px;margin:0 auto 40px;}
.hero-btns{display:flex;gap:14px;justify-content:center;flex-wrap:wrap;}
.btn-wa{background:#25D366;color:white;padding:14px 28px;border-radius:8px;font-weight:700;font-size:0.9rem;text-decoration:none;display:inline-flex;align-items:center;gap:8px;transition:transform 0.2s;box-shadow:0 4px 20px rgba(37,211,102,0.4);}
.btn-wa:hover{transform:translateY(-3px);}
.btn-gold{background:var(--gold);color:var(--dark);padding:14px 28px;border-radius:8px;font-weight:700;font-size:0.9rem;text-decoration:none;display:inline-flex;align-items:center;gap:8px;transition:transform 0.2s;box-shadow:0 4px 20px rgba(201,168,76,0.4);}
.btn-gold:hover{transform:translateY(-3px);}
.btn-outline{background:transparent;color:var(--gold2);padding:14px 28px;border-radius:8px;font-weight:600;font-size:0.9rem;text-decoration:none;border:1px solid rgba(201,168,76,0.4);transition:background 0.2s;}
.btn-outline:hover{background:rgba(201,168,76,0.1);}
.stats{display:flex;gap:40px;justify-content:center;margin-top:56px;flex-wrap:wrap;}
.stat-num{font-family:'Cormorant Garamond',serif;font-size:2.8rem;color:var(--gold);font-weight:700;line-height:1;}
.stat-label{color:rgba(255,255,255,0.4);font-size:0.75rem;margin-top:4px;letter-spacing:1px;}
.banner{background:var(--gold);padding:15px 40px;display:flex;align-items:center;justify-content:center;gap:16px;flex-wrap:wrap;}
.banner strong{color:var(--dark);font-size:0.92rem;}
.banner a{background:var(--dark);color:var(--gold);padding:7px 18px;border-radius:6px;font-weight:700;text-decoration:none;font-size:0.85rem;}
section{padding:80px 40px;}
.tag{font-size:0.7rem;font-weight:700;letter-spacing:4px;text-transform:uppercase;color:var(--gold);margin-bottom:10px;}
.title{font-family:'Cormorant Garamond',serif;font-size:clamp(2rem,5vw,3rem);margin-bottom:14px;line-height:1.1;}
.sub{color:#7a6540;font-size:1rem;line-height:1.7;max-width:500px;}
/* SERVICES */
.services-bg{background:var(--dark2);}
.services-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:20px;margin-top:50px;}
.s-card{background:rgba(255,255,255,0.04);border:1px solid rgba(201,168,76,0.15);border-radius:16px;padding:28px;text-align:center;transition:transform 0.3s,border-color 0.3s;}
.s-card:hover{transform:translateY(-6px);border-color:rgba(201,168,76,0.4);}
.s-icon{font-size:2.5rem;margin-bottom:14px;}
.s-card h3{font-family:'Cormorant Garamond',serif;font-size:1.1rem;color:var(--gold2);margin-bottom:8px;}
.s-card p{color:rgba(255,255,255,0.55);font-size:0.87rem;line-height:1.6;}
.prix{display:inline-block;background:var(--gold);color:var(--dark);padding:4px 14px;border-radius:100px;font-size:0.75rem;font-weight:700;margin-top:10px;}
/* POURQUOI */
.why-grid{display:grid;grid-template-columns:1fr 1fr;gap:50px;align-items:center;margin-top:20px;}
.why-features{display:flex;flex-direction:column;gap:20px;margin-top:36px;}
.why-item{display:flex;gap:14px;align-items:flex-start;}
.why-icon{width:46px;height:46px;min-width:46px;background:linear-gradient(135deg,var(--gold),#8B6914);border-radius:12px;display:flex;align-items:center;justify-content:center;font-size:1.2rem;}
.why-item h4{font-weight:700;margin-bottom:4px;}
.why-item p{color:#7a6540;font-size:0.88rem;line-height:1.5;}
.why-visual{background:linear-gradient(135deg,var(--dark),var(--dark2));border-radius:24px;padding:40px;display:flex;flex-direction:column;gap:18px;border:1px solid rgba(201,168,76,0.2);}
.review{background:rgba(201,168,76,0.08);border-radius:12px;padding:20px;border:1px solid rgba(201,168,76,0.15);}
.stars{color:var(--gold);font-size:1rem;margin-bottom:10px;}
.review p{color:rgba(255,255,255,0.8);font-size:0.87rem;line-height:1.6;font-style:italic;}
.review .nom{color:var(--gold);font-size:0.78rem;margin-top:10px;font-weight:600;}
/* CONTACT */
.contact-bg{background:var(--dark);}
.contact-grid{display:grid;grid-template-columns:1fr 1fr;gap:60px;margin-top:50px;}
.citem{display:flex;gap:14px;align-items:center;margin-bottom:20px;}
.cicon{width:48px;height:48px;min-width:48px;background:rgba(201,168,76,0.1);border-radius:12px;display:flex;align-items:center;justify-content:center;font-size:1.2rem;border:1px solid rgba(201,168,76,0.25);}
.citem h4{color:var(--gold);font-size:0.7rem;text-transform:uppercase;letter-spacing:2px;}
.citem p,.citem a{color:white;font-weight:600;font-size:0.9rem;text-decoration:none;}
.horaires{background:rgba(201,168,76,0.07);border:1px solid rgba(201,168,76,0.2);border-radius:14px;padding:20px;margin-top:10px;}
.horaires h4{color:var(--gold);font-size:0.7rem;text-transform:uppercase;letter-spacing:2px;margin-bottom:12px;}
.hrow{display:flex;justify-content:space-between;color:rgba(255,255,255,0.65);font-size:0.87rem;padding:5px 0;border-bottom:1px solid rgba(255,255,255,0.05);}
.hrow:last-child{border:none;}
.ferme{color:#ff6b6b!important;}
form{display:flex;flex-direction:column;gap:13px;}
form input,form textarea,form select{background:rgba(255,255,255,0.06);border:1px solid rgba(255,255,255,0.12);border-radius:10px;padding:13px 16px;color:white;font-family:'Jost',sans-serif;font-size:0.9rem;outline:none;transition:border-color 0.2s;}
form input::placeholder,form textarea::placeholder{color:rgba(255,255,255,0.35);}
form input:focus,form textarea:focus{border-color:var(--gold);}
form select{color:rgba(255,255,255,0.6);}
form select option{background:var(--dark2);}
form textarea{min-height:100px;resize:vertical;}
form button{background:var(--gold);color:var(--dark);border:none;padding:15px;border-radius:10px;font-size:0.95rem;font-weight:700;cursor:pointer;font-family:'Jost',sans-serif;transition:opacity 0.2s;}
form button:hover{opacity:0.9;}
footer{background:#0a0704;padding:30px 40px;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:16px;border-top:1px solid rgba(201,168,76,0.12);}
.f-brand{display:flex;align-items:center;gap:10px;}
.f-icon{width:38px;height:38px;border-radius:50%;background:var(--gold);display:flex;align-items:center;justify-content:center;font-size:1rem;}
.f-brand span{font-family:'Cormorant Garamond',serif;color:var(--gold);font-size:1rem;}
footer p{color:rgba(255,255,255,0.3);font-size:0.8rem;}
.float-wa{position:fixed;bottom:26px;right:20px;z-index:500;background:#25D366;color:white;border-radius:50px;padding:12px 20px;font-weight:700;text-decoration:none;font-size:0.88rem;box-shadow:0 6px 24px rgba(37,211,102,0.5);display:flex;align-items:center;gap:7px;animation:pw 2s infinite;}
.float-call{position:fixed;bottom:82px;right:20px;z-index:500;background:var(--gold);color:var(--dark);border-radius:50px;padding:12px 20px;font-weight:700;text-decoration:none;font-size:0.88rem;box-shadow:0 6px 24px rgba(201,168,76,0.4);display:flex;align-items:center;gap:7px;}
@keyframes pw{0%,100%{box-shadow:0 6px 24px rgba(37,211,102,0.5);}50%{box-shadow:0 6px 36px rgba(37,211,102,0.8);}}
@media(max-width:768px){nav{padding:12px 18px;}.nav-links a:not(.nav-cta){display:none;}section{padding:55px 18px;}.hero{padding:100px 18px 55px;}.why-grid,.contact-grid{grid-template-columns:1fr;}footer{flex-direction:column;text-align:center;}}
</style>
</head>
<body>

<nav>
  <div class="nav-brand">
    <div class="nav-logo">&#127873;</div>
    <span>Events Surprise 224</span>
  </div>
  <div class="nav-links">
    <a href="#services">Services</a>
    <a href="#pourquoi">Pourquoi nous</a>
    <a href="#contact">Contact</a>
    <a href="https://wa.me/224626542358?text=Bonjour%20Events%20Surprise%20224!" class="nav-cta" target="_blank">&#128172; WhatsApp</a>
  </div>
</nav>

<section class="hero">
  <div class="hero-content">
    <div class="hero-icon">&#127873;</div>
    <div class="badge">&#127881; Conakry, Guin&eacute;e</div>
    <h1>Events Surprise</h1>
    <div class="hero h2" style="font-family:'Cormorant Garamond',serif;font-size:clamp(1.3rem,4vw,2rem);color:rgba(255,255,255,0.55);font-weight:400;margin-bottom:20px;font-style:italic;">224 &mdash; Petit Simbayah</div>
    <p>Nous cr&eacute;ons des moments inoubliables pour vos anniversaires, demandes en mariage et &eacute;v&eacute;nements surprise &agrave; Conakry.</p>
    <div class="hero-btns">
      <a href="https://wa.me/224626542358?text=Bonjour%20Events%20Surprise%20224%2C%20je%20voudrais%20commander!" class="btn-wa" target="_blank">&#128172; Commander sur WhatsApp</a>
      <a href="tel:+224626542358" class="btn-gold">&#128222; Appeler</a>
      <a href="#services" class="btn-outline">Voir nos produits</a>
    </div>
    <div class="stats">
      <div class="stat"><div class="stat-num">500+</div><div class="stat-label">Clients heureux</div></div>
      <div class="stat"><div class="stat-num">3+</div><div class="stat-label">Ans d&apos;exp&eacute;rience</div></div>
      <div class="stat"><div class="stat-num">100%</div><div class="stat-label">Satisfaction</div></div>
    </div>
  </div>
</section>

<div class="banner">
  <strong>&#127873; Livraison disponible &agrave; Conakry &mdash; Planifiez votre surprise maintenant !</strong>
  <a href="https://wa.me/224626542358" target="_blank">Commander</a>
</div>

<section class="services-bg" id="services">
  <div class="tag">Nos produits &amp; services</div>
  <div class="title" style="color:#F0D47A">Ce Que Nous Offrons</div>
  <div class="sub" style="color:rgba(255,255,255,0.5)">Des cadeaux uniques con&ccedil;us avec soin pour chaque occasion sp&eacute;ciale.</div>
  <div class="services-grid">
    <div class="s-card"><div class="s-icon">&#127874;</div><h3>Anniversaire Surprise</h3><p>Organisation compl&egrave;te d&apos;anniversaires surprises inoubliables.</p><span class="prix">Sur devis</span></div>
    <div class="s-card"><div class="s-icon">&#127873;</div><h3>Box Homme</h3><p>Box cadeau luxe avec parfum, chemise, portefeuille et surprises.</p><span class="prix">&agrave; partir de 300.000 FG</span></div>
    <div class="s-card"><div class="s-icon">&#127859;</div><h3>G&acirc;teau d&apos;Anniversaire</h3><p>G&acirc;teaux personnalis&eacute;s avec pr&eacute;nom et d&eacute;coration sur mesure.</p><span class="prix">&agrave; partir de 150.000 FG</span></div>
    <div class="s-card"><div class="s-icon">&#127800;</div><h3>Bouquet de Fleurs</h3><p>Bouquets de roses et fleurs fra&icirc;ches pour toutes occasions.</p><span class="prix">220.000 FG</span></div>
    <div class="s-card"><div class="s-icon">&#127851;</div><h3>Box de Chocolat</h3><p>Box gourmande de chocolats premium pr&eacute;sent&eacute;e avec &eacute;l&eacute;gance.</p><span class="prix">350.000 FG</span></div>
    <div class="s-card"><div class="s-icon">&#127880;</div><h3>Bouquet au Chocolat</h3><p>Bouquet original compos&eacute; de chocolats d&eacute;cor&eacute;s comme des fleurs.</p><span class="prix">Sur devis</span></div>
    <div class="s-card"><div class="s-icon">&#127826;</div><h3>Panier de Fruits</h3><p>Paniers de fruits frais et gourmands, id&eacute;aux comme cadeau sain.</p><span class="prix">Sur devis</span></div>
    <div class="s-card"><div class="s-icon">&#128247;</div><h3>Bouquet Photo &amp; Fleurs</h3><p>Bouquet unique m&eacute;langeant photos personnalis&eacute;es et fleurs naturelles.</p><span class="prix">Sur devis</span></div>
  </div>
</section>

<section id="pourquoi">
  <div class="why-grid">
    <div>
      <div class="tag">Pourquoi nous choisir</div>
      <div class="title">Des Moments<br>Magiques</div>
      <div class="sub">Nous mettons tout notre c&oelig;ur pour cr&eacute;er des surprises qui marquent &agrave; jamais.</div>
      <div class="why-features">
        <div class="why-item"><div class="why-icon">&#10024;</div><div><h4>Cr&eacute;ativit&eacute; unique</h4><p>Chaque &eacute;v&eacute;nement est unique et personnalis&eacute; selon vos envies.</p></div></div>
        <div class="why-item"><div class="why-icon">&#128666;</div><div><h4>Livraison &agrave; Conakry</h4><p>Nous livrons vos cadeaux partout &agrave; Conakry rapidement.</p></div></div>
        <div class="why-item"><div class="why-icon">&#128176;</div><div><h4>Prix abordables</h4><p>Des cadeaux de qualit&eacute; &agrave; des prix accessibles pour tous.</p></div></div>
        <div class="why-item"><div class="why-icon">&#128140;</div><div><h4>Satisfaction garantie</h4><p>Votre bonheur est notre priorit&eacute; absolue.</p></div></div>
      </div>
    </div>
    <div class="why-visual">
      <div class="review"><div class="stars">&#9733;&#9733;&#9733;&#9733;&#9733;</div><p>&ldquo;J&apos;ai command&eacute; une surprise anniversaire pour ma femme. Tout &eacute;tait parfait, elle &eacute;tait aux larmes de joie !&rdquo;</p><div class="nom">&mdash; Mamadou D., Conakry</div></div>
      <div class="review"><div class="stars">&#9733;&#9733;&#9733;&#9733;&#9733;</div><p>&ldquo;La box homme &eacute;tait magnifique ! Tr&egrave;s bien pr&eacute;sent&eacute;e, produits de qualit&eacute;. Je recommande vivement !&rdquo;</p><div class="nom">&mdash; Fatoumata K., Conakry</div></div>
      <div class="review"><div class="stars">&#9733;&#9733;&#9733;&#9733;&#9733;</div><p>&ldquo;Service professionnel et livraison rapide. Le bouquet &eacute;tait superbe. Merci Events Surprise 224 !&rdquo;</p><div class="nom">&mdash; Ibrahim B., Conakry</div></div>
    </div>
  </div>
</section>

<section class="contact-bg" id="contact">
  <div class="tag">Nous contacter</div>
  <div class="title" style="color:#F0D47A">Passez votre Commande</div>
  <div class="sub" style="color:rgba(255,255,255,0.5)">Contactez-nous pour planifier votre &eacute;v&eacute;nement surprise ou passer une commande.</div>
  <div class="contact-grid">
    <div>
      <div class="citem"><div class="cicon">&#128172;</div><div><h4>WhatsApp</h4><p><a href="https://wa.me/224626542358" target="_blank">+224 626 54 23 58</a></p></div></div>
      <div class="citem"><div class="cicon">&#128222;</div><div><h4>T&eacute;l&eacute;phone</h4><p><a href="tel:+224626542358">+224 626 54 23 58</a></p></div></div>
      <div class="citem"><div class="cicon">&#9993;</div><div><h4>Email</h4><p><a href="mailto:etslucolas@gmail.com">etslucolas@gmail.com</a></p></div></div>
      <div class="citem"><div class="cicon">&#128205;</div><div><h4>Adresse</h4><p>Petit Simbayah, Escalier Garage, Conakry</p></div></div>
      <div class="horaires">
        <h4>Horaires</h4>
        <div class="hrow"><span>Lundi &mdash; Vendredi</span><span>10h &mdash; 22h</span></div>
        <div class="hrow"><span>Samedi</span><span>10h &mdash; 21h</span></div>
        <div class="hrow"><span>Dimanche</span><span class="ferme">Ferm&eacute;</span></div>
      </div>
    </div>
    <form onsubmit="submit(event)">
      <input type="text" placeholder="Votre nom complet" required>
      <input type="tel" placeholder="Votre num&eacute;ro WhatsApp" required>
      <input type="email" placeholder="Votre email (optionnel)">
      <select><option value="" disabled selected>Type de commande</option><option>Anniversaire Surprise</option><option>Box Homme</option><option>G&acirc;teau d&apos;anniversaire</option><option>Bouquet de fleurs</option><option>Box de Chocolat</option><option>Bouquet au Chocolat</option><option>Panier de Fruits</option><option>Bouquet Photo &amp; Fleurs</option><option>Autre</option></select>
      <input type="text" placeholder="Date souhait&eacute;e (ex: 25 F&eacute;vrier 2026)">
      <textarea placeholder="D&eacute;crivez votre &eacute;v&eacute;nement, budget, d&eacute;tails..."></textarea>
      <button type="submit">&#127873; Envoyer ma commande</button>
    </form>
  </div>
</section>

<footer>
  <div class="f-brand"><div class="f-icon">&#127873;</div><span>Events Surprise 224</span></div>
  <p>&copy; 2026 Events Surprise 224 &mdash; Conakry, Guin&eacute;e</p>
  <p style="color:rgba(255,255,255,0.2);font-size:0.75rem;">Services &eacute;v&eacute;nementiels &middot; Anniversaire &middot; Cadeaux</p>
</footer>

<a href="https://wa.me/224626542358?text=Bonjour%20Events%20Surprise%20224%2C%20je%20voudrais%20commander!" class="float-wa" target="_blank">&#128172; WhatsApp</a>
<a href="tel:+224626542358" class="float-call">&#128222; Appeler</a>

<script>
function submit(e){
  e.preventDefault();
  const btn=e.target.querySelector('button');
  btn.textContent='&#10003; Commande envoy&eacute;e !';
  btn.style.background='#22c55e';
  setTimeout(()=>{btn.innerHTML='&#127873; Envoyer ma commande';btn.style.background='';e.target.reset();},3000);
}
document.querySelectorAll('a[href^="#"]').forEach(a=>{
  a.addEventListener('click',e=>{e.preventDefault();document.querySelector(a.getAttribute('href'))?.scrollIntoView({behavior:'smooth'});});
});
</script>
</body>
</html>
