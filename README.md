# trending-stickers-
Come and choose your favourite one oi
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>🔥 Trending Stickers</title>
<link rel="manifest" href="manifest.json">
<meta name="theme-color" content="#ff6b9d">
<style>
  :root {
    --bg: #0a0a12;
    --card-bg: #12121f;
    --card-bg-hover: #1a1a2e;
    --accent: #ff6b9d;
    --accent-2: #c084fc;
    --accent-3: #60a5fa;
    --gold: #ffd700;
    --text: #e2e8f0;
    --text-dim: #64748b;
    --border: #1e1e3a;
    --success: #34d399;
    --warning: #fbbf24;
    --danger: #f87171;
    --premium: linear-gradient(135deg, #ffd700, #ffaa00);
  }
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; background: var(--bg); color: var(--text); min-height: 100vh; }
  .app-container { max-width: 1200px; margin: 0 auto; padding: 16px; }
  .header { text-align: center; padding: 30px 16px 20px; position: relative; }
  .header h1 { font-size: 2.4rem; font-weight: 800; background: linear-gradient(135deg, var(--accent), var(--accent-2), var(--accent-3)); -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text; margin-bottom: 8px; }
  .header p { color: var(--text-dim); font-size: 1rem; }
  .header-actions { display: flex; justify-content: center; gap: 12px; margin-top: 16px; flex-wrap: wrap; }
  .btn-premium { padding: 10px 24px; border-radius: 30px; border: none; background: var(--premium); color: #1a1a2e; font-weight: 700; font-size: 0.9rem; cursor: pointer; transition: all 0.3s; display: flex; align-items: center; gap: 6px; }
  .btn-premium:hover { transform: scale(1.05); box-shadow: 0 4px 20px rgba(255,215,0,0.3); }
  .btn-coins { padding: 10px 20px; border-radius: 30px; border: 1px solid var(--border); background: var(--card-bg); color: var(--text); font-weight: 600; font-size: 0.9rem; cursor: pointer; transition: all 0.3s; display: flex; align-items: center; gap: 6px; }
  .btn-coins:hover { background: var(--card-bg-hover); }
  .btn-coins .coin-icon { color: var(--gold); font-size: 1.1rem; }
  .coins-bar { position: fixed; top: 16px; right: 16px; background: var(--card-bg); border: 1px solid var(--border); border-radius: 30px; padding: 8px 16px; display: flex; align-items: center; gap: 6px; z-index: 50; font-weight: 700; font-size: 0.9rem; }
  .coins-bar .coin { color: var(--gold); font-size: 1.1rem; }
  .ad-banner { background: linear-gradient(135deg, #1a1a2e, #2d1b4e); border: 1px dashed var(--border); border-radius: 16px; padding: 16px 20px; margin: 16px 0; display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 12px; position: relative; overflow: hidden; }
  .ad-banner::before { content: 'AD'; position: absolute; top: 4px; left: 8px; font-size: 0.6rem; color: var(--text-dim); font-weight: 700; letter-spacing: 1px; }
  .ad-text { display: flex; align-items: center; gap: 12px; }
  .ad-text .ad-emoji { font-size: 2rem; }
  .ad-text div { font-size: 0.9rem; }
  .ad-text div strong { color: var(--accent); }
  .ad-btn { padding: 8px 18px; border-radius: 8px; border: none; background: var(--accent); color: white; font-weight: 600; font-size: 0.8rem; cursor: pointer; transition: all 0.3s; }
  .ad-btn:hover { transform: scale(1.05); }
  .controls { display: flex; gap: 10px; margin: 16px 0 20px; flex-wrap: wrap; align-items: center; justify-content: center; }
  .search-box { position: relative; flex: 1; min-width: 260px; max-width: 450px; }
  .search-box input { width: 100%; padding: 12px 16px 12px 44px; border-radius: 12px; border: 1px solid var(--border); background: var(--card-bg); color: var(--text); font-size: 0.95rem; outline: none; transition: all 0.3s; }
  .search-box input:focus { border-color: var(--accent); }
  .search-box svg { position: absolute; left: 14px; top: 50%; transform: translateY(-50%); color: var(--text-dim); }
  .filter-tabs { display: flex; gap: 6px; flex-wrap: wrap; justify-content: center; }
  .filter-tab { padding: 8px 16px; border-radius: 10px; border: 1px solid var(--border); background: var(--card-bg); color: var(--text-dim); cursor: pointer; font-size: 0.85rem; font-weight: 500; transition: all 0.3s; }
  .filter-tab:hover { background: var(--card-bg-hover); color: var(--text); }
  .filter-tab.active { background: linear-gradient(135deg, var(--accent), var(--accent-2)); color: white; border-color: transparent; }
  .category-pills { display: flex; gap: 8px; overflow-x: auto; padding: 8px 0; margin-bottom: 16px; scrollbar-width: none; }
  .category-pills::-webkit-scrollbar { display: none; }
  .cat-pill { padding: 8px 16px; border-radius: 24px; border: 1px solid var(--border); background: var(--card-bg); color: var(--text-dim); cursor: pointer; font-size: 0.85rem; white-space: nowrap; transition: all 0.3s; display: flex; align-items: center; gap: 5px; }
  .cat-pill:hover { background: var(--card-bg-hover); color: var(--text); }
  .cat-pill.active { background: linear-gradient(135deg, var(--accent-3), var(--accent-2)); color: white; border-color: transparent; }
  .cat-pill .cat-emoji { font-size: 1rem; }
  .section-title { font-size: 1.3rem; font-weight: 700; margin: 24px 0 14px; display: flex; align-items: center; gap: 8px; }
  .section-title .icon { font-size: 1.2rem; }
  .trending-badge { background: linear-gradient(135deg, var(--warning), #f59e0b); color: #1a1a2e; padding: 2px 10px; border-radius: 20px; font-size: 0.65rem; font-weight: 700; margin-left: auto; }
  .premium-badge { background: var(--premium); color: #1a1a2e; padding: 2px 10px; border-radius: 20px; font-size: 0.65rem; font-weight: 700; margin-left: auto; }
  .sticker-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(180px, 1fr)); gap: 14px; margin-bottom: 30px; }
  .sticker-card { background: var(--card-bg); border-radius: 14px; border: 1px solid var(--border); overflow: hidden; cursor: pointer; transition: all 0.3s ease; position: relative; }
  .sticker-card:hover { transform: translateY(-4px); border-color: var(--accent); box-shadow: 0 8px 30px rgba(255,107,157,0.12); }
  .sticker-card.premium-card { border: 1px solid rgba(255,215,0,0.3); }
  .sticker-card.premium-card:hover { border-color: var(--gold); box-shadow: 0 8px 30px rgba(255,215,0,0.15); }
  .sticker-card .lock { position: absolute; top: 8px; left: 8px; width: 28px; height: 28px; border-radius: 50%; background: rgba(0,0,0,0.7); display: flex; align-items: center; justify-content: center; font-size: 0.8rem; z-index: 2; color: var(--gold); }
  .sticker-card .fav-btn { position: absolute; top: 8px; right: 8px; width: 28px; height: 28px; border-radius: 50%; background: rgba(0,0,0,0.5); border: none; color: var(--text-dim); cursor: pointer; display: flex; align-items: center; justify-content: center; transition: all 0.3s; z-index: 2; font-size: 0.8rem; }
  .sticker-card .fav-btn:hover { background: rgba(255,107,157,0.3); color: var(--accent); }
  .sticker-card .fav-btn.liked { color: var(--accent); background: rgba(255,107,157,0.2); }
  .sticker-preview { height: 130px; display: flex; align-items: center; justify-content: center; background: linear-gradient(135deg, #12121f, #1a1a2e); position: relative; overflow: hidden; }
  .sticker-preview::before { content: ''; position: absolute; inset: 0; background: radial-gradient(circle at 30% 30%, rgba(255,107,157,0.06), transparent 60%); }
  .sticker-emoji { font-size: 3.5rem; filter: drop-shadow(0 4px 12px rgba(0,0,0,0.3)); transition: transform 0.3s; }
  .sticker-card:hover .sticker-emoji { transform: scale(1.12) rotate(-3deg); }
  .sticker-count { position: absolute; bottom: 6px; right: 10px; background: rgba(0,0,0,0.6); padding: 2px 8px; border-radius: 10px; font-size: 0.7rem; color: var(--text-dim); }
  .sticker-info { padding: 12px 14px; }
  .sticker-name { font-weight: 700; font-size: 0.9rem; margin-bottom: 3px; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
  .sticker-author { color: var(--text-dim); font-size: 0.75rem; margin-bottom: 8px; }
  .sticker-meta { display: flex; justify-content: space-between; align-items: center; }
  .sticker-downloads { display: flex; align-items: center; gap: 3px; color: var(--text-dim); font-size: 0.75rem; }
  .price-tag { display: flex; align-items: center; gap: 4px; font-weight: 700; font-size: 0.85rem; }
  .price-tag.free { color: var(--success); }
  .price-tag.paid { color: var(--gold); }
  .price-tag .coin { font-size: 0.9rem; }
  .download-btn { padding: 5px 12px; border-radius: 8px; border: none; background: linear-gradient(135deg, var(--accent), var(--accent-2)); color: white; font-size: 0.75rem; font-weight: 600; cursor: pointer; transition: all 0.3s; }
  .download-btn:hover { transform: scale(1.05); }
  .download-btn.downloaded { background: var(--success); }
  .download-btn.locked { background: var(--card-bg-hover); border: 1px solid var(--border); color: var(--text-dim); }
  .modal-overlay { position: fixed; inset: 0; background: rgba(0,0,0,0.85); display: none; align-items: center; justify-content: center; z-index: 100; padding: 16px; backdrop-filter: blur(8px); }
  .modal-overlay.active { display: flex; }
  .modal { background: var(--card-bg); border-radius: 20px; border: 1px solid var(--border); max-width: 480px; width: 100%; max-height: 90vh; overflow-y: auto; position: relative; }
  .modal-close { position: absolute; top: 14px; right: 14px; width: 32px; height: 32px; border-radius: 50%; border: 1px solid var(--border); background: var(--bg); color: var(--text); cursor: pointer; display: flex; align-items: center; justify-content: center; font-size: 1.1rem; transition: all 0.3s; z-index: 10; }
  .modal-close:hover { background: var(--danger); color: white; border-color: var(--danger); }
  .modal-header { padding: 24px 24px 16px; text-align: center; border-bottom: 1px solid var(--border); position: relative; }
  .modal-emoji { font-size: 4rem; margin-bottom: 6px; }
  .modal-title { font-size: 1.3rem; font-weight: 700; }
  .modal-author { color: var(--text-dim); margin-top: 3px; font-size: 0.9rem; }
  .modal-premium-tag { display: inline-block; margin-top: 8px; padding: 4px 14px; border-radius: 20px; background: var(--premium); color: #1a1a2e; font-size: 0.75rem; font-weight: 700; }
  .modal-body { padding: 16px 24px; }
  .modal-stats { display: flex; justify-content: space-around; margin-bottom: 16px; }
  .modal-stat { text-align: center; }
  .modal-stat .val { font-size: 1.3rem; font-weight: 700; color: var(--accent); }
  .modal-stat .lab { font-size: 0.75rem; color: var(--text-dim); }
  .sticker-preview-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 8px; margin-bottom: 16px; }
  .preview-item { aspect-ratio: 1; background: var(--bg); border-radius: 10px; display: flex; align-items: center; justify-content: center; font-size: 1.6rem; border: 1px solid var(--border); transition: all 0.3s; cursor: pointer; }
  .preview-item:hover { border-color: var(--accent); transform: scale(1.08); }
  .preview-item.locked { opacity: 0.4; position: relative; }
  .preview-item.locked::after { content: '🔒'; position: absolute; font-size: 0.8rem; }
  .modal-actions { display: flex; gap: 10px; padding: 0 24px 24px; }
  .modal-actions button { flex: 1; padding: 12px; border-radius: 12px; border: none; font-size: 0.95rem; font-weight: 600; cursor: pointer; transition: all 0.3s; }
  .btn-primary { background: linear-gradient(135deg, var(--accent), var(--accent-2)); color: white; }
  .btn-primary:hover { transform: scale(1.02); box-shadow: 0 8px 25px rgba(255,107,157,0.3); }
  .btn-premium-buy { background: var(--premium); color: #1a1a2e; }
  .btn-premium-buy:hover { transform: scale(1.02); box-shadow: 0 8px 25px rgba(255,215,0,0.3); }
  .btn-secondary { background: var(--bg); color: var(--text); border: 1px solid var(--border) !important; }
  .btn-secondary:hover { background: var(--card-bg-hover); }
  .premium-modal .modal { max-width: 420px; }
  .premium-features { margin: 16px 0; }
  .premium-feature { display: flex; align-items: center; gap: 12px; padding: 10px 0; border-bottom: 1px solid var(--border); }
  .premium-feature:last-child { border-bottom: none; }
  .premium-feature .check { color: var(--gold); font-size: 1.2rem; }
  .premium-plans { display: flex; gap: 10px; margin: 16px 0; }
  .premium-plan { flex: 1; padding: 16px; border-radius: 14px; border: 2px solid var(--border); background: var(--bg); text-align: center; cursor: pointer; transition: all 0.3s; }
  .premium-plan:hover { border-color: var(--accent-2); }
  .premium-plan.selected { border-color: var(--gold); background: rgba(255,215,0,0.05); }
  .premium-plan .plan-name { font-size: 0.85rem; color: var(--text-dim); margin-bottom: 4px; }
  .premium-plan .plan-price { font-size: 1.4rem; font-weight: 800; color: var(--text); }
  .premium-plan .plan-period { font-size: 0.75rem; color: var(--text-dim); }
  .premium-plan .plan-save { font-size: 0.7rem; color: var(--success); font-weight: 600; margin-top: 4px; }
  .coins-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 10px; margin: 16px 0; }
  .coin-option { padding: 16px; border-radius: 14px; border: 2px solid var(--border); background: var(--bg); text-align: center; cursor: pointer; transition: all 0.3s; }
  .coin-option:hover { border-color: var(--gold); }
  .coin-option.selected { border-color: var(--gold); background: rgba(255,215,0,0.05); }
  .coin-option .coin-amount { font-size: 1.5rem; font-weight: 800; color: var(--gold); margin-bottom: 4px; }
  .coin-option .coin-bonus { font-size: 0.75rem; color: var(--success); font-weight: 600; }
  .coin-option .coin-price { font-size: 1rem; font-weight: 700; color: var(--text); margin-top: 6px; }
  .artist-section { background: linear-gradient(135deg, #1a1a2e, #2d1b4e); border-radius: 16px; padding: 20px; margin: 20px 0; border: 1px solid var(--border); text-align: center; }
  .artist-section h3 { font-size: 1.2rem; margin-bottom: 8px; }
  .artist-section p { color: var(--text-dim); font-size: 0.9rem; margin-bottom: 16px; }
  .artist-btn { padding: 12px 28px; border-radius: 12px; border: none; background: linear-gradient(135deg, var(--accent-3), var(--accent-2)); color: white; font-weight: 600; cursor: pointer; transition: all 0.3s; }
  .artist-btn:hover { transform: scale(1.05); box-shadow: 0 8px 25px rgba(96,165,250,0.3); }
  .toast { position: fixed; bottom: 24px; left: 50%; transform: translateX(-50%) translateY(100px); background: var(--card-bg); border: 1px solid var(--border); padding: 12px 24px; border-radius: 12px; color: var(--text); font-weight: 500; z-index: 200; opacity: 0; transition: all 0.4s; display: flex; align-items: center; gap: 10px; font-size: 0.9rem; }
  .toast.show { transform: translateX(-50%) translateY(0); opacity: 1; }
  .toast svg { color: var(--success); flex-shrink: 0; }
  @media (max-width: 768px) {
    .header h1 { font-size: 1.8rem; }
    .sticker-grid { grid-template-columns: repeat(2, 1fr); gap: 10px; }
    .coins-bar { top: 8px; right: 8px; padding: 6px 12px; font-size: 0.8rem; }
    .premium-plans { flex-direction: column; }
    .coins-grid { grid-template-columns: 1fr; }
  }
</style>
</head>
<body>

<div class="app-container">
  <div class="coins-bar"><span class="coin">🪙</span><span id="userCoins">100</span></div>

  <div class="header">
    <h1>🔥 Trending Stickers</h1>
    <p>Discover, collect & monetize the hottest stickers</p>
    <div class="header-actions">
      <button class="btn-premium" onclick="openPremiumModal()"><span>👑</span> Go Premium</button>
      <button class="btn-coins" onclick="openCoinsModal()"><span class="coin-icon">🪙</span> Buy Coins</button>
    </div>
  </div>

  <div class="ad-banner">
    <div class="ad-text">
      <span class="ad-emoji">🎮</span>
      <div><strong>GameVault Pro</strong> — Unlimited games, zero ads. <span style="color:var(--text-dim)">Try free for 7 days!</span></div>
    </div>
    <button class="ad-btn" onclick="showToast('Ad clicked! You earn $0.05 💰')">Install</button>
  </div>

  <div class="controls">
    <div class="search-box">
      <svg width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><circle cx="11" cy="11" r="8"/><path d="M21 21l-4.35-4.35"/></svg>
      <input type="text" id="searchInput" placeholder="Search stickers, artists..." />
    </div>
    <div class="filter-tabs">
      <div class="filter-tab active" data-filter="all">All</div>
      <div class="filter-tab" data-filter="trending">🔥 Trending</div>
      <div class="filter-tab" data-filter="new">✨ New</div>
      <div class="filter-tab" data-filter="free">🆓 Free</div>
      <div class="filter-tab" data-filter="premium">👑 Premium</div>
      <div class="filter-tab" data-filter="favorites">❤️ Favs</div>
    </div>
  </div>

  <div class="category-pills">
    <div class="cat-pill active" data-cat="all"><span class="cat-emoji">🌐</span> All</div>
    <div class="cat-pill" data-cat="memes"><span class="cat-emoji">😂</span> Memes</div>
    <div class="cat-pill" data-cat="animals"><span class="cat-emoji">🐱</span> Animals</div>
    <div class="cat-pill" data-cat="cute"><span class="cat-emoji">💕</span> Cute</div>
    <div class="cat-pill" data-cat="anime"><span class="cat-emoji">🎌</span> Anime</div>
    <div class="cat-pill" data-cat="celebrities"><span class="cat-emoji">⭐</span> Celebs</div>
    <div class="cat-pill" data-cat="gaming"><span class="cat-emoji">🎮</span> Gaming</div>
    <div class="cat-pill" data-cat="movies"><span class="cat-emoji">🎬</span> Movies</div>
    <div class="cat-pill" data-cat="food"><span class="cat-emoji">🍕</span> Food</div>
    <div class="cat-pill" data-cat="custom"><span class="cat-emoji">🎨</span> Art</div>
  </div>

  <div class="section-title"><span class="icon">👑</span> Premium Packs<span class="premium-badge">UNLOCK</span></div>
  <div class="sticker-grid" id="premiumGrid"></div>

  <div class="section-title"><span class="icon">🔥</span> Top Trending<span class="trending-badge">LIVE</span></div>
  <div class="sticker-grid" id="trendingGrid"></div>

  <div class="ad-banner" style="background: linear-gradient(135deg, #1e2a1e, #2d4a2d);">
    <div class="ad-text">
      <span class="ad-emoji">☕</span>
      <div><strong>BrewMaster</strong> — Artisan coffee delivered monthly. <span style="color:var(--text-dim)">50% off first box!</span></div>
    </div>
    <button class="ad-btn" style="background: var(--success);" onclick="showToast('Ad clicked! You earn $0.05 💰')">Claim</button>
  </div>

  <div class="section-title"><span class="icon">🆓</span> Free Packs</div>
  <div class="sticker-grid" id="freeGrid"></div>

  <div class="artist-section">
    <h3>🎨 Are You an Artist?</h3>
    <p>Upload your sticker packs and earn 70% on every sale. Join 500+ creators already earning!</p>
    <button class="artist-btn" onclick="openArtistModal()">Start Selling →</button>
  </div>
</div>

<div class="modal-overlay" id="packModal">
  <div class="modal">
    <button class="modal-close" onclick="closePackModal()">✕</button>
    <div class="modal-header">
      <div class="modal-emoji" id="modalEmoji">🐱</div>
      <div class="modal-title" id="modalTitle">Sticker Pack</div>
      <div class="modal-author" id="modalAuthor">by @artist</div>
      <div id="modalPremiumTag" style="display:none;"><span class="modal-premium-tag">👑 PREMIUM</span></div>
    </div>
    <div class="modal-body">
      <div class="modal-stats">
        <div class="modal-stat"><div class="val" id="modalDownloads">0</div><div class="lab">Downloads</div></div>
        <div class="modal-stat"><div class="val" id="modalStickers">0</div><div class="lab">Stickers</div></div>
        <div class="modal-stat"><div class="val" id="modalRating">0</div><div class="lab">Rating</div></div>
      </div>
      <div class="sticker-preview-grid" id="modalPreview"></div>
    </div>
    <div class="modal-actions" id="modalActions"></div>
