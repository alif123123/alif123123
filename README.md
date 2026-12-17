<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Pulse & Cibubur Pilates — Kalender & Jadwal 1 Tahun</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Outfit:wght@400;500;600;700;800&family=Tenor+Sans&display=swap" rel="stylesheet" />
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf-autotable/3.8.2/jspdf.plugin.autotable.min.js"></script>
  <script>
    window.DEFAULT_PULSE_LOGO_SVG = `
      <svg width="38" height="38" viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg">
        <circle cx="32" cy="32" r="29" stroke="#D4AF37" stroke-width="1.8" stroke-dasharray="3 2"/>
        <path d="M10 33H20L24 22L29 43L34 18L39 38L43 33H54" stroke="#F2D377" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"/>
        <text x="32" y="53" text-anchor="middle" fill="#D4AF37" font-family="Georgia, serif" font-size="7.5" font-weight="bold" letter-spacing="1.2">PULSE</text>
      </svg>
    `;
    window.DEFAULT_CIBUBUR_LOGO_SVG = `
      <svg width="38" height="38" viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg">
        <circle cx="32" cy="32" r="29" stroke="#F2D377" stroke-width="1.8" stroke-dasharray="3 2"/>
        <path d="M22 36C22 26 32 18 32 18C32 18 42 26 42 36C42 41.5 37.5 45 32 45C26.5 45 22 41.5 22 36Z" stroke="#F2D377" stroke-width="2.1"/>
        <path d="M32 23V42" stroke="#D4AF37" stroke-width="1.8" stroke-linecap="round"/>
        <text x="32" y="55" text-anchor="middle" fill="#F2D377" font-family="Georgia, serif" font-size="6.4" font-weight="bold" letter-spacing="0.8">CIBUBUR</text>
      </svg>
    `;
    window.handleStudioLogoError = function(imgEl, slot) {
      if (!imgEl || !imgEl.parentElement) return;
      imgEl.parentElement.innerHTML = slot === 'cibubur' ? window.DEFAULT_CIBUBUR_LOGO_SVG : window.DEFAULT_PULSE_LOGO_SVG;
    };
    window.handleTeacherAvatarImgError = function(imgEl, initialChar) {
      if (!imgEl) return;
      imgEl.style.display = 'none';
      const parent = imgEl.parentElement;
      if (parent) {
        parent.textContent = initialChar || 'T';
      }
    };
  </script>
  <style>
    :root {
      --bg-cream: #F8F5EE;
      --surface: #FFFFFF;
      --surface-soft: #FAF7F0;
      --sage: #3F5747;
      --sage-dark: #2B3D31;
      --sage-light: #E9EFEA;
      --pulse-black: #131312;
      --pulse-gold: #D4AF37;
      --pulse-gold-bright: #F2D377;
      --pulse-gold-soft: #FBF5E2;
      --terracotta: #C27B63;
      --terracotta-light: #F9EBE6;
      --lavender: #6D628C;
      --lavender-light: #EFEDF7;
      --sky: #466C85;
      --sky-light: #E8F1F7;
      --ink: #1D211E;
      --muted: #666B67;
      --border: #E5DEC9;
      --holiday-red: #B84239;
      --holiday-bg: #FDF1F0;
      --radius-lg: 20px;
      --radius-md: 14px;
      --radius-sm: 10px;
      --shadow-sm: 0 4px 16px rgba(24, 24, 20, 0.05);
      --shadow-md: 0 14px 36px rgba(24, 24, 20, 0.08);
      --shadow-lg: 0 24px 60px rgba(19, 19, 18, 0.14);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Outfit', -apple-system, BlinkMacSystemFont, sans-serif;
      color: var(--ink);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      line-height: 1.55;
      overflow-x: hidden;
      background-color: var(--bg-cream);
      background-image:
        radial-gradient(at 8% 4%, rgba(212, 175, 55, 0.15) 0px, transparent 48%),
        radial-gradient(at 92% 10%, rgba(63, 87, 71, 0.14) 0px, transparent 46%),
        radial-gradient(at 85% 75%, rgba(194, 123, 99, 0.12) 0px, transparent 48%),
        radial-gradient(at 15% 88%, rgba(212, 175, 55, 0.11) 0px, transparent 50%),
        linear-gradient(160deg, #FBF9F4 0%, #F4EFE4 50%, #F7F3EA 100%);
    }

    h1, h2, h3, .serif {
      font-family: 'Tenor Sans', Georgia, serif;
      letter-spacing: -0.01em;
    }

    button, input, select, textarea {
      font-family: inherit;
    }

    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #F3EFE6;
    }
    ::-webkit-scrollbar-thumb {
      background: #C9B57A;
      border-radius: 99px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #A99355;
    }

    /* Top Header */
    .topbar {
      position: sticky;
      top: 0;
      z-index: 90;
      background: rgba(251, 249, 244, 0.92);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border-bottom: 1px solid rgba(212, 175, 55, 0.35);
      box-shadow: 0 4px 24px rgba(19, 19, 18, 0.04);
    }

    .topbar-inner {
      max-width: 100%;
      margin: 0 auto;
      padding: 14px 28px;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .topbar-row-1 {
      display: flex;
      flex-direction: column;
      align-items: flex-start;
      gap: 12px;
    }

    .topbar-left-group {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 16px;
    }

    .topbar-bottom-bar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 10px;
      width: 100%;
    }

    /* Studio Dropdown Menu */
    .studio-dropdown {
      position: relative;
      display: inline-block;
    }

    .btn-menu-studio {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: linear-gradient(135deg, #161614 0%, #2A2823 100%);
      color: var(--pulse-gold-bright);
      border: 1.5px solid var(--pulse-gold);
      padding: 10px 16px;
      border-radius: 999px;
      font-size: 0.84rem;
      font-weight: 700;
      cursor: pointer;
      box-shadow: 0 6px 18px rgba(19, 19, 18, 0.16);
      transition: all 0.18s ease;
    }

    .btn-menu-studio:hover {
      transform: translateY(-1px);
      box-shadow: 0 10px 22px rgba(212, 175, 55, 0.25);
    }

    .studio-dropdown-menu {
      position: absolute;
      left: 0;
      top: calc(100% + 10px);
      width: 295px;
      background: #FFFFFF;
      border: 1.5px solid rgba(212, 175, 55, 0.65);
      border-radius: 16px;
      padding: 8px;
      box-shadow: var(--shadow-lg);
      display: none;
      flex-direction: column;
      gap: 4px;
      z-index: 200;
    }

    .studio-dropdown-menu.open {
      display: flex;
      animation: fadeInPage 0.16s ease;
    }

    .dropdown-item-btn {
      width: 100%;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      text-align: left;
      padding: 10px 12px;
      border-radius: 11px;
      border: 1px solid transparent;
      background: transparent;
      color: var(--ink);
      font-size: 0.84rem;
      font-weight: 700;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .dropdown-item-btn:hover {
      background: var(--pulse-gold-soft);
      border-color: rgba(212, 175, 55, 0.45);
    }

    .dropdown-item-btn.active {
      background: var(--pulse-black);
      color: var(--pulse-gold-bright);
      border-color: var(--pulse-gold);
    }

    .dropdown-item-sub {
      display: block;
      font-size: 0.71rem;
      font-weight: 500;
      color: var(--muted);
      margin-top: 1px;
    }

    .dropdown-item-btn.active .dropdown-item-sub {
      color: rgba(242, 211, 119, 0.8);
    }

    /* Brand & Dual Logos */
    .brand {
      display: flex;
      align-items: center;
      gap: 14px;
      cursor: pointer;
    }

    .dual-logos-group {
      display: flex;
      align-items: center;
      gap: 12px;
      flex-shrink: 0;
    }

    .pulse-logo-badge {
      width: 56px;
      height: 56px;
      border-radius: 50%;
      background: #0B0B0A;
      border: 2px solid var(--pulse-gold);
      box-shadow: 0 6px 18px rgba(17, 17, 15, 0.22);
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
      overflow: hidden;
      padding: 0;
      position: relative;
    }

    .cibubur-logo-badge {
      background: #233329;
      border-color: var(--sage);
    }

    .logo-edit-wrapper {
      position: relative;
      display: inline-flex;
      flex-shrink: 0;
    }

    .logo-edit-pill-btn {
      position: absolute;
      bottom: -5px;
      right: -6px;
      z-index: 5;
      background: var(--pulse-black);
      color: var(--pulse-gold-bright);
      border: 1.5px solid var(--pulse-gold);
      border-radius: 999px;
      padding: 2px 7px;
      font-size: 0.62rem;
      font-weight: 700;
      line-height: 1.1;
      cursor: pointer;
      box-shadow: 0 3px 10px rgba(17, 17, 15, 0.35);
      transition: transform 0.15s ease, background 0.15s ease;
    }

    .logo-edit-pill-btn:hover {
      transform: scale(1.06);
      background: #2C2922;
    }

    .pulse-logo-badge img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .brand-title-line {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }

    .brand-title-line h1 {
      font-size: 1.55rem;
      font-weight: 700;
      color: var(--ink);
      line-height: 1.15;
    }

    .brand-subtitle {
      font-size: 0.78rem;
      color: var(--muted);
      margin-top: 2px;
    }

    .mode-pill {
      padding: 5px 12px;
      border-radius: 999px;
      font-size: 0.75rem;
      font-weight: 700;
      cursor: pointer;
      border: 1px solid var(--pulse-gold);
      transition: all 0.15s ease;
    }

    .mode-pill.admin {
      background: var(--pulse-black);
      color: var(--pulse-gold-bright);
    }

    .mode-pill.visitor {
      background: var(--sage-light);
      color: var(--sage-dark);
      border-color: var(--sage);
    }

    .auth-pill {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 6px 13px;
      border-radius: 999px;
      font-size: 0.77rem;
      font-weight: 700;
      cursor: pointer;
      border: 1.5px solid var(--pulse-gold);
      background: #FFFFFF;
      color: var(--ink);
      transition: all 0.15s ease;
    }

    .auth-pill:hover {
      background: var(--pulse-gold-soft);
    }

    .auth-pill.logged-in {
      background: var(--sage);
      color: #FFFFFF;
      border-color: var(--sage-dark);
    }

    .otp-digit-box {
      letter-spacing: 0.35em;
      font-size: 1.25rem;
      font-weight: 800;
      text-align: center;
      font-family: monospace;
    }

    .gmail-preview-banner {
      background: #F4F8FE;
      border: 1.5px solid #B8D2FA;
      border-radius: 12px;
      padding: 12px 14px;
      margin: 10px 0 14px;
      font-size: 0.81rem;
      color: #1A3B6E;
    }

    .topbar-actions {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }

    /* Buttons */
    .btn {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 9px 15px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: #FFFFFF;
      color: var(--ink);
      font-size: 0.81rem;
      font-weight: 700;
      cursor: pointer;
      text-decoration: none;
      transition: all 0.16s ease;
    }

    .btn:hover {
      transform: translateY(-1px);
      box-shadow: var(--shadow-sm);
      border-color: var(--pulse-gold);
    }

    .btn-sm {
      padding: 5px 11px;
      font-size: 0.75rem;
    }

    .btn-primary {
      background: var(--sage);
      color: #FFFFFF;
      border-color: var(--sage-dark);
    }

    .btn-primary:hover {
      background: var(--sage-dark);
    }

    .btn-gold {
      background: linear-gradient(135deg, #161614 0%, #2C2923 100%);
      color: var(--pulse-gold-bright);
      border: 1.5px solid var(--pulse-gold);
    }

    .btn-gold:hover {
      box-shadow: 0 8px 20px rgba(212, 175, 55, 0.25);
    }

    .btn-danger {
      background: var(--holiday-bg);
      color: var(--holiday-red);
      border-color: rgba(184, 66, 57, 0.35);
    }

    /* Main Container & Page Views */
    .container {
      width: 100%;
      max-width: 1440px;
      margin: 0 auto;
      padding: 24px 24px 48px;
      flex: 1;
    }

    .studio-footer {
      margin-top: auto;
      text-align: center;
      padding: 18px 20px 24px;
      font-size: 0.82rem;
      font-weight: 600;
      color: var(--muted);
      border-top: 1px solid rgba(212, 175, 55, 0.35);
      background: rgba(251, 249, 244, 0.72);
    }

    .page-view {
      display: none;
    }

    .page-view.active {
      display: block;
      animation: fadeInPage 0.22s ease;
    }

    @keyframes fadeInPage {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* Hero Banner */
    .hero-card {
      background: linear-gradient(135deg, #161614 0%, #26231D 60%, #343C36 100%);
      border: 1.5px solid rgba(212, 175, 55, 0.65);
      border-radius: var(--radius-lg);
      padding: 24px 28px;
      color: #FBF9F4;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 18px;
      margin-bottom: 20px;
      box-shadow: var(--shadow-md);
    }

    .hero-tag {
      display: inline-block;
      font-size: 0.72rem;
      font-weight: 700;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      color: var(--pulse-gold-bright);
      background: rgba(212, 175, 55, 0.16);
      border: 1px solid rgba(212, 175, 55, 0.45);
      padding: 4px 12px;
      border-radius: 999px;
      margin-bottom: 8px;
    }

    .hero-card h2 {
      font-size: 1.95rem;
      color: #FFFFFF;
      margin-bottom: 4px;
    }

    .hero-card p {
      font-size: 0.86rem;
      color: rgba(251, 249, 244, 0.82);
      max-width: 680px;
    }

    /* Subpage Header */
    .subpage-header {
      background: rgba(255, 255, 255, 0.94);
      border: 1.5px solid rgba(212, 175, 55, 0.5);
      border-radius: var(--radius-lg);
      padding: 22px 26px;
      margin-bottom: 22px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 14px;
      box-shadow: var(--shadow-sm);
    }

    .subpage-header h2 {
      font-size: 1.9rem;
      color: var(--ink);
    }

    .subpage-header p {
      font-size: 0.85rem;
      color: var(--muted);
      margin-top: 2px;
    }

    .subpage-nav-btns {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    /* Stats Grid */
    .stats-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 14px;
      margin-bottom: 18px;
    }

    .stat-card {
      background: rgba(255, 255, 255, 0.94);
      border: 1px solid var(--border);
      border-top: 3px solid var(--pulse-gold);
      border-radius: var(--radius-md);
      padding: 16px 18px;
      box-shadow: var(--shadow-sm);
    }

    .stat-label {
      font-size: 0.74rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      color: var(--muted);
    }

    .stat-val {
      font-family: 'Tenor Sans', serif;
      font-size: 2rem;
      font-weight: 700;
      color: var(--ink);
      line-height: 1.1;
      margin: 4px 0;
    }

    .stat-sub {
      font-size: 0.76rem;
      color: var(--sage);
      font-weight: 600;
    }

    /* Toolbar */
    .toolbar-card {
      background: rgba(255, 255, 255, 0.94);
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      padding: 14px 18px;
      margin-bottom: 20px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      box-shadow: var(--shadow-sm);
    }

    .toolbar-group {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }

    .select-pill {
      padding: 8px 13px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: var(--surface-soft);
      font-size: 0.8rem;
      font-weight: 600;
      color: var(--ink);
      cursor: pointer;
    }

    .view-toggle {
      display: inline-flex;
      background: var(--surface-soft);
      border: 1px solid var(--border);
      border-radius: 999px;
      padding: 3px;
    }

    .view-toggle button {
      border: none;
      background: transparent;
      padding: 6px 14px;
      border-radius: 999px;
      font-size: 0.78rem;
      font-weight: 700;
      cursor: pointer;
      color: var(--muted);
    }

    .view-toggle button.active {
      background: var(--pulse-black);
      color: var(--pulse-gold-bright);
    }

    /* Calendar Workspace */
    .calendar-workspace {
      display: grid;
      grid-template-columns: 1.25fr 1fr;
      gap: 20px;
      align-items: start;
    }

    @media (max-width: 1180px) {
      .calendar-workspace {
        grid-template-columns: 1fr;
      }
    }

    .dual-daily-schedules {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 14px;
      align-items: start;
      position: sticky;
      top: 96px;
    }

    @media (max-width: 720px) {
      .dual-daily-schedules {
        grid-template-columns: 1fr;
        position: static;
      }
    }

    .months-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(215px, 1fr));
      gap: 12px;
    }

    .month-card {
      background: rgba(255, 255, 255, 0.95);
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      padding: 14px;
      box-shadow: var(--shadow-sm);
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    .month-card:hover {
      transform: translateY(-2px);
      box-shadow: var(--shadow-md);
      border-color: rgba(212, 175, 55, 0.55);
    }

    .month-card-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 10px;
      padding-bottom: 8px;
      border-bottom: 1px solid #F0EAD9;
    }

    .month-card-header h3 {
      font-size: 1.25rem;
      font-weight: 700;
      color: var(--sage-dark);
    }

    .month-badge {
      font-size: 0.7rem;
      font-weight: 700;
      background: var(--sage-light);
      color: var(--sage-dark);
      padding: 3px 9px;
      border-radius: 999px;
    }

    .weekdays-row {
      display: grid;
      grid-template-columns: repeat(7, 1fr);
      text-align: center;
      font-size: 0.68rem;
      font-weight: 700;
      color: var(--muted);
      margin-bottom: 6px;
    }

    .days-grid {
      display: grid;
      grid-template-columns: repeat(7, 1fr);
      gap: 3px;
    }

    .day-cell {
      aspect-ratio: 1 / 1;
      border-radius: 9px;
      border: 1px solid transparent;
      background: transparent;
      font-size: 0.76rem;
      font-weight: 600;
      color: var(--ink);
      cursor: pointer;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      position: relative;
      transition: all 0.14s ease;
    }

    .day-cell:hover {
      background: var(--pulse-gold-soft);
      border-color: var(--pulse-gold);
    }

    .day-cell.empty {
      cursor: default;
      pointer-events: none;
    }

    .day-cell.today {
      border: 1.5px solid var(--pulse-gold);
      background: var(--pulse-gold-soft);
      font-weight: 800;
    }

    .day-cell.selected {
      background: var(--sage) !important;
      color: #FFFFFF !important;
      border-color: var(--sage-dark) !important;
    }

    .day-cell.holiday {
      background: var(--holiday-bg);
      color: var(--holiday-red);
    }

    .day-dots {
      display: flex;
      gap: 2px;
      margin-top: 2px;
      height: 5px;
    }

    .dot {
      width: 4.5px;
      height: 4.5px;
      border-radius: 50%;
    }

    .dot.reformer { background: var(--sage); }
    .dot.mat { background: var(--terracotta); }
    .dot.private { background: var(--pulse-gold); }
    .dot.prenatal { background: var(--lavender); }
    .day-cell.selected .dot { background: #FFFFFF; }

    /* Day Detail Panel */
    .day-panel {
      background: rgba(255, 255, 255, 0.98);
      border: 1.5px solid rgba(212, 175, 55, 0.5);
      border-radius: var(--radius-md);
      padding: 16px;
      box-shadow: var(--shadow-sm);
    }

    .day-panel-header {
      border-bottom: 1px solid var(--border);
      padding-bottom: 12px;
      margin-bottom: 14px;
    }

    .day-panel-header h3 {
      font-size: 1.45rem;
      color: var(--ink);
    }

    .session-card {
      background: var(--surface-soft);
      border: 1px solid var(--border);
      border-left: 4px solid var(--sage);
      border-radius: var(--radius-sm);
      padding: 12px 14px;
      margin-bottom: 10px;
      transition: all 0.15s ease;
    }

    .session-card.cat-mat { border-left-color: var(--terracotta); }
    .session-card.cat-private { border-left-color: var(--pulse-gold); }
    .session-card.cat-prenatal { border-left-color: var(--lavender); }

    .session-top {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 8px;
    }

    .session-time {
      font-size: 0.78rem;
      font-weight: 800;
      color: var(--sage-dark);
    }

    .branch-tag {
      font-size: 0.68rem;
      font-weight: 700;
      padding: 2px 8px;
      border-radius: 999px;
      background: var(--pulse-black);
      color: var(--pulse-gold-bright);
    }

    .session-title {
      font-weight: 700;
      font-size: 0.92rem;
      margin-top: 3px;
      color: var(--ink);
    }

    .session-meta {
      font-size: 0.78rem;
      color: var(--muted);
      margin-top: 4px;
    }

    .session-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin-top: 10px;
    }

    /* Hourly Timetable Slots (06:00 - 19:00) in Calendar Column */
    .hourly-schedule-list {
      display: flex;
      flex-direction: column;
      gap: 8px;
      max-height: 560px;
      overflow-y: auto;
      padding-right: 4px;
    }

    .hour-slot-row {
      display: grid;
      grid-template-columns: 58px 1fr;
      gap: 8px;
      align-items: stretch;
      background: var(--surface-soft);
      border: 1px solid var(--border);
      border-radius: 11px;
      padding: 8px 10px;
      transition: border-color 0.15s ease, background 0.15s ease;
    }

    .hour-slot-row.has-class {
      background: #FFFFFF;
      border-color: rgba(212, 175, 55, 0.65);
      border-left: 4px solid var(--sage);
    }

    .hour-slot-time {
      font-size: 0.78rem;
      font-weight: 800;
      color: var(--sage-dark);
      padding-top: 4px;
      font-variant-numeric: tabular-nums;
    }

    .hour-slot-input {
      width: 100%;
      border: 1px dashed var(--border);
      background: #FFFFFF;
      border-radius: 8px;
      padding: 6px 9px;
      font-size: 0.8rem;
      color: var(--ink);
      transition: border-color 0.15s ease;
    }

    .hour-slot-input:focus {
      outline: none;
      border-style: solid;
      border-color: var(--pulse-gold);
    }

    .hour-slot-controls {
      display: flex;
      flex-wrap: wrap;
      gap: 4px;
      margin-top: 5px;
      align-items: center;
    }

    .hour-mini-select {
      padding: 3px 7px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: var(--surface-soft);
      font-size: 0.7rem;
      font-weight: 600;
      color: var(--ink);
    }

    /* List View Table */
    .list-card {
      background: #FFFFFF;
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      overflow-x: auto;
      box-shadow: var(--shadow-sm);
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.84rem;
    }

    th, td {
      padding: 12px 14px;
      text-align: left;
      border-bottom: 1px solid #F0EAD9;
    }

    th {
      background: var(--surface-soft);
      font-weight: 700;
      color: var(--sage-dark);
    }

    /* Grid Cards */
    .cards-grid-2 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
      gap: 20px;
    }

    .cards-grid-4 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 18px;
    }

    .cards-grid-5 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(215px, 1fr));
      gap: 14px;
    }

    .luxury-card {
      background: rgba(255, 255, 255, 0.96);
      border: 1px solid var(--border);
      border-radius: var(--radius-lg);
      padding: 22px;
      box-shadow: var(--shadow-sm);
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    .luxury-card:hover {
      transform: translateY(-3px);
      box-shadow: var(--shadow-md);
      border-color: rgba(212, 175, 55, 0.6);
    }

    .teacher-avatar-wrap {
      position: relative;
      display: inline-flex;
      margin-bottom: 12px;
    }

    .teacher-avatar {
      width: 62px;
      height: 62px;
      border-radius: 50%;
      background: linear-gradient(135deg, #161614, #333029);
      border: 2px solid var(--pulse-gold);
      color: var(--pulse-gold-bright);
      font-family: 'Tenor Sans', serif;
      font-size: 1.7rem;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
      flex-shrink: 0;
    }

    .teacher-avatar img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      object-position: center top;
      display: block;
    }

    .teacher-avatar-edit-btn {
      position: absolute;
      bottom: -4px;
      right: -8px;
      z-index: 6;
      background: var(--pulse-black);
      color: var(--pulse-gold-bright);
      border: 1.5px solid var(--pulse-gold);
      border-radius: 999px;
      padding: 2px 7px;
      font-size: 0.62rem;
      font-weight: 700;
      line-height: 1.1;
      cursor: pointer;
      box-shadow: 0 3px 10px rgba(17, 17, 15, 0.35);
      transition: transform 0.15s ease, background 0.15s ease;
    }

    .teacher-avatar-edit-btn:hover {
      transform: scale(1.06);
      background: #2C2922;
    }

    .teacher-card-clickable {
      cursor: pointer;
    }

    .teacher-media-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
      gap: 18px;
    }

    .teacher-media-card {
      background: #FFFFFF;
      border: 1.5px solid var(--border);
      border-radius: var(--radius-md);
      overflow: hidden;
      box-shadow: var(--shadow-sm);
      display: flex;
      flex-direction: column;
    }

    .teacher-media-card img,
    .teacher-media-card video,
    .teacher-media-card iframe {
      width: 100%;
      height: 230px;
      object-fit: cover;
      display: block;
      background: #161614;
      border: none;
    }

    .teacher-media-body {
      padding: 12px 14px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      font-size: 0.83rem;
    }

    /* Split Dual Gallery Columns */
    .dual-gallery-columns {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 22px;
      align-items: start;
    }

    @media (max-width: 920px) {
      .dual-gallery-columns {
        grid-template-columns: 1fr;
      }
    }

    .gallery-branch-panel {
      background: rgba(255, 255, 255, 0.94);
      border: 1.5px solid rgba(212, 175, 55, 0.5);
      border-radius: var(--radius-lg);
      padding: 18px;
      box-shadow: var(--shadow-sm);
    }

    .gallery-branch-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 10px;
      padding-bottom: 12px;
      margin-bottom: 16px;
      border-bottom: 1px solid var(--border);
    }

    .gallery-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
      gap: 14px;
    }

    .gallery-item {
      border-radius: var(--radius-md);
      overflow: hidden;
      background: #FFFFFF;
      border: 1px solid var(--border);
      box-shadow: var(--shadow-sm);
      cursor: pointer;
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    .gallery-item:hover {
      transform: translateY(-2px);
      box-shadow: var(--shadow-md);
      border-color: rgba(212, 175, 55, 0.55);
    }

    .gallery-item img,
    .gallery-item video,
    .gallery-item iframe {
      width: 100%;
      height: 195px;
      object-fit: cover;
      display: block;
      background: #161614;
      border: none;
    }

    .gallery-caption {
      padding: 10px 12px;
      font-size: 0.8rem;
      font-weight: 600;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
    }

    .media-type-pill {
      font-size: 0.65rem;
      font-weight: 800;
      padding: 2px 7px;
      border-radius: 999px;
      background: var(--pulse-black);
      color: var(--pulse-gold-bright);
    }

    /* Modals */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(15, 15, 13, 0.62);
      backdrop-filter: blur(5px);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 18px;
      z-index: 500;
      overflow-y: auto;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal-box {
      background: #FFFFFF;
      border: 1.5px solid rgba(212, 175, 55, 0.6);
      border-radius: var(--radius-lg);
      width: 100%;
      max-width: 620px;
      max-height: 92vh;
      overflow-y: auto;
      padding: 24px;
      box-shadow: var(--shadow-lg);
      position: relative;
    }

    .modal-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      border-bottom: 1px solid var(--border);
      padding-bottom: 12px;
      margin-bottom: 16px;
    }

    .modal-header h3 {
      font-size: 1.55rem;
      color: var(--ink);
    }

    .close-btn {
      background: var(--surface-soft);
      border: 1px solid var(--border);
      width: 34px;
      height: 34px;
      border-radius: 50%;
      font-size: 1.1rem;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .form-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
    }

    @media (max-width: 580px) {
      .form-grid {
        grid-template-columns: 1fr;
      }
    }

    .form-group {
      display: flex;
      flex-direction: column;
      gap: 5px;
      margin-bottom: 12px;
    }

    .form-group label {
      font-size: 0.78rem;
      font-weight: 700;
      color: var(--sage-dark);
    }

    .form-control {
      width: 100%;
      padding: 10px 12px;
      border-radius: 10px;
      border: 1px solid var(--border);
      background: var(--surface-soft);
      font-size: 0.85rem;
      color: var(--ink);
    }

    .form-control:focus {
      outline: none;
      border-color: var(--pulse-gold);
      background: #FFFFFF;
    }

    /* Invoice Card Styling */
    .invoice-summary-box {
      background: linear-gradient(135deg, #FBF8F0 0%, #F4EFE2 100%);
      border: 1.5px solid rgba(212, 175, 55, 0.55);
      border-radius: 14px;
      padding: 14px 16px;
      margin: 12px 0;
    }

    .invoice-paper {
      background: #FFFFFF;
      border: 2px solid var(--pulse-gold);
      border-radius: 16px;
      padding: 22px;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
    }

    .invoice-paper-head {
      display: flex;
      justify-content: space-between;
      align-items: center;
      border-bottom: 2px solid #161614;
      padding-bottom: 14px;
      margin-bottom: 16px;
      gap: 12px;
    }

    .invoice-table {
      width: 100%;
      border-collapse: collapse;
      margin: 14px 0;
      font-size: 0.84rem;
    }

    .invoice-table th {
      background: #161614;
      color: var(--pulse-gold-bright);
      padding: 9px 12px;
    }

    .invoice-table td {
      padding: 10px 12px;
      border-bottom: 1px solid var(--border);
    }

    .status-badge {
      display: inline-block;
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 0.74rem;
      font-weight: 800;
      text-transform: uppercase;
    }

    .status-paid {
      background: #E4F5E9;
      color: #1F6E38;
      border: 1px solid #9AD6AE;
    }

    .status-unpaid {
      background: #FFF3D6;
      color: #8C5A00;
      border: 1px solid #E8C372;
    }

    .modal-tabs {
      display: flex;
      gap: 8px;
      margin-bottom: 16px;
      border-bottom: 1px solid var(--border);
      padding-bottom: 10px;
    }

    .modal-tab-btn {
      padding: 7px 14px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: var(--surface-soft);
      font-size: 0.8rem;
      font-weight: 700;
      cursor: pointer;
    }

    .modal-tab-btn.active {
      background: var(--pulse-black);
      color: var(--pulse-gold-bright);
      border-color: var(--pulse-gold);
    }

    /* Toast Notification */
    .toast {
      position: fixed;
      bottom: 22px;
      right: 22px;
      background: var(--pulse-black);
      color: var(--pulse-gold-bright);
      border: 1px solid var(--pulse-gold);
      padding: 12px 18px;
      border-radius: 12px;
      font-size: 0.84rem;
      font-weight: 600;
      box-shadow: var(--shadow-lg);
      z-index: 999;
      display: none;
    }

    .toast.show {
      display: block;
      animation: fadeInPage 0.2s ease;
    }

    .admin-only.hidden-visitor {
      display: none !important;
    }

    @media print {
      body * { visibility: hidden; }
      #printableInvoiceArea, #printableInvoiceArea * { visibility: visible; }
      #printableInvoiceArea {
        position: fixed;
        left: 0;
        top: 0;
        width: 100%;
        border: none;
        box-shadow: none;
      }
      #printableTeacherScheduleArea, #printableTeacherScheduleArea * { visibility: visible; }
      #printableTeacherScheduleArea {
        display: block !important;
        position: fixed;
        left: 0;
        top: 0;
        width: 100%;
        background: #FFFFFF;
        padding: 20px;
      }
    }
  </style>
</head>
<body>

  <!-- TOP STICKY HEADER -->
  <header class="topbar">
    <div class="topbar-inner">
      <div class="topbar-row-1">
        <!-- Top Row: Dual Logos (PULSE + CIBUBUR) + Title + Login + Mode -->
        <div class="topbar-left-group">
          <div class="brand" onclick="navigateToPage('calendar')" title="Kembali ke Kalender 1 Tahun">
            <!-- Dual Studio Logos -->
            <div class="dual-logos-group">
              <!-- Logo 1: Pulse Pilates -->
              <div class="logo-edit-wrapper" onclick="event.stopPropagation(); openLogoEditorModal('pulse')" title="Klik untuk ganti / edit logo Pulse Pilates">
                <div class="pulse-logo-badge topbar-logo-editable" id="topbarLogoBadgePulse"></div>
                <button type="button" class="logo-edit-pill-btn" onclick="event.stopPropagation(); openLogoEditorModal('pulse')">✎ Edit</button>
              </div>

              <!-- Logo 2: Cibubur Pilates -->
              <div class="logo-edit-wrapper" onclick="event.stopPropagation(); openLogoEditorModal('cibubur')" title="Klik untuk ganti / edit logo Cibubur Pilates">
                <div class="pulse-logo-badge cibubur-logo-badge topbar-logo-editable" id="topbarLogoBadgeCibubur"></div>
                <button type="button" class="logo-edit-pill-btn" onclick="event.stopPropagation(); openLogoEditorModal('cibubur')">✎ Edit</button>
              </div>
            </div>

            <div>
              <div class="brand-title-line">
                <h1 id="studioNameDisplay">Pulse & Cibubur Pilates</h1>
                <button class="btn btn-sm admin-only" onclick="event.stopPropagation(); openSettingsModal()">✎ Edit</button>
                <button id="authHeaderBtn" class="auth-pill" onclick="event.stopPropagation(); openAuthModal('login')">🔑 Login / Daftar</button>
                <button id="modeToggleBtn" class="mode-pill visitor" onclick="event.stopPropagation(); handleRoleBadgeClick()">🔒 Mode Pengunjung</button>
              </div>
              <div class="brand-subtitle" id="studioSubtitleDisplay">Realign your Posture • Dynamic Movement — Hari ini: 17 Desember 2026</div>
            </div>
          </div>
        </div>

        <!-- Bottom Row: Menu Studio + Booking Klien + Bagikan WA + Admin Buttons -->
        <div class="topbar-bottom-bar">
          <div class="studio-dropdown" id="studioDropdownWrapper">
            <button type="button" class="btn-menu-studio" id="menuStudioBtn" onclick="toggleStudioDropdown(event)">
              <span>☰ Menu Studio</span>
              <span id="activePageIndicator" style="background:rgba(212,175,55,0.22); padding:2px 8px; border-radius:999px; font-size:0.74rem;">Kalender</span>
              <span>▾</span>
            </button>

            <div class="studio-dropdown-menu" id="studioDropdownMenu">
              <button type="button" class="dropdown-item-btn active" data-page="calendar" onclick="navigateToPage('calendar')">
                <div>
                  📅 Kalender 1 Tahun
                  <span class="dropdown-item-sub">Jadwal 12 Bulan & Agenda Harian</span>
                </div>
                <span>→</span>
              </button>
              <button type="button" class="dropdown-item-btn" data-page="teachers" onclick="navigateToPage('teachers')">
                <div>
                  👩‍🏫 Teacher Resmi
                  <span class="dropdown-item-sub">Mila, Niken, Bunga & Safi</span>
                </div>
                <span>→</span>
              </button>
              <button type="button" class="dropdown-item-btn" data-page="locations" onclick="navigateToPage('locations')">
                <div>
                  📍 Lokasi & Google Maps
                  <span class="dropdown-item-sub">Cibubur Pilates & Pulse Jakarta</span>
                </div>
                <span>→</span>
              </button>
              <button type="button" class="dropdown-item-btn" data-page="gallery" onclick="navigateToPage('gallery')">
                <div>
                  🖼️ Gallery Studio
                  <span class="dropdown-item-sub">Kiri: Pulse Jakarta • Kanan: Cibubur</span>
                </div>
                <span>→</span>
              </button>
              <button type="button" class="dropdown-item-btn" data-page="packages" onclick="navigateToPage('packages')">
                <div>
                  💎 Paket, Pricelist & FAQ
                  <span class="dropdown-item-sub">Daftar Tarif Kelas & Pertanyaan Umum</span>
                </div>
                <span>→</span>
              </button>
              <button type="button" class="dropdown-item-btn" data-page="contact" onclick="navigateToPage('contact')">
                <div>
                  📞 Contact Me
                  <span class="dropdown-item-sub">WhatsApp Admin Cabang & Instagram</span>
                </div>
                <span>→</span>
              </button>
              <button type="button" class="dropdown-item-btn" data-page="collab" onclick="navigateToPage('collab')">
                <div>
                  🤝 Ajakan Kerja Sama
                  <span class="dropdown-item-sub">Corporate, Brand & Private Event</span>
                </div>
                <span>→</span>
              </button>
            </div>
          </div>

          <div class="topbar-actions">
            <button class="btn btn-gold" onclick="openBookingModal()">✨ Booking Klien & Invoice</button>
            <button class="btn admin-only" onclick="openHolidayModal()">🗓️ Hari Libur</button>
            <button class="btn" onclick="shareDayScheduleWA()">📲 Bagikan WA</button>
            <button class="btn btn-gold" onclick="openTeacherExcelModal()">📊 Jadwal Teacher</button>
            <button class="btn admin-only" onclick="openSettingsModal()">⚙️ Pengaturan</button>
            <button class="btn admin-only" onclick="openBackupModal()">💾 Backup</button>
            <button class="btn btn-primary admin-only" onclick="openSessionModal()">+ Tambah Jadwal</button>
          </div>
        </div>
      </div>
    </div>
  </header>

  <main class="container">

    <!-- ==================== PAGE 1: KALENDER 1 TAHUN ==================== -->
    <section id="page-calendar" class="page-view active">
      <div class="hero-card">
        <div style="flex:1; min-width:260px;">
          <span class="hero-tag">Boutique Reformer & Mat Studio • Cibubur & Jakarta</span>
          <h2>Kalender & Penjadwalan 1 Tahun Penuh</h2>
          <p>Kelola seluruh sesi Reformer, Mat, Private 1-on-1, hingga Prenatal bersama 4 Teacher resmi kami: <strong>Mila, Niken, Bunga, dan Safi</strong> — lengkap dengan penerbitan Invoice otomatis sesuai Pricelist.</p>
          <div style="display:flex; flex-wrap:wrap; gap:10px; margin-top:14px;">
            <button class="btn btn-gold" onclick="openBookingModal()">✨ Booking Kelas + Invoice</button>
            <button class="btn" style="background:rgba(255,255,255,0.12); color:#FFF; border-color:rgba(212,175,55,0.5);" onclick="navigateToPage('teachers')">👩‍🏫 Profil 4 Teacher</button>
          </div>
        </div>

        <!-- Active Real-Time Jakarta Mini Calendar Widget -->
        <div id="jakartaLiveMiniCal" style="background:rgba(19,19,18,0.88); border:1.5px solid rgba(212,175,55,0.75); border-radius:16px; padding:12px 14px; min-width:245px; max-width:270px; box-shadow:0 10px 26px rgba(0,0,0,0.28);">
          <div style="display:flex; justify-content:space-between; align-items:center; gap:8px; margin-bottom:6px; border-bottom:1px solid rgba(212,175,55,0.3); padding-bottom:6px;">
            <span style="font-size:0.68rem; font-weight:800; letter-spacing:0.06em; color:var(--pulse-gold-bright); text-transform:uppercase;">🟢 LIVE WIB • JAKARTA</span>
            <span id="jktLiveClockText" style="font-family:monospace; font-size:0.8rem; font-weight:800; color:#FFFFFF;">--:--:--</span>
          </div>
          <div style="display:flex; justify-content:space-between; align-items:baseline; margin-bottom:6px;">
            <strong id="jktLiveMonthYear" style="font-family:'Tenor Sans',serif; font-size:1.15rem; color:#FFFFFF;">Desember 2026</strong>
            <span id="jktLiveDayName" style="font-size:0.72rem; font-weight:700; color:var(--pulse-gold-bright);">Kamis</span>
          </div>
          <div style="display:grid; grid-template-columns:repeat(7,1fr); text-align:center; font-size:0.62rem; font-weight:700; color:rgba(251,249,244,0.65); margin-bottom:4px;">
            <span>Min</span><span>Sen</span><span>Sel</span><span>Rab</span><span>Kam</span><span>Jum</span><span>Sab</span>
          </div>
          <div id="jktLiveMiniGrid" style="display:grid; grid-template-columns:repeat(7,1fr); gap:2px; text-align:center;"></div>
        </div>
      </div>

      <!-- Summary Stats -->
      <div class="stats-grid" id="statsGrid"></div>

      <!-- Filter & Year Controls -->
      <div class="toolbar-card">
        <div class="toolbar-group">
          <button class="btn btn-sm" onclick="changeYear(-1)">◀ Tahun Lalu</button>
          <strong id="currentYearLabel" style="font-size:1.05rem; padding:0 6px; color:var(--sage-dark);">2026</strong>
          <button class="btn btn-sm" onclick="changeYear(1)">Tahun Depan ▶</button>
          <button class="btn btn-sm btn-gold" onclick="jumpToToday()">Hari Ini</button>
        </div>

        <div class="toolbar-group">
          <select id="filterBranch" class="select-pill" onchange="renderAll()">
            <option value="ALL">📍 Semua Cabang</option>
            <option value="Pulse Pilates Jakarta">📍 Pulse Pilates Jakarta</option>
            <option value="Cibubur Pilates">📍 Cibubur Pilates</option>
          </select>

          <select id="filterTeacher" class="select-pill" onchange="renderAll()">
            <option value="ALL">👩‍🏫 Semua Teacher</option>
            <option value="Mila">Teacher Mila</option>
            <option value="Niken">Teacher Niken</option>
            <option value="Bunga">Teacher Bunga</option>
            <option value="Safi">Teacher Safi</option>
          </select>

          <select id="filterCategory" class="select-pill" onchange="renderAll()">
            <option value="ALL">🧘‍♀️ Semua Kelas</option>
            <option value="reformer">Reformer Group</option>
            <option value="mat">Mat & Core</option>
            <option value="private">Private 1-on-1</option>
            <option value="prenatal">Prenatal / Rehab</option>
          </select>

          <div class="view-toggle">
            <button type="button" id="btnViewYear" class="active" onclick="setCalendarMode('year')">📅 12 Bulan</button>
            <button type="button" id="btnViewList" onclick="setCalendarMode('list')">📋 Daftar</button>
          </div>
        </div>
      </div>

      <!-- Single Calendar + Dual Side-by-Side Daily Schedules -->
      <div class="calendar-workspace">
        <div>
          <div id="monthsGrid" class="months-grid"></div>
          <div id="listViewContainer" class="list-card" style="display:none;"></div>
        </div>

        <div class="dual-daily-schedules">
          <!-- LEFT: DAILY SCHEDULE PULSE PILATES JAKARTA -->
          <aside class="day-panel" id="pulseDailyPanel">
            <div class="day-panel-header">
              <div style="display:flex; justify-content:space-between; align-items:center; gap:8px;">
                <span class="branch-tag">Left • Pulse Pilates Jakarta</span>
                <span class="selectedDateBadgePulse" style="font-size:0.74rem; font-weight:700; color:var(--muted);"></span>
              </div>
              <h3 class="selectedDateTitleSync" style="font-size:1.35rem; margin-top:4px;">Kamis, 17 Desember 2026</h3>
            </div>

            <div class="holidayBannerSync"></div>
            <div style="font-size:0.73rem; color:var(--muted); font-weight:600; margin-bottom:8px;">Ketik kelas Pulse Pilates (06:00 – 19:00) & tekan Enter / Simpan:</div>
            <div id="daySessionsListPulse"></div>

            <div style="display:flex; gap:8px; margin-top:12px;">
              <button class="btn btn-gold" style="flex:1; justify-content:center;" onclick="openBookingModalForBranch('Pulse Pilates Jakarta')">✨ Booking Pulse Pilates</button>
              <button class="btn btn-primary admin-only" onclick="openSessionModalForBranch('Pulse Pilates Jakarta')">+ Sesi</button>
            </div>
          </aside>

          <!-- RIGHT: DAILY SCHEDULE CIBUBUR PILATES -->
          <aside class="day-panel" id="cibuburDailyPanel">
            <div class="day-panel-header">
              <div style="display:flex; justify-content:space-between; align-items:center; gap:8px;">
                <span class="branch-tag" style="background:var(--sage);">Right • Cibubur Pilates</span>
                <span class="selectedDateBadgeCibubur" style="font-size:0.74rem; font-weight:700; color:var(--muted);"></span>
              </div>
              <h3 class="selectedDateTitleSync" style="font-size:1.35rem; margin-top:4px;">Kamis, 17 Desember 2026</h3>
            </div>

            <div class="holidayBannerSync"></div>
            <div style="font-size:0.73rem; color:var(--muted); font-weight:600; margin-bottom:8px;">Ketik kelas Cibubur Pilates (06:00 – 19:00) & tekan Enter / Simpan:</div>
            <div id="daySessionsListCibubur"></div>

            <div style="display:flex; gap:8px; margin-top:12px;">
              <button class="btn btn-gold" style="flex:1; justify-content:center;" onclick="openBookingModalForBranch('Cibubur Pilates')">✨ Booking Cibubur Pilates</button>
              <button class="btn btn-primary admin-only" onclick="openSessionModalForBranch('Cibubur Pilates')">+ Sesi</button>
            </div>
          </aside>
        </div>
      </div>
    </section>

    <!-- ==================== PAGE 2: TEACHER RESMI ==================== -->
    <section id="page-teachers" class="page-view">
      <div class="subpage-header">
        <div>
          <h2>👩‍🏫 Tim Teacher Resmi Studio</h2>
          <p>Klik pada nama atau kartu Teacher (<strong>Mila, Niken, Bunga, Safi</strong>) untuk membuka halaman profil lengkap beserta koleksi foto & video mengajar.</p>
        </div>
        <div class="subpage-nav-btns">
          <button type="button" class="btn btn-primary" onclick="openTeacherMediaModal()">🎬 + Upload Video / Foto Mengajar</button>
          <button type="button" class="btn btn-gold" onclick="openBookingModal()">✨ Booking Teacher + Invoice</button>
          <button type="button" class="btn" onclick="openInNewBrowserTab('teachers')">↗ Buka di Tab Baru</button>
          <button type="button" class="btn" onclick="navigateToPage('calendar')">← Kembali ke Kalender</button>
        </div>
      </div>
      <div class="cards-grid-4" id="teachersPageGrid"></div>
    </section>

    <!-- ==================== PAGE 2B: DETAIL PROFIL, FOTO & VIDEO MENGAJAR TEACHER ==================== -->
    <section id="page-teacher-detail" class="page-view">
      <div class="subpage-header" id="teacherDetailHeader"></div>
      <div id="teacherDetailBody"></div>
    </section>

    <!-- ==================== PAGE 3: LOKASI & GOOGLE MAPS ==================== -->
    <section id="page-locations" class="page-view">
      <div class="subpage-header">
        <div>
          <h2>📍 Lokasi & Peta Google Maps</h2>
          <p>Kunjungi dua cabang studio resmi kami di Cibubur dan Jakarta dengan fasilitas Reformer modern dan suasana privat yang menenangkan.</p>
        </div>
        <div class="subpage-nav-btns">
          <button class="btn" onclick="openInNewBrowserTab('locations')">↗ Buka di Tab Baru</button>
          <button class="btn" onclick="navigateToPage('calendar')">← Kembali ke Kalender</button>
        </div>
      </div>
      <div class="cards-grid-2" id="locationsPageGrid"></div>
    </section>

    <!-- ==================== PAGE 4: GALLERY STUDIO (SPLIT LEFT: PULSE, RIGHT: CIBUBUR) ==================== -->
    <section id="page-gallery" class="page-view">
      <div class="subpage-header">
        <div>
          <h2>🖼️ Gallery Ruang Latihan, Reformer & Video</h2>
          <p>Galeri dipisah dua kolom berdampingan: <strong>Kiri untuk Pulse Pilates Jakarta</strong> dan <strong>Kanan untuk Cibubur Pilates</strong> (mendukung Foto & Video).</p>
        </div>
        <div class="subpage-nav-btns">
          <button type="button" class="btn btn-gold" onclick="openAddGalleryModal()">🎬 + Tambah Foto / Video</button>
          <button type="button" class="btn" onclick="openInNewBrowserTab('gallery')">↗ Buka di Tab Baru</button>
          <button type="button" class="btn" onclick="navigateToPage('calendar')">← Kembali ke Kalender</button>
        </div>
      </div>

      <div class="dual-gallery-columns">
        <!-- LEFT COLUMN: PULSE PILATES JAKARTA -->
        <div class="gallery-branch-panel">
          <div class="gallery-branch-header">
            <div>
              <span class="branch-tag" style="margin-bottom:4px; display:inline-block;">Left • Cabang Jakarta</span>
              <h3 style="font-size:1.55rem; color:var(--ink);">Pulse Pilates Jakarta</h3>
            </div>
            <div style="display:flex; gap:6px; flex-wrap:wrap;">
              <button type="button" class="btn btn-sm btn-gold" onclick="openAddGalleryModal('Pulse Pilates Jakarta')">🎬 + Tambah Foto / Video</button>
            </div>
          </div>
          <div class="gallery-grid" id="galleryPulseGrid"></div>
        </div>

        <!-- RIGHT COLUMN: CIBUBUR PILATES -->
        <div class="gallery-branch-panel">
          <div class="gallery-branch-header">
            <div>
              <span class="branch-tag" style="background:var(--sage); margin-bottom:4px; display:inline-block;">Right • Cabang Cibubur</span>
              <h3 style="font-size:1.55rem; color:var(--ink);">Cibubur Pilates</h3>
            </div>
            <div style="display:flex; gap:6px; flex-wrap:wrap;">
              <button type="button" class="btn btn-sm btn-gold" onclick="openAddGalleryModal('Cibubur Pilates')">🎬 + Tambah Foto / Video</button>
            </div>
          </div>
          <div class="gallery-grid" id="galleryCibuburGrid"></div>
        </div>
      </div>
    </section>

    <!-- ==================== PAGE 5: PAKET, PRICELIST & FAQ ==================== -->
    <section id="page-packages" class="page-view">
      <div class="subpage-header">
        <div>
          <h2>💎 Paket Kelas, Pricelist Resmi & FAQ</h2>
          <p>Pricelist dipisahkan untuk <strong>Pulse Pilates Jakarta</strong> (atas) dan <strong>Cibubur Pilates</strong> (bawah), serta terhubung otomatis ke Invoice saat Booking.</p>
        </div>
        <div class="subpage-nav-btns">
          <button class="btn btn-gold admin-only" onclick="openEditPricelistModal()">✎ Edit Harga Pricelist</button>
          <button class="btn" onclick="openInNewBrowserTab('packages')">↗ Buka di Tab Baru</button>
          <button class="btn" onclick="navigateToPage('calendar')">← Kembali ke Kalender</button>
        </div>
      </div>

      <!-- TOP SECTION: PRICELIST PULSE PILATES JAKARTA -->
      <div style="margin-bottom:28px;">
        <div style="display:flex; align-items:center; justify-content:space-between; flex-wrap:wrap; gap:8px; margin-bottom:14px;">
          <div style="display:flex; align-items:center; gap:10px; flex-wrap:wrap;">
            <span class="branch-tag" style="font-size:0.78rem; padding:4px 12px;">📍 Cabang Jakarta</span>
            <h3 style="font-size:1.75rem; color:var(--ink); margin:0;">Pricelist — Pulse Pilates Jakarta</h3>
          </div>
          <div style="display:flex; align-items:center; gap:8px; flex-wrap:wrap;">
            <span style="font-size:0.78rem; color:var(--muted);">Berlaku untuk Pulse Pilates Jakarta</span>
            <button type="button" class="btn btn-sm btn-gold admin-only" onclick="openEditPricelistModal('Pulse Pilates Jakarta')">✎ Edit Pricelist Jakarta</button>
          </div>
        </div>
        <div class="cards-grid-5" id="packagesJakartaGrid"></div>
      </div>

      <!-- BOTTOM SECTION: PRICELIST CIBUBUR PILATES -->
      <div style="margin-bottom:28px; padding-top:22px; border-top:1.5px dashed rgba(212,175,55,0.55);">
        <div style="display:flex; align-items:center; justify-content:space-between; flex-wrap:wrap; gap:8px; margin-bottom:14px;">
          <div style="display:flex; align-items:center; gap:10px; flex-wrap:wrap;">
            <span class="branch-tag" style="background:var(--sage); font-size:0.78rem; padding:4px 12px;">📍 Cabang Cibubur</span>
            <h3 style="font-size:1.75rem; color:var(--ink); margin:0;">Pricelist — Cibubur Pilates</h3>
          </div>
          <div style="display:flex; align-items:center; gap:8px; flex-wrap:wrap;">
            <span style="font-size:0.78rem; color:var(--muted);">Berlaku untuk Cibubur Pilates</span>
            <button type="button" class="btn btn-sm btn-gold admin-only" onclick="openEditPricelistModal('Cibubur Pilates')">✎ Edit Pricelist Cibubur</button>
          </div>
        </div>
        <div class="cards-grid-5" id="packagesCibuburGrid"></div>
      </div>

      <div class="luxury-card">
        <h3 style="font-size:1.6rem; margin-bottom:14px; color:var(--sage-dark);">❓ Pertanyaan yang Sering Diajukan (FAQ)</h3>
        <div id="faqPageList" class="cards-grid-4"></div>
      </div>
    </section>

    <!-- ==================== PAGE 6: CONTACT ME ==================== -->
    <section id="page-contact" class="page-view">
      <div class="subpage-header">
        <div>
          <h2>📞 Contact Me & Layanan Admin</h2>
          <p>Hubungi langsung tim admin cabang Cibubur atau Jakarta untuk konsultasi jadwal, paket privat, maupun reservasi.</p>
        </div>
        <div class="subpage-nav-btns">
          <button class="btn" onclick="openInNewBrowserTab('contact')">↗ Buka di Tab Baru</button>
          <button class="btn" onclick="navigateToPage('calendar')">← Kembali ke Kalender</button>
        </div>
      </div>

      <div class="cards-grid-2">
        <div class="luxury-card" id="contactCardsContainer"></div>
        <div class="luxury-card">
          <h3 style="font-size:1.5rem; margin-bottom:12px;">✉️ Kirim Pesan Langsung ke Admin</h3>
          <form onsubmit="submitQuickContactWA(event)">
            <div class="form-group">
              <label>Nama Lengkap</label>
              <input type="text" id="contactName" class="form-control" required placeholder="Contoh: Nadya Putri" />
            </div>
            <div class="form-group">
              <label>Cabang Tujuan</label>
              <select id="contactBranch" class="form-control">
                <option value="Cibubur Pilates">Cibubur Pilates</option>
                <option value="Pulse Pilates Jakarta">Pulse Pilates Jakarta</option>
              </select>
            </div>
            <div class="form-group">
              <label>Pesan / Pertanyaan</label>
              <textarea id="contactMsg" class="form-control" rows="4" required placeholder="Halo Admin, saya ingin menanyakan jadwal Reformer untuk minggu ini..."></textarea>
            </div>
            <button type="submit" class="btn btn-gold" style="width:100%; justify-content:center; padding:11px;">📲 Kirim ke WhatsApp Admin</button>
          </form>
        </div>
      </div>
    </section>

    <!-- ==================== PAGE 7: AJAKAN KERJA SAMA ==================== -->
    <section id="page-collab" class="page-view">
      <div class="subpage-header">
        <div>
          <h2>🤝 Ajakan Kerja Sama & Kolaborasi</h2>
          <p>Buka peluang kemitraan bersama Pulse & Cibubur Pilates untuk program kesehatan perusahaan, aktivasi brand, hingga acara privat.</p>
        </div>
        <div class="subpage-nav-btns">
          <button class="btn" onclick="openInNewBrowserTab('collab')">↗ Buka di Tab Baru</button>
          <button class="btn" onclick="navigateToPage('calendar')">← Kembali ke Kalender</button>
        </div>
      </div>

      <div class="cards-grid-4" style="margin-bottom:24px;">
        <div class="luxury-card">
          <div style="font-size:1.8rem; margin-bottom:8px;">🏢</div>
          <h3 style="font-size:1.35rem; margin-bottom:6px;">Corporate Wellness</h3>
          <p style="font-size:0.84rem; color:var(--muted);">Program latihan postur & core khusus tim perusahaan untuk meningkatkan kebugaran serta produktivitas kerja.</p>
        </div>
        <div class="luxury-card">
          <div style="font-size:1.8rem; margin-bottom:8px;">✨</div>
          <h3 style="font-size:1.35rem; margin-bottom:6px;">Brand Activation</h3>
          <p style="font-size:0.84rem; color:var(--muted);">Kolaborasi acara pop-up, product gifting, dan sesi latihan eksklusif bersama komunitas wellness aktif kami.</p>
        </div>
        <div class="luxury-card">
          <div style="font-size:1.8rem; margin-bottom:8px;">🏛️</div>
          <h3 style="font-size:1.35rem; margin-bottom:6px;">Private Studio Rental</h3>
          <p style="font-size:0.84rem; color:var(--muted);">Penyewaan studio penuh lengkap dengan mesin Reformer untuk bridal shower, community gathering, maupun sesi foto.</p>
        </div>
        <div class="luxury-card">
          <div style="font-size:1.8rem; margin-bottom:8px;">🎓</div>
          <h3 style="font-size:1.35rem; margin-bottom:6px;">Guest Teacher & Workshop</h3>
          <p style="font-size:0.84rem; color:var(--muted);">Kemitraan pelatihan sertifikasi, anatomi gerak, dan workshop spesial bersama praktisi pilates & fisioterapi.</p>
        </div>
      </div>

      <div class="luxury-card" style="max-width:760px; margin:0 auto;">
        <h3 style="font-size:1.6rem; margin-bottom:14px;">📋 Formulir Pengajuan Kerja Sama</h3>
        <form onsubmit="submitCollabProposal(event)">
          <div class="form-grid">
            <div class="form-group">
              <label>Nama PIC / Perwakilan</label>
              <input type="text" id="collabPic" class="form-control" required placeholder="Nama Anda" />
            </div>
            <div class="form-group">
              <label>Nama Brand / Perusahaan / Komunitas</label>
              <input type="text" id="collabBrand" class="form-control" required placeholder="PT / Brand / Komunitas" />
            </div>
            <div class="form-group">
              <label>Skema Kerja Sama</label>
              <select id="collabType" class="form-control">
                <option value="Corporate Wellness & Office Pilates">Corporate Wellness & Office Pilates</option>
                <option value="Brand Activation & Pop-Up Event">Brand Activation & Pop-Up Event</option>
                <option value="Private Studio & Event Rental">Private Studio & Event Rental</option>
                <option value="Guest Teacher & Workshop">Guest Teacher & Workshop</option>
              </select>
            </div>
            <div class="form-group">
              <label>Pilihan Cabang Studio</label>
              <select id="collabBranch" class="form-control">
                <option value="Cibubur Pilates">Cibubur Pilates</option>
                <option value="Pulse Pilates Jakarta">Pulse Pilates Jakarta</option>
                <option value="Kedua Cabang (Cibubur & Jakarta)">Kedua Cabang (Cibubur & Jakarta)</option>
              </select>
            </div>
            <div class="form-group">
              <label>Estimasi Tanggal Acara</label>
              <input type="date" id="collabDate" class="form-control" required />
            </div>
            <div class="form-group">
              <label>Estimasi Jumlah Peserta</label>
              <input type="number" id="collabPax" class="form-control" min="1" value="10" />
            </div>
          </div>
          <div class="form-group">
            <label>Detail Konsep / Kebutuhan Kolaborasi</label>
            <textarea id="collabNotes" class="form-control" rows="3" required placeholder="Ceritakan gambaran acara atau bentuk kerja sama yang diinginkan..."></textarea>
          </div>
          <div style="display:flex; flex-wrap:wrap; gap:10px; margin-top:8px;">
            <button type="submit" class="btn btn-gold" style="flex:1; justify-content:center; padding:11px;">📲 Ajukan via WhatsApp Manajemen</button>
            <button type="button" class="btn" onclick="sendCollabEmail()">✉️ Kirim via Email Studio</button>
          </div>
        </form>
      </div>
    </section>

  </main>

  <footer class="studio-footer">
    © 2026 Pulse &amp; Cibubur Pilates • Created by Khalifa Aziz
  </footer>

  <!-- ==================== MODAL: BOOKING KLIEN & INVOICE PRICELIST ==================== -->
  <div id="bookingModal" class="modal-backdrop">
    <div class="modal-box" style="max-width:680px;">
      <div class="modal-header">
        <h3>✨ Booking Teacher & Invoice Otomatis</h3>
        <button class="close-btn" onclick="closeModal('bookingModal')">✕</button>
      </div>

      <div class="modal-tabs">
        <button type="button" id="tabBtnNewBooking" class="modal-tab-btn active" onclick="switchBookingModalTab('form')">📝 Form Booking Baru</button>
        <button type="button" id="tabBtnInvoiceReceipt" class="modal-tab-btn" onclick="switchBookingModalTab('receipt')">🧾 Bukti Invoice Terakhir</button>
        <button type="button" id="tabBtnInvoiceHistory" class="modal-tab-btn" onclick="switchBookingModalTab('history')">📚 Riwayat Invoice (<span id="invoiceCountBadge">0</span>)</button>
      </div>

      <!-- TAB 1: FORM BOOKING BARU -->
      <div id="bookingTabForm">
        <form onsubmit="submitClientBookingWithInvoice(event)">
          <div class="form-grid">
            <div class="form-group">
              <label>Nama Lengkap Klien *</label>
              <input type="text" id="bookClientName" class="form-control" required placeholder="Contoh: Clarissa Wijaya" />
            </div>
            <div class="form-group">
              <label>Nomor WhatsApp Klien *</label>
              <input type="tel" id="bookClientPhone" class="form-control" required placeholder="0812xxxxxxxx" />
            </div>
            <div class="form-group">
              <label>Cabang Studio *</label>
              <select id="bookBranch" class="form-control" onchange="populateAvailableSessionsForBooking()">
                <option value="Cibubur Pilates">Cibubur Pilates</option>
                <option value="Pulse Pilates Jakarta">Pulse Pilates Jakarta</option>
              </select>
            </div>
            <div class="form-group">
              <label>Pilih Teacher Resmi *</label>
              <select id="bookTeacher" class="form-control" onchange="populateAvailableSessionsForBooking()">
                <option value="Mila">Teacher Mila</option>
                <option value="Niken">Teacher Niken</option>
                <option value="Bunga">Teacher Bunga</option>
                <option value="Safi">Teacher Safi</option>
              </select>
            </div>
            <div class="form-group">
              <label>Tanggal Latihan *</label>
              <input type="date" id="bookDate" class="form-control" required onchange="populateAvailableSessionsForBooking()" />
            </div>
            <div class="form-group">
              <label>Pilih Jadwal Kelas / Jam *</label>
              <select id="bookSessionSelect" class="form-control" onchange="autoMatchPricelistFromSession()"></select>
            </div>
          </div>

          <div class="form-grid">
            <div class="form-group">
              <label>Paket Kelas (Sesuai Pricelist Resmi) *</label>
              <select id="bookPackageSelect" class="form-control" onchange="recalculateBookingInvoice()"></select>
            </div>
            <div class="form-group">
              <label>Diskon / Potongan Promo (Rp)</label>
              <input type="number" id="bookDiscount" class="form-control" min="0" step="5000" value="0" oninput="recalculateBookingInvoice()" />
            </div>
            <div class="form-group">
              <label>Metode Pembayaran</label>
              <select id="bookPaymentMethod" class="form-control" onchange="recalculateBookingInvoice()">
                <option value="Transfer Bank (BCA / Mandiri)">Transfer Bank (BCA / Mandiri)</option>
                <option value="QRIS Pulse Pilates">QRIS Pulse Pilates</option>
                <option value="Tunai / Cash di Studio">Tunai / Cash di Studio</option>
                <option value="Potong Kuota Paket Member">Potong Kuota Paket Member</option>
              </select>
            </div>
            <div class="form-group">
              <label>Status Pembayaran Invoice</label>
              <select id="bookPaymentStatus" class="form-control" onchange="recalculateBookingInvoice()">
                <option value="UNPAID">Menunggu Pembayaran (Unpaid)</option>
                <option value="PAID">Lunas (Paid)</option>
              </select>
            </div>
          </div>

          <div class="invoice-summary-box">
            <div style="display:flex; justify-content:space-between; font-size:0.82rem; color:var(--muted); margin-bottom:4px;">
              <span>Harga Paket Pricelist:</span>
              <strong id="calcBasePrice" style="color:var(--ink);">Rp 275.000</strong>
            </div>
            <div style="display:flex; justify-content:space-between; font-size:0.82rem; color:var(--muted); margin-bottom:6px;">
              <span>Potongan / Diskon:</span>
              <strong id="calcDiscountPrice" style="color:var(--holiday-red);">- Rp 0</strong>
            </div>
            <div style="display:flex; justify-content:space-between; align-items:center; border-top:1px dashed rgba(212,175,55,0.7); padding-top:8px;">
              <span style="font-weight:800; font-size:0.9rem; color:var(--sage-dark);">TOTAL TAGIHAN INVOICE:</span>
              <span id="calcTotalPrice" style="font-family:'Tenor Sans',serif; font-size:1.65rem; font-weight:700; color:var(--pulse-black);">Rp 275.000</span>
            </div>
          </div>

          <div class="form-group">
            <label>Catatan Kondisi Tubuh / Permintaan Khusus</label>
            <input type="text" id="bookNotes" class="form-control" placeholder="Contoh: Pemula Reformer, fokus postur bahu / punggung bawah" />
          </div>

          <button type="submit" class="btn btn-gold" style="width:100%; justify-content:center; padding:12px; font-size:0.9rem;">
            🧾 Konfirmasi Booking & Terbitkan Invoice
          </button>
        </form>
      </div>

      <!-- TAB 2: BUKTI INVOICE DIGITAL -->
      <div id="bookingTabReceipt" style="display:none;">
        <div id="printableInvoiceArea" class="invoice-paper"></div>
        <div style="display:flex; flex-wrap:wrap; gap:8px; margin-top:14px;" id="invoiceActionButtons"></div>
      </div>

      <!-- TAB 3: RIWAYAT INVOICE -->
      <div id="bookingTabHistory" style="display:none;">
        <div id="invoiceHistoryList"></div>
      </div>
    </div>
  </div>

  <!-- ==================== MODAL: TAMBAH / EDIT JADWAL ==================== -->
  <div id="sessionModal" class="modal-backdrop">
    <div class="modal-box">
      <div class="modal-header">
        <h3 id="sessionModalTitle">+ Tambah Jadwal Kelas</h3>
        <button class="close-btn" onclick="closeModal('sessionModal')">✕</button>
      </div>
      <form onsubmit="saveSessionForm(event)">
        <input type="hidden" id="editSessionId" />
        <div class="form-grid">
          <div class="form-group">
            <label>Nama Kelas *</label>
            <input type="text" id="sessTitle" class="form-control" required placeholder="Contoh: Morning Reformer Flow" />
          </div>
          <div class="form-group">
            <label>Cabang Studio *</label>
            <select id="sessBranch" class="form-control">
              <option value="Cibubur Pilates">Cibubur Pilates</option>
              <option value="Pulse Pilates Jakarta">Pulse Pilates Jakarta</option>
            </select>
          </div>
          <div class="form-group">
            <label>Teacher Resmi *</label>
            <select id="sessTeacher" class="form-control">
              <option value="Mila">Mila</option>
              <option value="Niken">Niken</option>
              <option value="Bunga">Bunga</option>
              <option value="Safi">Safi</option>
            </select>
          </div>
          <div class="form-group">
            <label>Kategori Kelas *</label>
            <select id="sessCategory" class="form-control">
              <option value="reformer">Reformer Group</option>
              <option value="mat">Mat & Core</option>
              <option value="private">Private 1-on-1</option>
              <option value="prenatal">Prenatal / Rehab</option>
            </select>
          </div>
          <div class="form-group">
            <label>Tanggal *</label>
            <input type="date" id="sessDate" class="form-control" required />
          </div>
          <div class="form-group">
            <label>Jam Mulai — Selesai *</label>
            <div style="display:flex; gap:6px;">
              <input type="time" id="sessStart" class="form-control" value="09:00" required />
              <input type="time" id="sessEnd" class="form-control" value="10:00" required />
            </div>
          </div>
          <div class="form-group">
            <label>Kapasitas Maksimal</label>
            <input type="number" id="sessCapacity" class="form-control" min="1" max="20" value="6" />
          </div>
          <div class="form-group" id="repeatGroup">
            <label>Ulangi Mingguan (Opsional)</label>
            <select id="sessRepeatWeeks" class="form-control">
              <option value="1">Hanya 1x pada tanggal ini</option>
              <option value="4">Ulangi 4 Minggu (1 Bulan)</option>
              <option value="12">Ulangi 12 Minggu (3 Bulan)</option>
              <option value="24">Ulangi 24 Minggu (6 Bulan)</option>
            </select>
          </div>
        </div>
        <div class="form-group">
          <label>Catatan Kelas</label>
          <input type="text" id="sessNotes" class="form-control" placeholder="Level kelas, alat tambahan, dll." />
        </div>
        <button type="submit" class="btn btn-primary" style="width:100%; justify-content:center; padding:11px;">Simpan Jadwal</button>
      </form>
    </div>
  </div>

  <!-- ==================== MODAL: HARI LIBUR ==================== -->
  <div id="holidayModal" class="modal-backdrop">
    <div class="modal-box">
      <div class="modal-header">
        <h3>🗓️ Manajemen Hari Libur Studio</h3>
        <button class="close-btn" onclick="closeModal('holidayModal')">✕</button>
      </div>
      <form onsubmit="addHoliday(event)" style="margin-bottom:16px;">
        <div class="form-grid">
          <div class="form-group">
            <label>Tanggal Libur</label>
            <input type="date" id="holDate" class="form-control" required />
          </div>
          <div class="form-group">
            <label>Keterangan Hari Libur</label>
            <input type="text" id="holName" class="form-control" required placeholder="Contoh: Libur Tahun Baru / Cuti Bersama" />
          </div>
        </div>
        <button type="submit" class="btn btn-primary" style="width:100%; justify-content:center;">+ Tambah Hari Libur</button>
      </form>
      <div id="holidayListContainer"></div>
    </div>
  </div>

  <!-- ==================== MODAL: PENGATURAN STUDIO ==================== -->
  <div id="settingsModal" class="modal-backdrop">
    <div class="modal-box">
      <div class="modal-header">
        <h3>⚙️ Pengaturan Studio, Kontak WA & PIN Admin</h3>
        <button class="close-btn" onclick="closeModal('settingsModal')">✕</button>
      </div>
      <form onsubmit="saveSettingsForm(event)">
        <div class="form-group">
          <label>Nama Utama Studio</label>
          <input type="text" id="setStudioName" class="form-control" required />
        </div>
        <div class="form-group">
          <label>Tagline Header</label>
          <input type="text" id="setStudioSubtitle" class="form-control" required />
        </div>
        <div class="form-grid">
          <div class="form-group">
            <label>WhatsApp Admin Cibubur (628...)</label>
            <input type="text" id="setWaCibubur" class="form-control" placeholder="6281234567890" />
          </div>
          <div class="form-group">
            <label>WhatsApp Admin Jakarta (628...)</label>
            <input type="text" id="setWaJakarta" class="form-control" placeholder="6281298765432" />
          </div>
          <div class="form-group">
            <label>Email Resmi Studio</label>
            <input type="email" id="setStudioEmail" class="form-control" placeholder="hello@pulsepilates.id" />
          </div>
          <div class="form-group">
            <label>PIN Mode Admin</label>
            <input type="text" id="setAdminPin" class="form-control" placeholder="1234" />
          </div>
        </div>
        <button type="submit" class="btn btn-primary" style="width:100%; justify-content:center; padding:11px;">Simpan Pengaturan</button>
      </form>
    </div>
  </div>

  <!-- ==================== MODAL: EDIT PRICELIST (ADMIN ONLY) ==================== -->
  <div id="pricelistModal" class="modal-backdrop">
    <div class="modal-box">
      <div class="modal-header">
        <h3>💎 Edit Harga Paket Pricelist</h3>
        <button class="close-btn" onclick="closeModal('pricelistModal')">✕</button>
      </div>
      <form onsubmit="savePricelistForm(event)">
        <div id="pricelistEditFields"></div>
        <button type="submit" class="btn btn-gold" style="width:100%; justify-content:center; padding:11px;">Simpan Perubahan Pricelist</button>
      </form>
    </div>
  </div>

  <!-- ==================== MODAL: TAMBAH GALLERY STUDIO (FILE & LINK FOTO/VIDEO) ==================== -->
  <div id="addGalleryModal" class="modal-backdrop">
    <div class="modal-box">
      <div class="modal-header">
        <h3>🎬 Tambah Foto / Video ke Gallery Studio</h3>
        <button type="button" class="close-btn" onclick="closeModal('addGalleryModal')">✕</button>
      </div>
      <form onsubmit="saveGalleryItem(event)">
        <div class="form-grid">
          <div class="form-group">
            <label>Cabang Studio Gallery *</label>
            <select id="galBranchSelect" class="form-control">
              <option value="Pulse Pilates Jakarta">Left • Pulse Pilates Jakarta</option>
              <option value="Cibubur Pilates">Right • Cibubur Pilates</option>
            </select>
          </div>
          <div class="form-group">
            <label>Jenis Media *</label>
            <select id="galMediaTypeSelect" class="form-control">
              <option value="photo">📸 Foto Studio</option>
              <option value="video">🎬 Video Studio (YouTube / Google Drive / MP4)</option>
            </select>
          </div>
        </div>

        <div class="form-group">
          <label>Upload File Foto / Video dari Perangkat (Opsional)</label>
          <input type="file" id="galLaptopFileInput" class="form-control" accept="image/*,video/*" onchange="previewGalleryLaptopFiles(event)" />
          <div id="galLaptopSelectedPreview" style="display:flex; flex-wrap:wrap; gap:8px; margin-top:8px;"></div>
        </div>

        <div class="form-group">
          <label>Atau Tempel Link / URL Foto atau Video (Google Drive / YouTube / MP4)</label>
          <input type="url" id="galUrlInput" class="form-control" placeholder="https://drive.google.com/file/d/... atau https://youtube.com/..." />
        </div>

        <div class="form-group">
          <label>Keterangan Foto / Video *</label>
          <input type="text" id="galCaptionInput" class="form-control" required placeholder="Contoh: Ruang Reformer Studio Jakarta" />
        </div>

        <button type="submit" class="btn btn-gold" style="width:100%; justify-content:center; padding:11px;">💾 Simpan & Kunci ke Gallery</button>
      </form>
    </div>
  </div>

  <!-- ==================== MODAL: EDIT FOTO PROFIL TEACHER (FILE & LINK) ==================== -->
  <div id="teacherAvatarEditorModal" class="modal-backdrop">
    <div class="modal-box" style="max-width:480px;">
      <div class="modal-header">
        <h3 id="teacherAvatarModalTitle">👩‍🏫 Edit Foto Profil Teacher</h3>
        <button type="button" class="close-btn" onclick="closeModal('teacherAvatarEditorModal')">✕</button>
      </div>
      <div style="display:flex; justify-content:center; margin-bottom:16px;">
        <div class="teacher-avatar" style="width:102px; height:102px; margin-bottom:0;" id="teacherAvatarModalPreviewBox"></div>
      </div>
      <form onsubmit="saveTeacherAvatarEditor(event)">
        <div class="form-group">
          <label>Upload Foto Profil dari Laptop / HP (JPG / PNG / WebP)</label>
          <input type="file" id="teacherAvatarFileInput" class="form-control" accept="image/*" onchange="previewUploadedTeacherAvatarFile(event)" />
        </div>
        <div class="form-group">
          <label>Atau Tempel Link / URL Foto Teacher (Google Drive / Direct URL)</label>
          <input type="url" id="teacherAvatarUrlInput" class="form-control" placeholder="https://drive.google.com/file/d/..." oninput="previewTeacherAvatarUrlInput(this.value)" />
        </div>
        <div class="form-group">
          <label>Zoom Foto (<span id="teacherAvatarZoomLabel">100%</span>)</label>
          <input type="range" id="teacherAvatarZoomRangeInput" min="80" max="170" value="100" oninput="previewTeacherAvatarZoomInput(this.value)" />
        </div>
        <div style="display:flex; gap:8px; margin-top:12px;">
          <button type="submit" class="btn btn-gold" style="flex:1; justify-content:center;">💾 Simpan & Kunci Foto</button>
          <button type="button" class="btn" onclick="resetTeacherAvatarDefault()">🔄 Reset Inisial</button>
        </div>
      </form>
    </div>
  </div>

  <!-- ==================== MODAL: UPLOAD FOTO & VIDEO MENGAJAR TEACHER ==================== -->
  <div id="teacherMediaModal" class="modal-backdrop">
    <div class="modal-box">
      <div class="modal-header">
        <h3 id="teacherMediaModalTitle">🎬 Upload Foto / Video Mengajar</h3>
        <button type="button" class="close-btn" onclick="closeModal('teacherMediaModal')">✕</button>
      </div>
      <form onsubmit="saveTeacherTeachingMedia(event)">
        <div class="form-grid">
          <div class="form-group">
            <label>Pilih Teacher *</label>
            <select id="mediaTargetTeacher" class="form-control">
              <option value="Mila">Teacher Mila</option>
              <option value="Niken">Teacher Niken</option>
              <option value="Bunga">Teacher Bunga</option>
              <option value="Safi">Teacher Safi</option>
            </select>
          </div>
          <div class="form-group">
            <label>Jenis Media *</label>
            <select id="mediaTypeSelect" class="form-control" onchange="toggleTeacherMediaInputMode()">
              <option value="video">🎬 Video Mengajar</option>
              <option value="photo">📸 Foto Mengajar</option>
            </select>
          </div>
        </div>

        <div class="form-group">
          <label>Judul / Keterangan Sesi *</label>
          <input type="text" id="mediaTitleInput" class="form-control" required placeholder="Contoh: Reformer Spine Stretch — Cibubur" />
        </div>

        <div class="form-group">
          <label id="mediaFileLabel">Pilih File Foto / Video dari Perangkat (HP / Laptop)</label>
          <input type="file" id="mediaFileInput" class="form-control" accept="image/*,video/*" />
          <span style="font-size:0.73rem; color:var(--muted);">Mendukung file gambar (JPG/PNG/WebP) atau video pendek (MP4/MOV) atau tempel tautan URL di bawah.</span>
        </div>

        <div class="form-group">
          <label>Atau Tempel URL Foto / Link Video (YouTube / MP4 / Google Drive)</label>
          <input type="url" id="mediaUrlInput" class="form-control" placeholder="https://www.youtube.com/watch?v=... atau https://drive.google.com/file/d/..." />
        </div>

        <div class="form-group" style="display:flex; flex-direction:row; align-items:center; gap:8px;">
          <input type="checkbox" id="mediaSetAsAvatar" />
          <label for="mediaSetAsAvatar" style="margin:0; cursor:pointer;">Jadikan foto ini sebagai foto profil lingkaran Teacher</label>
        </div>

        <button type="submit" class="btn btn-gold" style="width:100%; justify-content:center; padding:11px;">
          ⬆️ Simpan & Kunci di Halaman Teacher
        </button>
      </form>
    </div>
  </div>

  <!-- ==================== MODAL: BACKUP & RESTORE JSON ==================== -->
  <div id="backupModal" class="modal-backdrop">
    <div class="modal-box">
      <div class="modal-header">
        <h3>💾 Backup & Restore Data (JSON)</h3>
        <button class="close-btn" onclick="closeModal('backupModal')">✕</button>
      </div>
      <p style="font-size:0.84rem; color:var(--muted); margin-bottom:14px;">
        Ekspor seluruh jadwal 1 tahun, data invoice klien, hari libur, pricelist, dan pengaturan ke dalam file JSON agar aman dicadangkan.
      </p>
      <div style="display:flex; flex-wrap:wrap; gap:10px; margin-bottom:18px;">
        <button class="btn btn-gold" onclick="exportBackupJSON()">⬇️ Unduh Backup JSON</button>
        <label class="btn" style="cursor:pointer;">
          ⬆️ Impor File JSON
          <input type="file" accept=".json" style="display:none;" onchange="importBackupJSON(event)" />
        </label>
        <button class="btn btn-danger" onclick="resetToDefaultSeed()">🔄 Reset Seluruh Sesi ke 0</button>
      </div>
    </div>
  </div>

  <!-- ==================== MODAL: JADWAL TEACHER (INTERNAL FORM ALA EXCEL) ==================== -->
  <div id="teacherExcelModal" class="modal-backdrop">
    <div class="modal-box" style="max-width:1040px; width:96%;">
      <div class="modal-header">
        <div>
          <h3>📊 Form Jadwal Internal Teacher (Tampilan Excel)</h3>
          <div style="font-size:0.78rem; color:var(--muted);">Kelola jadwal mengajar masing-masing Teacher lengkap dengan Tanggal, Bulan, Jam, Jenis Kelas, dan Nama Klien.</div>
        </div>
        <button class="close-btn" onclick="closeModal('teacherExcelModal')">✕</button>
      </div>

      <div style="display:flex; flex-wrap:wrap; justify-content:space-between; align-items:center; gap:10px; margin-bottom:14px;">
        <div class="modal-tabs" style="margin-bottom:0; border-bottom:none; padding-bottom:0;">
          <button type="button" id="excelTab_Mila" class="modal-tab-btn active" onclick="switchTeacherExcelTab('Mila')">👩‍🏫 Teacher Mila</button>
          <button type="button" id="excelTab_Niken" class="modal-tab-btn" onclick="switchTeacherExcelTab('Niken')">👩‍🏫 Teacher Niken</button>
          <button type="button" id="excelTab_Bunga" class="modal-tab-btn" onclick="switchTeacherExcelTab('Bunga')">👩‍🏫 Teacher Bunga</button>
          <button type="button" id="excelTab_Safi" class="modal-tab-btn" onclick="switchTeacherExcelTab('Safi')">👩‍🏫 Teacher Safi</button>
        </div>

        <div style="display:flex; flex-wrap:wrap; gap:8px; align-items:center;">
          <select id="excelMonthFilter" class="select-pill" onchange="renderTeacherExcelTable()">
            <option value="ALL">📅 Semua Bulan</option>
            <option value="01">Januari</option>
            <option value="02">Februari</option>
            <option value="03">Maret</option>
            <option value="04">April</option>
            <option value="05">Mei</option>
            <option value="06">Juni</option>
            <option value="07">Juli</option>
            <option value="08">Agustus</option>
            <option value="09">September</option>
            <option value="10">Oktober</option>
            <option value="11">November</option>
            <option value="12">Desember</option>
          </select>
          <button type="button" class="btn btn-sm btn-primary" onclick="addNewTeacherExcelRow()">+ Tambah Baris</button>
          <button type="button" class="btn btn-sm btn-gold" onclick="exportTeacherExcelCSV()">⬇️ Download Excel (.CSV)</button>
          <button type="button" class="btn btn-sm btn-gold" onclick="exportTeacherSchedulePDF()">📄 Download PDF</button>
          <button type="button" class="btn btn-sm btn-gold" onclick="shareTeacherExcelToGroupWA()">📲 Share ke Grup</button>
        </div>
      </div>

      <div class="list-card" style="max-height:430px; overflow:auto; border:1.5px solid var(--pulse-gold);">
        <table style="min-width:860px; border-collapse:collapse;">
          <thead>
            <tr style="background:#161614;">
              <th style="background:#161614; color:var(--pulse-gold-bright); width:44px; text-align:center; border-right:1px solid #333;">No</th>
              <th style="background:#161614; color:var(--pulse-gold-bright); width:145px; border-right:1px solid #333;">Tanggal</th>
              <th style="background:#161614; color:var(--pulse-gold-bright); width:125px; border-right:1px solid #333;">Bulan</th>
              <th style="background:#161614; color:var(--pulse-gold-bright); width:115px; border-right:1px solid #333;">Jam Kelas</th>
              <th style="background:#161614; color:var(--pulse-gold-bright); width:155px; border-right:1px solid #333;">Jenis Kelas</th>
              <th style="background:#161614; color:var(--pulse-gold-bright); width:165px; border-right:1px solid #333;">Cabang Studio</th>
              <th style="background:#161614; color:var(--pulse-gold-bright); border-right:1px solid #333;">Nama Klien</th>
              <th style="background:#161614; color:var(--pulse-gold-bright); width:56px; text-align:center;">Aksi</th>
            </tr>
          </thead>
          <tbody id="teacherExcelTableBody"></tbody>
        </table>
      </div>

      <div style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:10px; margin-top:12px; font-size:0.78rem; color:var(--muted);">
        <span id="teacherExcelSummaryLabel">Total 0 jadwal tercatat.</span>
        <button type="button" class="btn btn-primary" onclick="addNewTeacherExcelRow()">+ Tambah Baris Jadwal Baru</button>
      </div>

      <div style="margin-top:18px; border-top:1.5px dashed rgba(212,175,55,0.65); padding-top:16px;">
        <div style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:8px; margin-bottom:10px;">
          <strong style="font-size:0.9rem; color:var(--sage-dark);">📋 Pratinjau Rekapan Schedule Semua Teacher (Hal. 1: Pulse Pilates Jakarta • Hal. 2: Cibubur Pilates)</strong>
          <button type="button" class="btn btn-sm btn-gold" onclick="exportTeacherSchedulePDF()">📄 Download PDF (Hal. 1 Pulse • Hal. 2 Cibubur)</button>
        </div>
        <div id="printableTeacherScheduleArea" style="background:#FFFFFF; border:1.5px solid var(--pulse-gold); border-radius:14px; padding:18px; box-shadow:var(--shadow-sm);"></div>
      </div>
    </div>
  </div>

  <!-- ==================== MODAL: LOGIN (ADMIN & CLIENT) & REGISTRASI OTP GMAIL ==================== -->
  <div id="authModal" class="modal-backdrop">
    <div class="modal-box" style="max-width:520px;">
      <div class="modal-header">
        <h3 id="authModalTitle">🔑 Login & Registrasi Akun Studio</h3>
        <button class="close-btn" onclick="closeModal('authModal')">✕</button>
      </div>

      <div id="activeUserAccountBox" style="display:none; background:var(--surface-soft); border:1.5px solid var(--pulse-gold); border-radius:14px; padding:14px 16px; margin-bottom:16px;">
        <div style="display:flex; justify-content:space-between; align-items:center; gap:10px; flex-wrap:wrap;">
          <div>
            <span id="activeUserRoleBadge" class="month-badge">CLIENT</span>
            <div style="font-weight:800; font-size:1rem; margin-top:4px;" id="activeUserNameLabel">-</div>
            <div style="font-size:0.78rem; color:var(--muted);" id="activeUserEmailLabel">-</div>
          </div>
          <button type="button" class="btn btn-danger btn-sm" onclick="logoutCurrentUser()">🚪 Keluar (Logout)</button>
        </div>
      </div>

      <div class="modal-tabs" id="authTabsBar">
        <button type="button" id="tabBtnLoginClient" class="modal-tab-btn active" onclick="switchAuthTab('client')">🧘‍♀️ Login Client</button>
        <button type="button" id="tabBtnLoginAdmin" class="modal-tab-btn" onclick="switchAuthTab('admin')">🛡️ Login Admin</button>
        <button type="button" id="tabBtnRegisterClient" class="modal-tab-btn" onclick="switchAuthTab('register')">✨ Registrasi (OTP Gmail)</button>
      </div>

      <!-- PANEL 1: LOGIN CLIENT -->
      <div id="authPanelClient">
        <form onsubmit="handleClientLogin(event)">
          <div class="form-group">
            <label>Alamat Gmail Terdaftar *</label>
            <input type="email" id="loginClientEmail" class="form-control" required placeholder="namaanda@gmail.com" />
          </div>
          <div class="form-group">
            <label>Password Akun *</label>
            <input type="password" id="loginClientPassword" class="form-control" required placeholder="Masukkan password Anda" />
          </div>
          <button type="submit" class="btn btn-gold" style="width:100%; justify-content:center; padding:11px;">
            🧘‍♀️ Masuk sebagai Client
          </button>
          <p style="font-size:0.78rem; color:var(--muted); text-align:center; margin-top:10px;">
            Belum punya akun? <a href="#" onclick="event.preventDefault(); switchAuthTab('register')" style="color:var(--sage-dark); font-weight:700;">Daftar sekarang & verifikasi OTP Gmail →</a>
          </p>
        </form>
      </div>

      <!-- PANEL 2: LOGIN ADMIN -->
      <div id="authPanelAdmin" style="display:none;">
        <form onsubmit="handleAdminLogin(event)">
          <div class="form-group">
            <label>Email / Username Admin *</label>
            <input type="text" id="loginAdminEmail" class="form-control" required value="admin@pulsepilates.id" placeholder="admin@pulsepilates.id" />
          </div>
          <div class="form-group">
            <label>PIN / Password Admin *</label>
            <input type="password" id="loginAdminPin" class="form-control" required placeholder="Masukkan PIN Admin (Default: 1234)" />
          </div>
          <button type="submit" class="btn btn-primary" style="width:100%; justify-content:center; padding:11px;">
            🔓 Masuk ke Mode Admin Studio
          </button>
        </form>
      </div>

      <!-- PANEL 3: REGISTRASI CLIENT + KODE OTP GMAIL -->
      <div id="authPanelRegister" style="display:none;">
        <form id="registerFormStep1" onsubmit="requestGmailOtpForRegistration(event)">
          <div class="form-grid">
            <div class="form-group">
              <label>Nama Lengkap *</label>
              <input type="text" id="regFullName" class="form-control" required placeholder="Contoh: Clarissa Wijaya" />
            </div>
            <div class="form-group">
              <label>Nomor WhatsApp *</label>
              <input type="tel" id="regPhone" class="form-control" required placeholder="0812xxxxxxxx" />
            </div>
          </div>
          <div class="form-group">
            <label>Alamat Gmail Aktif (Untuk Kode OTP) *</label>
            <input type="email" id="regGmail" class="form-control" required placeholder="namaanda@gmail.com" />
          </div>
          <div class="form-group">
            <label>Buat Password Akun *</label>
            <input type="password" id="regPassword" class="form-control" required minlength="4" placeholder="Minimal 4 karakter" />
          </div>
          <button type="submit" class="btn btn-gold" style="width:100%; justify-content:center; padding:11px;">
            📨 Kirim Kode OTP ke Gmail
          </button>
        </form>

        <div id="registerOtpVerifyBox" style="display:none; margin-top:14px;">
          <div class="gmail-preview-banner">
            <div style="display:flex; justify-content:space-between; align-items:center; gap:8px; margin-bottom:6px;">
              <strong>📧 Verifikasi OTP Gmail Dikirim</strong>
              <a href="https://mail.google.com" target="_blank" rel="noopener" class="btn btn-sm" style="background:#FFFFFF; border-color:#4285F4; color:#1A73E8;">↗ Buka Gmail</a>
            </div>
            <div>Kode OTP 6-digit telah dikirimkan ke <strong id="otpTargetGmailDisplay"></strong>.</div>
            <div style="margin-top:6px; padding:6px 10px; background:#FFFFFF; border-radius:8px; border:1px dashed #4285F4;">
              Kode OTP Anda: <strong id="otpSimulatedCodeDisplay" style="font-size:1rem; letter-spacing:0.15em; color:#0B57D0;">------</strong>
              <span style="font-size:0.72rem; color:var(--muted);"> (atau buka draft/inbox Gmail Anda)</span>
            </div>
          </div>

          <form onsubmit="verifyGmailOtpAndCompleteRegistration(event)">
            <div class="form-group">
              <label>Masukkan 6-Digit Kode OTP Gmail *</label>
              <input type="text" id="regOtpInput" class="form-control otp-digit-box" maxlength="6" required placeholder="000000" />
            </div>
            <div style="display:flex; gap:8px;">
              <button type="submit" class="btn btn-primary" style="flex:1; justify-content:center; padding:11px;">
                ✅ Verifikasi OTP & Aktifkan Akun
              </button>
              <button type="button" class="btn" onclick="resendGmailOtp()">🔄 Kirim Ulang</button>
            </div>
          </form>
        </div>
      </div>
    </div>
  </div>

  <!-- ==================== MODAL: EDIT LOGO STUDIO ==================== -->
  <div id="logoEditorModal" class="modal-backdrop">
    <div class="modal-box" style="max-width:480px;">
      <div class="modal-header">
        <h3 id="logoEditorModalTitle">🖼️ Edit Logo Studio</h3>
        <button type="button" class="close-btn" onclick="closeModal('logoEditorModal')">✕</button>
      </div>
      <div style="display:flex; justify-content:center; margin-bottom:16px;">
        <div class="pulse-logo-badge" style="width:92px; height:92px;" id="logoModalPreviewBox"></div>
      </div>
      <form onsubmit="saveCustomStudioLogo(event)">
        <div class="form-group">
          <label>Upload Gambar Logo dari Laptop / Perangkat (JPG / PNG / WebP)</label>
          <input type="file" id="logoFileUploadInput" class="form-control" accept="image/*" onchange="previewUploadedLogoFile(event)" />
        </div>
        <div class="form-group">
          <label>Atau Tempel URL Gambar Logo (Google Drive / Direct URL)</label>
          <input type="url" id="logoUrlUploadInput" class="form-control" placeholder="https://drive.google.com/file/d/..." oninput="previewLogoUrlInput(this.value)" />
        </div>
        <div class="form-group">
          <label>Zoom Logo (<span id="logoZoomLabel">100%</span>)</label>
          <input type="range" id="logoZoomRangeInput" min="80" max="160" value="100" oninput="previewLogoZoomInput(this.value)" />
        </div>
        <div style="display:flex; gap:8px; margin-top:12px;">
          <button type="submit" class="btn btn-gold" style="flex:1; justify-content:center;">💾 Simpan & Kunci Logo</button>
          <button type="button" class="btn" onclick="resetDefaultStudioLogo()">🔄 Reset Default</button>
        </div>
      </form>
    </div>
  </div>

  <div id="toast" class="toast"></div>

  <script>
    // ==================== LOCKED GOOGLE DRIVE LOGOS & TEACHER AVATARS ====================
    const LOCKED_STUDIO_LOGOS = {
      pulseLogoUrl: 'https://drive.google.com/file/d/1PewK853R8Fc-IWDnBNd6Dn7juevuFy9N/view?usp=drive_link',
      pulseLogoZoom: 100,
      cibuburLogoUrl: 'https://drive.google.com/file/d/1gfiGVd6Ivbu-_L6pQCAJ0UWGoRPREXM6/view?usp=drive_link',
      cibuburLogoZoom: 100
    };

    const LOCKED_TEACHER_AVATARS = {
      Mila: '',
      Niken: 'https://drive.google.com/file/d/1DWLBV_NbAodFcVCpnZ_zkrDRW1cCVFtZ/view?usp=drive_link',
      Bunga: 'https://drive.google.com/file/d/1ZAhTJzMjijgUHuizl17F3tmolsCrmBek/view?usp=drive_link',
      Safi: 'https://drive.google.com/file/d/1cMls_z2s8eXEUPIkS9FXnhuAbZsNRod1/view?usp=drive_link'
    };

    function normalizeGoogleDriveImageUrl(rawUrl) {
      const trimmed = String(rawUrl || '').trim();
      if (!trimmed) return '';
      if (trimmed.startsWith('data:')) return trimmed;
      const fileIdMatch = trimmed.match(/drive\.google\.com\/file\/d\/([a-zA-Z0-9_-]+)/);
      if (fileIdMatch && fileIdMatch[1]) {
        return `https://lh3.googleusercontent.com/d/${fileIdMatch[1]}`;
      }
      const openIdMatch = trimmed.match(/[?&]id=([a-zA-Z0-9_-]+)/);
      if (trimmed.includes('drive.google.com') && openIdMatch && openIdMatch[1]) {
        return `https://lh3.googleusercontent.com/d/${openIdMatch[1]}`;
      }
      return trimmed;
    }

    const normalizeDirectImageUrl = normalizeGoogleDriveImageUrl;
    window.normalizeGoogleDriveImageUrl = normalizeGoogleDriveImageUrl;
    window.normalizeDirectImageUrl = normalizeGoogleDriveImageUrl;

    function renderMediaEmbedOrElement(rawUrl, mediaType, altText) {
      const trimmed = String(rawUrl || '').trim();
      const isVideo = mediaType === 'video' || /^data:video\//i.test(trimmed) || /youtube\.com|youtu\.be|\.mp4(\?|$)|\.mov(\?|$)|\.webm(\?|$)/i.test(trimmed);
      if (!isVideo) {
        const imgUrl = normalizeDirectImageUrl(trimmed);
        return `<img src="${escapeHtmlAttr(imgUrl)}" alt="${escapeHtmlAttr(altText || 'Media Studio')}" onerror="this.src='https://placehold.co/600x400/24221D/F2D377?text=Pulse+Pilates'" />`;
      }
      const ytMatch = trimmed.match(/(?:youtube\.com\/(?:watch\?v=|embed\/|shorts\/)|youtu\.be\/)([a-zA-Z0-9_-]{11})/);
      if (ytMatch && ytMatch[1]) {
        return `<iframe src="https://www.youtube.com/embed/${ytMatch[1]}" title="${escapeHtmlAttr(altText || 'Video')}" allowfullscreen loading="lazy"></iframe>`;
      }
      const driveMatch = trimmed.match(/drive\.google\.com\/file\/d\/([a-zA-Z0-9_-]+)/);
      if (driveMatch && driveMatch[1]) {
        return `<iframe src="https://drive.google.com/file/d/${driveMatch[1]}/preview" title="${escapeHtmlAttr(altText || 'Video Drive')}" allow="autoplay" allowfullscreen loading="lazy"></iframe>`;
      }
      return `<video src="${escapeHtmlAttr(trimmed)}" controls playsinline preload="metadata"></video>`;
    }

    // ==================== PERMANENT MEDIA VAULT (INDEXEDDB LOCK) ====================
    const MEDIA_DB_NAME = 'pulse_cibubur_media_vault_locked_v1';
    const MEDIA_STORE_NAME = 'locked_assets';
    let mediaVaultCache = {
      pulseLogoUrl: normalizeGoogleDriveImageUrl(LOCKED_STUDIO_LOGOS.pulseLogoUrl),
      pulseLogoZoom: LOCKED_STUDIO_LOGOS.pulseLogoZoom,
      cibuburLogoUrl: normalizeGoogleDriveImageUrl(LOCKED_STUDIO_LOGOS.cibuburLogoUrl),
      cibuburLogoZoom: LOCKED_STUDIO_LOGOS.cibuburLogoZoom,
      teacherAvatars: {
        Mila: normalizeGoogleDriveImageUrl(LOCKED_TEACHER_AVATARS.Mila),
        Niken: normalizeGoogleDriveImageUrl(LOCKED_TEACHER_AVATARS.Niken),
        Bunga: normalizeGoogleDriveImageUrl(LOCKED_TEACHER_AVATARS.Bunga),
        Safi: normalizeGoogleDriveImageUrl(LOCKED_TEACHER_AVATARS.Safi)
      },
      teacherAvatarZooms: { Mila: 100, Niken: 100, Bunga: 100, Safi: 100 },
      teacherMedia: { Mila: [], Niken: [], Bunga: [], Safi: [] },
      teacherProfiles: {},
      gallery: null
    };

    function openMediaVaultDB() {
      return new Promise((resolve) => {
        if (!window.indexedDB) {
          resolve(null);
          return;
        }
        const req = indexedDB.open(MEDIA_DB_NAME, 1);
        req.onupgradeneeded = (ev) => {
          const db = ev.target.result;
          if (!db.objectStoreNames.contains(MEDIA_STORE_NAME)) {
            db.createObjectStore(MEDIA_STORE_NAME);
          }
        };
        req.onsuccess = (ev) => resolve(ev.target.result);
        req.onerror = () => resolve(null);
      });
    }

    async function loadLockedMediaFromVault() {
      try {
        const db = await openMediaVaultDB();
        if (!db) return;
        const tx = db.transaction(MEDIA_STORE_NAME, 'readonly');
        const store = tx.objectStore(MEDIA_STORE_NAME);
        const data = await new Promise((resolve) => {
          const getReq = store.get('studio_media_bundle');
          getReq.onsuccess = () => resolve(getReq.result || null);
          getReq.onerror = () => resolve(null);
        });
        if (data && typeof data === 'object') {
          mediaVaultCache = { ...mediaVaultCache, ...data };
          if (mediaVaultCache.pulseLogoUrl) state.settings.studioLogoUrl = normalizeGoogleDriveImageUrl(mediaVaultCache.pulseLogoUrl);
          if (mediaVaultCache.pulseLogoZoom) state.settings.studioLogoZoom = mediaVaultCache.pulseLogoZoom;
          if (mediaVaultCache.cibuburLogoUrl) state.settings.cibuburLogoUrl = normalizeGoogleDriveImageUrl(mediaVaultCache.cibuburLogoUrl);
          if (mediaVaultCache.cibuburLogoZoom) state.settings.cibuburLogoZoom = mediaVaultCache.cibuburLogoZoom;
          if (mediaVaultCache.teacherAvatars && Object.keys(mediaVaultCache.teacherAvatars).length) {
            state.teacherAvatars = { ...state.teacherAvatars, ...mediaVaultCache.teacherAvatars };
          }
          if (mediaVaultCache.teacherAvatarZooms && Object.keys(mediaVaultCache.teacherAvatarZooms).length) {
            state.teacherAvatarZooms = { ...state.teacherAvatarZooms, ...mediaVaultCache.teacherAvatarZooms };
          }
          if (mediaVaultCache.teacherMedia && typeof mediaVaultCache.teacherMedia === 'object') {
            state.teacherMedia = { ...state.teacherMedia, ...mediaVaultCache.teacherMedia };
          }
          if (mediaVaultCache.teacherProfiles && typeof mediaVaultCache.teacherProfiles === 'object') {
            state.teacherProfiles = { ...state.teacherProfiles, ...mediaVaultCache.teacherProfiles };
          }
          if (Array.isArray(mediaVaultCache.gallery) && mediaVaultCache.gallery.length > 0) {
            state.gallery = mediaVaultCache.gallery;
          }
        }
      } catch (err) {
        console.warn('Vault read fallback:', err);
      }
    }

    async function syncLockedMediaToVault() {
      try {
        mediaVaultCache = {
          pulseLogoUrl: (state.settings && state.settings.studioLogoUrl) || '',
          pulseLogoZoom: (state.settings && state.settings.studioLogoZoom) || 100,
          cibuburLogoUrl: (state.settings && state.settings.cibuburLogoUrl) || '',
          cibuburLogoZoom: (state.settings && state.settings.cibuburLogoZoom) || 100,
          teacherAvatars: { ...(state.teacherAvatars || {}) },
          teacherAvatarZooms: { ...(state.teacherAvatarZooms || {}) },
          teacherMedia: JSON.parse(JSON.stringify(state.teacherMedia || {})),
          teacherProfiles: JSON.parse(JSON.stringify(state.teacherProfiles || {})),
          gallery: Array.isArray(state.gallery) ? [...state.gallery] : []
        };
        const db = await openMediaVaultDB();
        if (!db) return;
        await new Promise((resolve) => {
          const tx = db.transaction(MEDIA_STORE_NAME, 'readwrite');
          tx.objectStore(MEDIA_STORE_NAME).put(mediaVaultCache, 'studio_media_bundle');
          tx.oncomplete = () => resolve(true);
          tx.onerror = () => resolve(false);
        });
      } catch (err) {
        console.warn('Vault write warning:', err);
      }
    }

    const DEFAULT_PULSE_LOGO_SVG = window.DEFAULT_PULSE_LOGO_SVG;
    const DEFAULT_CIBUBUR_LOGO_SVG = window.DEFAULT_CIBUBUR_LOGO_SVG;

    let activeEditingLogoSlot = 'pulse';
    let tempLogoDataUrl = '';
    let tempLogoZoom = 100;
    let tempGalleryUploadedFiles = [];
    let activeEditingTeacherAvatar = 'Mila';
    let tempTeacherAvatarUrl = '';
    let tempTeacherAvatarZoom = 100;

    function renderStudioLogoBadge() {
      const pulseBadge = document.getElementById('topbarLogoBadgePulse');
      const cibuburBadge = document.getElementById('topbarLogoBadgeCibubur');

      if (pulseBadge) {
        const pulseUrl = normalizeGoogleDriveImageUrl((state.settings && state.settings.studioLogoUrl) || LOCKED_STUDIO_LOGOS.pulseLogoUrl);
        const pulseZoom = (state.settings && state.settings.studioLogoZoom) || 100;
        if (pulseUrl) {
          pulseBadge.innerHTML = `<img class="studio-logo-img" src="${escapeHtmlAttr(pulseUrl)}" alt="Pulse Pilates Logo" style="transform:scale(${pulseZoom / 100});" onerror="handleStudioLogoError(this, 'pulse')" />`;
        } else {
          pulseBadge.innerHTML = DEFAULT_PULSE_LOGO_SVG;
        }
      }

      if (cibuburBadge) {
        const cibuburUrl = normalizeGoogleDriveImageUrl((state.settings && state.settings.cibuburLogoUrl) || LOCKED_STUDIO_LOGOS.cibuburLogoUrl);
        const cibuburZoom = (state.settings && state.settings.cibuburLogoZoom) || 100;
        if (cibuburUrl) {
          cibuburBadge.innerHTML = `<img class="studio-logo-img" src="${escapeHtmlAttr(cibuburUrl)}" alt="Cibubur Pilates Logo" style="transform:scale(${cibuburZoom / 100});" onerror="handleStudioLogoError(this, 'cibubur')" />`;
        } else {
          cibuburBadge.innerHTML = DEFAULT_CIBUBUR_LOGO_SVG;
        }
      }
    }

    window.openLogoEditorModal = function(slot) {
      activeEditingLogoSlot = slot === 'cibubur' ? 'cibubur' : 'pulse';
      const titleEl = document.getElementById('logoEditorModalTitle');
      if (titleEl) {
        titleEl.textContent = activeEditingLogoSlot === 'cibubur'
          ? '🖼️ Edit Logo Cibubur Pilates'
          : '🖼️ Edit Logo Pulse Pilates';
      }

      if (activeEditingLogoSlot === 'cibubur') {
        tempLogoDataUrl = (state.settings && state.settings.cibuburLogoUrl) || '';
        tempLogoZoom = (state.settings && state.settings.cibuburLogoZoom) || 100;
      } else {
        tempLogoDataUrl = (state.settings && state.settings.studioLogoUrl) || '';
        tempLogoZoom = (state.settings && state.settings.studioLogoZoom) || 100;
      }

      const fileInp = document.getElementById('logoFileUploadInput');
      const urlInp = document.getElementById('logoUrlUploadInput');
      const zoomInp = document.getElementById('logoZoomRangeInput');
      if (fileInp) fileInp.value = '';
      if (urlInp) urlInp.value = tempLogoDataUrl.startsWith('data:') ? '' : tempLogoDataUrl;
      if (zoomInp) zoomInp.value = tempLogoZoom;
      updateLogoModalPreview();
      openModal('logoEditorModal');
    };

    function updateLogoModalPreview() {
      const previewBox = document.getElementById('logoModalPreviewBox');
      const zoomLbl = document.getElementById('logoZoomLabel');
      if (zoomLbl) zoomLbl.textContent = `${tempLogoZoom}%`;
      if (!previewBox) return;
      previewBox.className = `pulse-logo-badge ${activeEditingLogoSlot === 'cibubur' ? 'cibubur-logo-badge' : ''}`;
      if (tempLogoDataUrl) {
        previewBox.innerHTML = `<img src="${escapeHtmlAttr(tempLogoDataUrl)}" alt="Preview Logo" style="width:100%; height:100%; object-fit:cover; transform:scale(${tempLogoZoom / 100});" onerror="handleStudioLogoError(this, '${activeEditingLogoSlot}')" />`;
      } else {
        previewBox.innerHTML = activeEditingLogoSlot === 'cibubur' ? DEFAULT_CIBUBUR_LOGO_SVG : DEFAULT_PULSE_LOGO_SVG;
      }
    }

    window.previewUploadedLogoFile = function(e) {
      const file = e.target.files && e.target.files[0];
      if (!file) return;
      compressImageFileToDataUrl(file, 400, 0.88, (dataUrl) => {
        tempLogoDataUrl = dataUrl;
        updateLogoModalPreview();
      });
    };

    window.previewLogoUrlInput = function(val) {
      tempLogoDataUrl = normalizeGoogleDriveImageUrl(val);
      updateLogoModalPreview();
    };

    window.previewLogoZoomInput = function(val) {
      tempLogoZoom = Number(val || 100);
      updateLogoModalPreview();
    };

    window.saveCustomStudioLogo = function(e) {
      e.preventDefault();
      const typedUrl = normalizeGoogleDriveImageUrl((document.getElementById('logoUrlUploadInput') && document.getElementById('logoUrlUploadInput').value) || '');
      const finalLogoUrl = (tempLogoDataUrl && tempLogoDataUrl.startsWith('data:')) ? tempLogoDataUrl : (typedUrl || tempLogoDataUrl);
      if (activeEditingLogoSlot === 'cibubur') {
        state.settings.cibuburLogoUrl = finalLogoUrl;
        state.settings.cibuburLogoZoom = tempLogoZoom;
      } else {
        state.settings.studioLogoUrl = finalLogoUrl;
        state.settings.studioLogoZoom = tempLogoZoom;
      }
      saveStateToStorage();
      renderStudioLogoBadge();
      closeModal('logoEditorModal');
      showToast(`✅ Logo ${activeEditingLogoSlot === 'cibubur' ? 'Cibubur Pilates' : 'Pulse Pilates'} tersimpan & terkunci permanen!`);
    };

    window.resetDefaultStudioLogo = function() {
      tempLogoDataUrl = activeEditingLogoSlot === 'cibubur'
        ? normalizeGoogleDriveImageUrl(LOCKED_STUDIO_LOGOS.cibuburLogoUrl)
        : normalizeGoogleDriveImageUrl(LOCKED_STUDIO_LOGOS.pulseLogoUrl);
      tempLogoZoom = 100;
      if (activeEditingLogoSlot === 'cibubur') {
        state.settings.cibuburLogoUrl = tempLogoDataUrl;
        state.settings.cibuburLogoZoom = 100;
      } else {
        state.settings.studioLogoUrl = tempLogoDataUrl;
        state.settings.studioLogoZoom = 100;
      }
      saveStateToStorage();
      renderStudioLogoBadge();
      updateLogoModalPreview();
      showToast(`🔄 Logo ${activeEditingLogoSlot === 'cibubur' ? 'Cibubur Pilates' : 'Pulse Pilates'} dikembalikan ke link terkunci.`);
    };

    // ==================== DATA & STATE ====================
    const STORAGE_KEY = 'pulse_cibubur_pilates_v7_clean';

    const MONTH_NAMES = [
      'Januari', 'Februari', 'Maret', 'April', 'Mei', 'Juni',
      'Juli', 'Agustus', 'September', 'Oktober', 'November', 'Desember'
    ];

    const DAY_NAMES = ['Minggu', 'Senin', 'Selasa', 'Rabu', 'Kamis', 'Jumat', 'Sabtu'];

    const OFFICIAL_TEACHERS = [
      {
        name: 'Mila',
        role: 'Senior Reformer & Posture Specialist',
        cert: 'STOTT Pilates Certified • 7+ Tahun Pengalaman',
        bio: 'Berfokus pada keselarasan tulang belakang, penguatan otot inti (deep core), dan transisi gerakan Reformer yang presisi namun mengalir.',
        specialties: ['Reformer Flow', 'Posture Alignment', 'Private 1-on-1']
      },
      {
        name: 'Niken',
        role: 'Dynamic Reformer & Core Instructor',
        cert: 'BASI Pilates Certified • 6+ Tahun Pengalaman',
        bio: 'Menghadirkan sesi latihan dinamis yang memadukan kontrol pernapasan, stabilitas panggul, dan ketahanan otot tubuh menyeluruh.',
        specialties: ['Dynamic Reformer', 'Mat & Core', 'Athletic Conditioning']
      },
      {
        name: 'Bunga',
        role: 'Prenatal, Postnatal & Spine Rehab Specialist',
        cert: 'Polestar Pilates Certified • 6+ Tahun Pengalaman',
        bio: 'Mendampingi klien masa kehamilan, pemulihan pasca-melahirkan, serta rehabilitasi nyeri punggung bawah dengan pendekatan aman dan personal.',
        specialties: ['Prenatal / Postnatal', 'Spine Rehab', 'Gentle Reformer']
      },
      {
        name: 'Safi',
        role: 'Contemporary Reformer & Mobility Coach',
        cert: 'Balanced Body Certified • 5+ Tahun Pengalaman',
        bio: 'Mengutamakan fleksibilitas sendi, keseimbangan tubuh, dan penguatan otot fungsional untuk pemula maupun praktisi tingkat lanjut.',
        specialties: ['Reformer Group', 'Mobility & Stretch', 'Beginner Friendly']
      }
    ];

    const DEFAULT_TEACHER_MEDIA = {
      Mila: [],
      Niken: [],
      Bunga: [],
      Safi: []
    };

    const BRANCHES = [
      {
        name: 'Cibubur Pilates',
        badge: 'Cabang Utama Cibubur',
        address: 'Kawasan Komersial Cibubur, Kota Wisata / Alternatif Cibubur, Jawa Barat',
        hours: 'Senin – Minggu • 07.00 – 20.00 WIB',
        ig: '@cibuburpilates',
        mapsUrl: 'https://maps.app.goo.gl/9HXBN2mEXHPQ7HNk6',
        embedUrl: 'https://www.google.com/maps?q=Cibubur+Pilates&output=embed'
      },
      {
        name: 'Pulse Pilates Jakarta',
        badge: 'Cabang Jakarta',
        address: 'Jl. Lebak Bulus I, Cilandak, Jakarta Selatan, DKI Jakarta',
        hours: 'Senin – Minggu • 07.00 – 20.30 WIB',
        ig: '@pulsepilates_jakarta',
        mapsUrl: 'https://maps.app.goo.gl/ZmoXDSPjvfjAJtxz6',
        embedUrl: 'https://www.google.com/maps?q=Pulse+Pilates+Lebak+Bulus+Jakarta&output=embed'
      }
    ];

    const DEFAULT_PACKAGES = [
      {
        id: 'pkg_jkt_single',
        branch: 'Pulse Pilates Jakarta',
        name: 'Single Group Class (Reformer / Mat)',
        sessions: '1x Sesi • Berlaku 14 Hari',
        price: 300000,
        category: 'reformer',
        desc: 'Sesi drop-in harian kelas Reformer / Mat di cabang Pulse Pilates Jakarta bersama Teacher resmi.'
      },
      {
        id: 'pkg_jkt_5pack',
        branch: 'Pulse Pilates Jakarta',
        name: '5-Session Reformer Pack',
        sessions: '5x Sesi • Berlaku 45 Hari',
        price: 1375000,
        category: 'reformer',
        desc: 'Paket hemat untuk latihan rutin mingguan di Pulse Pilates Jakarta.'
      },
      {
        id: 'pkg_jkt_10pack',
        branch: 'Pulse Pilates Jakarta',
        name: '10-Session Monthly Pass',
        sessions: '10x Sesi • Berlaku 60 Hari',
        price: 2500000,
        category: 'reformer',
        desc: 'Pilihan favorit member aktif Jakarta untuk transformasi postur dan kekuatan otot inti.'
      },
      {
        id: 'pkg_jkt_private',
        branch: 'Pulse Pilates Jakarta',
        name: 'Private 1-on-1 Session',
        sessions: '1x Sesi Privat • 60 Menit',
        price: 600000,
        category: 'private',
        desc: 'Sesi eksklusif satu klien dengan satu Teacher menggunakan Reformer, Cadillac, dan Chair di Jakarta.'
      },
      {
        id: 'pkg_jkt_prenatal',
        branch: 'Pulse Pilates Jakarta',
        name: 'Prenatal / Spine Rehab Session',
        sessions: '1x Sesi Khusus • 60 Menit',
        price: 350000,
        category: 'prenatal',
        desc: 'Program khusus ibu hamil, pemulihan pasca-melahirkan, atau terapi postur tulang belakang di Jakarta.'
      },
      {
        id: 'pkg_cbb_single',
        branch: 'Cibubur Pilates',
        name: 'Single Group Class (Reformer / Mat)',
        sessions: '1x Sesi • Berlaku 14 Hari',
        price: 275000,
        category: 'reformer',
        desc: 'Cocok untuk sesi drop-in harian atau mencoba kelas Reformer / Mat di cabang Cibubur Pilates.'
      },
      {
        id: 'pkg_cbb_5pack',
        branch: 'Cibubur Pilates',
        name: '5-Session Reformer Pack',
        sessions: '5x Sesi • Berlaku 45 Hari',
        price: 1250000,
        category: 'reformer',
        desc: 'Paket hemat untuk latihan rutin mingguan di Cibubur Pilates.'
      },
      {
        id: 'pkg_cbb_10pack',
        branch: 'Cibubur Pilates',
        name: '10-Session Monthly Pass',
        sessions: '10x Sesi • Berlaku 60 Hari',
        price: 2300000,
        category: 'reformer',
        desc: 'Pilihan favorit member aktif Cibubur untuk transformasi postur dan kekuatan otot inti.'
      },
      {
        id: 'pkg_cbb_private',
        branch: 'Cibubur Pilates',
        name: 'Private 1-on-1 Session',
        sessions: '1x Sesi Privat • 60 Menit',
        price: 550000,
        category: 'private',
        desc: 'Sesi eksklusif satu klien dengan satu Teacher menggunakan Reformer, Cadillac, dan Chair di Cibubur.'
      },
      {
        id: 'pkg_cbb_prenatal',
        branch: 'Cibubur Pilates',
        name: 'Prenatal / Spine Rehab Session',
        sessions: '1x Sesi Khusus • 60 Menit',
        price: 325000,
        category: 'prenatal',
        desc: 'Program khusus ibu hamil, pemulihan pasca-melahirkan, atau terapi postur tulang belakang di Cibubur.'
      }
    ];

    const DEFAULT_GALLERY = [
      {
        id: 'gal_1',
        type: 'photo',
        branch: 'Pulse Pilates Jakarta',
        caption: 'Ruang Latihan Reformer — Pulse Pilates Jakarta',
        url: 'https://images.unsplash.com/photo-1518611012118-696072aa579a?auto=format&fit=crop&w=900&q=80'
      },
      {
        id: 'gal_2',
        type: 'photo',
        branch: 'Pulse Pilates Jakarta',
        caption: 'Sesi Core & Posture Alignment — Jakarta',
        url: 'https://images.unsplash.com/photo-1571019614242-c5c5dee9f50b?auto=format&fit=crop&w=900&q=80'
      },
      {
        id: 'gal_3',
        type: 'photo',
        branch: 'Cibubur Pilates',
        caption: 'Mat & Mobility Flow — Cibubur Pilates',
        url: 'https://images.unsplash.com/photo-1544367567-0f2fcb009e0b?auto=format&fit=crop&w=900&q=80'
      },
      {
        id: 'gal_4',
        type: 'photo',
        branch: 'Cibubur Pilates',
        caption: 'Private 1-on-1 Coaching — Cibubur Pilates',
        url: 'https://images.unsplash.com/photo-1599901860904-17e6ed7083a0?auto=format&fit=crop&w=900&q=80'
      }
    ];

    const DEFAULT_FAQS = [
      { q: 'Apakah pemula boleh langsung mengikuti kelas Reformer?', a: 'Tentu saja! Seluruh Teacher kami (Mila, Niken, Bunga, dan Safi) memberikan panduan pengaturan pegas (spring) dan modifikasi gerakan yang aman bagi pemula.' },
      { q: 'Perlengkapan apa yang perlu dibawa saat latihan?', a: 'Cukup kenakan pakaian olahraga yang nyaman dan kaus kaki anti-selip (grip socks). Handuk bersih dan air mineral tersedia di studio.' },
      { q: 'Bagaimana ketentuan pembatalan atau reschedule kelas?', a: 'Perubahan jadwal (reschedule) dapat dilakukan maksimal 12 jam sebelum kelas dimulai melalui WhatsApp Admin cabang tanpa memotong kuota sesi.' },
      { q: 'Apakah paket kelas bisa digunakan di Cibubur maupun Jakarta?', a: 'Ya, paket 5-Session dan 10-Session berlaku lintas cabang di Cibubur Pilates maupun Pulse Pilates Jakarta.' }
    ];

    let state = {
      currentYear: 2026,
      selectedDate: '2026-12-17',
      calendarMode: 'year',
      activePage: 'calendar',
      isAdmin: false,
      currentUser: null,
      registeredClients: [],
      settings: {
        studioName: 'Pulse & Cibubur Pilates',
        studioSubtitle: 'Realign your Posture • Dynamic Movement — Hari ini: 17 Desember 2026',
        waCibubur: '628118281718',
        waJakarta: '628118281718',
        studioEmail: 'hello@pulsepilates.id',
        adminPin: '1234',
        studioLogoUrl: normalizeGoogleDriveImageUrl(LOCKED_STUDIO_LOGOS.pulseLogoUrl),
        studioLogoZoom: LOCKED_STUDIO_LOGOS.pulseLogoZoom,
        cibuburLogoUrl: normalizeGoogleDriveImageUrl(LOCKED_STUDIO_LOGOS.cibuburLogoUrl),
        cibuburLogoZoom: LOCKED_STUDIO_LOGOS.cibuburLogoZoom
      },
      sessions: [],
      holidays: [
        { date: '2026-01-01', name: 'Tahun Baru 2026' },
        { date: '2026-08-17', name: 'Hari Kemerdekaan RI' },
        { date: '2026-12-25', name: 'Hari Raya Natal' },
        { date: '2027-01-01', name: 'Tahun Baru 2027' }
      ],
      packages: JSON.parse(JSON.stringify(DEFAULT_PACKAGES)),
      gallery: JSON.parse(JSON.stringify(DEFAULT_GALLERY)),
      teacherAvatars: {
        Mila: normalizeGoogleDriveImageUrl(LOCKED_TEACHER_AVATARS.Mila),
        Niken: normalizeGoogleDriveImageUrl(LOCKED_TEACHER_AVATARS.Niken),
        Bunga: normalizeGoogleDriveImageUrl(LOCKED_TEACHER_AVATARS.Bunga),
        Safi: normalizeGoogleDriveImageUrl(LOCKED_TEACHER_AVATARS.Safi)
      },
      teacherAvatarZooms: {
        Mila: 100,
        Niken: 100,
        Bunga: 100,
        Safi: 100
      },
      teacherMedia: JSON.parse(JSON.stringify(DEFAULT_TEACHER_MEDIA)),
      teacherProfiles: {},
      selectedTeacherProfile: 'Mila',
      invoices: [],
      teacherExcelRows: []
    };

    let lastGeneratedInvoice = null;
    let pendingRegistrationData = null;
    let activeExcelTeacher = 'Mila';

    // ==================== INITIALIZATION & NAVIGATION ====================
    function getJakartaNowParts() {
      const now = new Date();
      const fmt = new Intl.DateTimeFormat('en-CA', {
        timeZone: 'Asia/Jakarta',
        year: 'numeric',
        month: '2-digit',
        day: '2-digit',
        hour: '2-digit',
        minute: '2-digit',
        second: '2-digit',
        hour12: false
      });
      const parts = {};
      fmt.formatToParts(now).forEach(p => { if (p.type !== 'literal') parts[p.type] = p.value; });
      const year = Number(parts.year);
      const month = Number(parts.month);
      const day = Number(parts.day);
      const isoDate = `${parts.year}-${parts.month}-${parts.day}`;
      const timeStr = `${parts.hour}:${parts.minute}:${parts.second}`;
      const dow = new Date(Date.UTC(year, month - 1, day)).getUTCDay();
      return { year, month, day, isoDate, timeStr, dow };
    }

    let lastJakartaIsoDate = '';

    function renderJakartaLiveMiniCalendar(forceGrid) {
      const jkt = getJakartaNowParts();
      const clockEl = document.getElementById('jktLiveClockText');
      if (clockEl) clockEl.textContent = `${jkt.timeStr} WIB`;

      if (!forceGrid && lastJakartaIsoDate === jkt.isoDate) return;
      const prevIso = lastJakartaIsoDate;
      lastJakartaIsoDate = jkt.isoDate;

      const monthYearEl = document.getElementById('jktLiveMonthYear');
      const dayNameEl = document.getElementById('jktLiveDayName');
      const gridEl = document.getElementById('jktLiveMiniGrid');
      const subEl = document.getElementById('studioSubtitleDisplay');

      if (monthYearEl) monthYearEl.textContent = `${MONTH_NAMES[jkt.month - 1]} ${jkt.year}`;
      if (dayNameEl) dayNameEl.textContent = `${DAY_NAMES[jkt.dow]}, ${jkt.day}`;
      if (subEl && state.settings.studioSubtitle.includes('Hari ini:')) {
        const baseTag = state.settings.studioSubtitle.split('— Hari ini:')[0].trim();
        subEl.textContent = `${baseTag} — Hari ini: ${jkt.day} ${MONTH_NAMES[jkt.month - 1]} ${jkt.year}`;
      }

      if (prevIso && state.selectedDate === prevIso && state.selectedDate !== jkt.isoDate) {
        state.selectedDate = jkt.isoDate;
        state.currentYear = jkt.year;
        renderAll();
      }

      if (!gridEl) return;
      const firstDow = new Date(Date.UTC(jkt.year, jkt.month - 1, 1)).getUTCDay();
      const totalDays = new Date(Date.UTC(jkt.year, jkt.month, 0)).getUTCDate();
      let cells = '';
      for (let i = 0; i < firstDow; i++) {
        cells += `<span style="padding:3px 0;"></span>`;
      }
      for (let d = 1; d <= totalDays; d++) {
        const cellIso = `${jkt.year}-${String(jkt.month).padStart(2, '0')}-${String(d).padStart(2, '0')}`;
        const isTodayJkt = cellIso === jkt.isoDate;
        const isSelected = cellIso === state.selectedDate;
        const bg = isTodayJkt ? 'var(--pulse-gold)' : (isSelected ? 'rgba(255,255,255,0.22)' : 'transparent');
        const fg = isTodayJkt ? '#131312' : '#FBF9F4';
        cells += `<button type="button" onclick="selectDate('${cellIso}'); renderJakartaLiveMiniCalendar(true);" style="border:none; border-radius:6px; padding:3px 0; font-size:0.68rem; font-weight:${isTodayJkt ? '800' : '600'}; background:${bg}; color:${fg}; cursor:pointer;">${d}</button>`;
      }
      gridEl.innerHTML = cells;
    }

    async function initApp() {
      loadStateFromStorage();
      await loadLockedMediaFromVault();

      if (!state.settings.studioLogoUrl) {
        state.settings.studioLogoUrl = normalizeGoogleDriveImageUrl(LOCKED_STUDIO_LOGOS.pulseLogoUrl);
      }
      if (!state.settings.cibuburLogoUrl) {
        state.settings.cibuburLogoUrl = normalizeGoogleDriveImageUrl(LOCKED_STUDIO_LOGOS.cibuburLogoUrl);
      }
      state.teacherAvatars = {
        Mila: state.teacherAvatars.Mila || normalizeGoogleDriveImageUrl(LOCKED_TEACHER_AVATARS.Mila),
        Niken: state.teacherAvatars.Niken || normalizeGoogleDriveImageUrl(LOCKED_TEACHER_AVATARS.Niken),
        Bunga: state.teacherAvatars.Bunga || normalizeGoogleDriveImageUrl(LOCKED_TEACHER_AVATARS.Bunga),
        Safi: state.teacherAvatars.Safi || normalizeGoogleDriveImageUrl(LOCKED_TEACHER_AVATARS.Safi)
      };
      await syncLockedMediaToVault();

      const jktInit = getJakartaNowParts();
      if (!localStorage.getItem(STORAGE_KEY)) {
        state.currentYear = jktInit.year;
        state.selectedDate = jktInit.isoDate;
      }

      const params = new URLSearchParams(window.location.search);
      const pageParam = params.get('page');
      const teacherParam = params.get('teacher');
      if (teacherParam && OFFICIAL_TEACHERS.some(t => t.name === teacherParam)) {
        state.selectedTeacherProfile = teacherParam;
      }
      if (pageParam && ['calendar', 'teachers', 'teacher-detail', 'locations', 'gallery', 'packages', 'contact', 'collab'].includes(pageParam)) {
        state.activePage = pageParam;
      }

      applySettingsUI();
      updateAdminModeUI();
      navigateToPage(state.activePage, true);
      renderAll();
      renderJakartaLiveMiniCalendar(true);
      setInterval(() => renderJakartaLiveMiniCalendar(false), 1000);

      document.addEventListener('click', (e) => {
        const wrapper = document.getElementById('studioDropdownWrapper');
        const menu = document.getElementById('studioDropdownMenu');
        if (wrapper && menu && !wrapper.contains(e.target)) {
          menu.classList.remove('open');
        }
      });
    }

    function loadStateFromStorage() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return;
        const parsed = JSON.parse(raw);
        if (parsed && typeof parsed === 'object') {
          state = {
            ...state,
            ...parsed,
            registeredClients: parsed.registeredClients || [],
            currentUser: parsed.currentUser || null,
            settings: { ...state.settings, ...(parsed.settings || {}) },
            packages: (parsed.packages && parsed.packages.some(p => p.branch)) ? parsed.packages : JSON.parse(JSON.stringify(DEFAULT_PACKAGES)),
            gallery: parsed.gallery && parsed.gallery.length ? parsed.gallery : JSON.parse(JSON.stringify(DEFAULT_GALLERY)),
            teacherAvatars: { ...state.teacherAvatars, ...(parsed.teacherAvatars || {}) },
            teacherAvatarZooms: { ...state.teacherAvatarZooms, ...(parsed.teacherAvatarZooms || {}) },
            teacherMedia: { ...JSON.parse(JSON.stringify(DEFAULT_TEACHER_MEDIA)), ...(parsed.teacherMedia || {}) },
            teacherProfiles: parsed.teacherProfiles || {},
            sessions: parsed.sessions || [],
            invoices: parsed.invoices || [],
            teacherExcelRows: parsed.teacherExcelRows || []
          };
          state.isAdmin = Boolean(state.currentUser && state.currentUser.role === 'admin');
        }
      } catch (err) {
        console.error('Gagal memuat data tersimpan:', err);
      }
    }

    function saveStateToStorage() {
      syncLockedMediaToVault();
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      } catch (err) {
        try {
          const lightState = {
            ...state,
            settings: {
              ...state.settings,
              studioLogoUrl: (state.settings.studioLogoUrl || '').startsWith('data:') ? '' : state.settings.studioLogoUrl,
              cibuburLogoUrl: (state.settings.cibuburLogoUrl || '').startsWith('data:') ? '' : state.settings.cibuburLogoUrl
            },
            teacherAvatars: Object.fromEntries(
              Object.entries(state.teacherAvatars || {}).map(([k, v]) => [k, (v || '').startsWith('data:') ? '' : v])
            ),
            teacherMedia: Object.fromEntries(
              Object.entries(state.teacherMedia || {}).map(([k, list]) => [
                k,
                (Array.isArray(list) ? list : []).filter(item => !String(item.url || '').startsWith('data:'))
              ])
            ),
            gallery: (state.gallery || []).filter(g => !(g.url || '').startsWith('data:'))
          };
          localStorage.setItem(STORAGE_KEY, JSON.stringify(lightState));
        } catch (innerErr) {
          console.warn('Penyimpanan ringan fallback:', innerErr);
        }
      }
    }

    function toggleStudioDropdown(e) {
      if (e) e.stopPropagation();
      const menu = document.getElementById('studioDropdownMenu');
      if (menu) menu.classList.toggle('open');
    }

    function navigateToPage(pageKey, skipSave) {
      state.activePage = pageKey || 'calendar';
      const menu = document.getElementById('studioDropdownMenu');
      if (menu) menu.classList.remove('open');

      document.querySelectorAll('.page-view').forEach(sec => sec.classList.remove('active'));
      const targetEl = document.getElementById(`page-${state.activePage}`);
      if (targetEl) targetEl.classList.add('active');

      const pageLabels = {
        calendar: 'Kalender',
        teachers: 'Teacher',
        'teacher-detail': `Teacher ${state.selectedTeacherProfile}`,
        locations: 'Lokasi',
        gallery: 'Gallery',
        packages: 'Paket & FAQ',
        contact: 'Contact Me',
        collab: 'Kerja Sama'
      };
      const indicator = document.getElementById('activePageIndicator');
      if (indicator) indicator.textContent = pageLabels[state.activePage] || 'Kalender';

      document.querySelectorAll('.dropdown-item-btn').forEach(btn => {
        const btnPage = btn.getAttribute('data-page');
        const isMatch = btnPage === state.activePage || (state.activePage === 'teacher-detail' && btnPage === 'teachers');
        btn.classList.toggle('active', isMatch);
      });

      if (state.activePage === 'teachers') renderTeachersPage();
      if (state.activePage === 'teacher-detail') renderTeacherDetailPage(state.selectedTeacherProfile);
      if (state.activePage === 'locations') renderLocationsPage();
      if (state.activePage === 'gallery') renderGalleryPage();
      if (state.activePage === 'packages') renderPackagesPage();
      if (state.activePage === 'contact') renderContactPage();

      if (!skipSave) {
        saveStateToStorage();
        window.scrollTo({ top: 0, behavior: 'smooth' });
      }
    }

    function openTeacherProfilePage(teacherName) {
      state.selectedTeacherProfile = teacherName;
      navigateToPage('teacher-detail');
    }

    function openInNewBrowserTab(pageKey, extraParams) {
      const url = new URL(window.location.href);
      url.searchParams.set('page', pageKey);
      if (extraParams && typeof extraParams === 'object') {
        Object.entries(extraParams).forEach(([k, v]) => url.searchParams.set(k, v));
      }
      window.open(url.toString(), '_blank', 'noopener');
    }

    // ==================== ADMIN / CLIENT AUTH & GMAIL OTP ====================
    function openAuthModal(defaultTab) {
      const accountBox = document.getElementById('activeUserAccountBox');
      if (state.currentUser) {
        accountBox.style.display = 'block';
        document.getElementById('activeUserRoleBadge').textContent = state.currentUser.role === 'admin' ? '🛡️ ADMIN STUDIO' : '🧘‍♀️ CLIENT MEMBER';
        document.getElementById('activeUserNameLabel').textContent = state.currentUser.name;
        document.getElementById('activeUserEmailLabel').textContent = `${state.currentUser.email}${state.currentUser.phone ? ' • WA: ' + state.currentUser.phone : ''}`;
      } else {
        accountBox.style.display = 'none';
      }

      switchAuthTab(defaultTab || 'client');
      openModal('authModal');
    }

    function switchAuthTab(tab) {
      const targetTab = (tab === 'admin' || tab === 'register') ? tab : 'client';
      document.getElementById('authPanelClient').style.display = targetTab === 'client' ? 'block' : 'none';
      document.getElementById('authPanelAdmin').style.display = targetTab === 'admin' ? 'block' : 'none';
      document.getElementById('authPanelRegister').style.display = targetTab === 'register' ? 'block' : 'none';

      document.getElementById('tabBtnLoginClient').classList.toggle('active', targetTab === 'client');
      document.getElementById('tabBtnLoginAdmin').classList.toggle('active', targetTab === 'admin');
      document.getElementById('tabBtnRegisterClient').classList.toggle('active', targetTab === 'register');
    }

    function handleClientLogin(e) {
      e.preventDefault();
      const email = document.getElementById('loginClientEmail').value.trim().toLowerCase();
      const password = document.getElementById('loginClientPassword').value;

      const found = state.registeredClients.find(c => c.email.toLowerCase() === email && c.password === password);
      if (!found) {
        showToast('❌ Email Gmail atau password tidak cocok. Silakan registrasi terlebih dahulu.');
        return;
      }

      state.currentUser = {
        role: 'client',
        name: found.name,
        email: found.email,
        phone: found.phone
      };
      state.isAdmin = false;
      saveStateToStorage();
      updateAdminModeUI();
      renderAll();
      closeModal('authModal');
      showToast(`🧘‍♀️ Selamat datang kembali, ${found.name}!`);
    }

    function handleAdminLogin(e) {
      e.preventDefault();
      const email = document.getElementById('loginAdminEmail').value.trim();
      const pin = document.getElementById('loginAdminPin').value.trim();

      if (pin !== state.settings.adminPin) {
        showToast('❌ PIN / Password Admin salah.');
        return;
      }

      state.currentUser = {
        role: 'admin',
        name: 'Admin Pulse & Cibubur Pilates',
        email: email || 'admin@pulsepilates.id',
        phone: state.settings.waCibubur
      };
      state.isAdmin = true;
      saveStateToStorage();
      updateAdminModeUI();
      renderAll();
      if (state.activePage === 'packages') renderPackagesPage();
      if (state.activePage === 'teacher-detail') renderTeacherDetailPage(state.selectedTeacherProfile);
      closeModal('authModal');
      showToast('🔓 Login Admin berhasil! Seluruh akses kelola jadwal, harga & upload aktif.');
    }

    function requestGmailOtpForRegistration(e) {
      e.preventDefault();
      const name = document.getElementById('regFullName').value.trim();
      const phone = document.getElementById('regPhone').value.trim();
      const email = document.getElementById('regGmail').value.trim().toLowerCase();
      const password = document.getElementById('regPassword').value;

      if (!email.endsWith('@gmail.com')) {
        showToast('⚠️ Harap gunakan alamat email @gmail.com untuk menerima kode OTP.');
        return;
      }

      if (state.registeredClients.some(c => c.email.toLowerCase() === email)) {
        showToast('⚠️ Gmail ini sudah terdaftar. Silakan langsung login pada tab Login Client.');
        switchAuthTab('client');
        document.getElementById('loginClientEmail').value = email;
        return;
      }

      const otpCode = String(Math.floor(100000 + Math.random() * 900000));
      pendingRegistrationData = { name, phone, email, password, otpCode };

      document.getElementById('otpTargetGmailDisplay').textContent = email;
      document.getElementById('otpSimulatedCodeDisplay').textContent = otpCode;
      document.getElementById('registerOtpVerifyBox').style.display = 'block';
      document.getElementById('regOtpInput').value = '';

      const subject = encodeURIComponent(`Kode OTP Verifikasi Akun — ${state.settings.studioName}`);
      const body = encodeURIComponent(`Halo ${name},\n\nKode OTP verifikasi registrasi akun Anda di ${state.settings.studioName} adalah: ${otpCode}\n\nMasukkan kode ini pada halaman registrasi website untuk mengaktifkan akun Anda.`);
      const gmailLinkEl = document.querySelector('#registerOtpVerifyBox a');
      if (gmailLinkEl) {
        gmailLinkEl.href = `https://mail.google.com/mail/?view=cm&fs=1&to=${encodeURIComponent(email)}&su=${subject}&body=${body}`;
      }

      showToast(`📨 Kode OTP ${otpCode} dikirim ke ${email}!`);
    }

    function resendGmailOtp() {
      if (!pendingRegistrationData) return;
      const newOtp = String(Math.floor(100000 + Math.random() * 900000));
      pendingRegistrationData.otpCode = newOtp;
      document.getElementById('otpSimulatedCodeDisplay').textContent = newOtp;
      showToast(`🔄 Kode OTP baru (${newOtp}) telah dikirim ke ${pendingRegistrationData.email}`);
    }

    function verifyGmailOtpAndCompleteRegistration(e) {
      e.preventDefault();
      if (!pendingRegistrationData) return;
      const entered = document.getElementById('regOtpInput').value.trim();

      if (entered !== pendingRegistrationData.otpCode) {
        showToast('❌ Kode OTP tidak sesuai. Periksa kembali 6-digit kode OTP Gmail Anda.');
        return;
      }

      const newAccount = {
        id: `cli_${Date.now()}`,
        name: pendingRegistrationData.name,
        phone: pendingRegistrationData.phone,
        email: pendingRegistrationData.email,
        password: pendingRegistrationData.password,
        verifiedAt: new Date().toISOString()
      };

      state.registeredClients.push(newAccount);
      state.currentUser = {
        role: 'client',
        name: newAccount.name,
        email: newAccount.email,
        phone: newAccount.phone
      };
      state.isAdmin = false;
      pendingRegistrationData = null;

      document.getElementById('registerOtpVerifyBox').style.display = 'none';
      document.getElementById('registerFormStep1').reset();

      saveStateToStorage();
      updateAdminModeUI();
      renderAll();
      closeModal('authModal');
      showToast(`✅ Akun ${newAccount.name} terverifikasi & otomatis masuk!`);
    }

    function logoutCurrentUser() {
      state.currentUser = null;
      state.isAdmin = false;
      saveStateToStorage();
      updateAdminModeUI();
      renderAll();
      if (state.activePage === 'packages') renderPackagesPage();
      closeModal('authModal');
      showToast('🚪 Anda telah keluar dari akun.');
    }

    function handleRoleBadgeClick() {
      openAuthModal('admin');
    }

    function updateAdminModeUI() {
      const btn = document.getElementById('modeToggleBtn');
      const authBtn = document.getElementById('authHeaderBtn');

      if (authBtn) {
        if (state.currentUser) {
          authBtn.classList.add('logged-in');
          authBtn.textContent = state.currentUser.role === 'admin'
            ? `🛡️ Admin (${state.currentUser.email.split('@')[0]})`
            : `🧘‍♀️ ${state.currentUser.name}`;
        } else {
          authBtn.classList.remove('logged-in');
          authBtn.textContent = '🔑 Login / Daftar';
        }
      }

      if (btn) {
        btn.className = `mode-pill ${state.isAdmin ? 'admin' : 'visitor'}`;
        btn.textContent = state.isAdmin ? '🔓 Mode Admin' : '🔒 Mode Pengunjung';
      }

      document.querySelectorAll('.admin-only').forEach(el => {
        el.classList.toggle('hidden-visitor', !state.isAdmin);
      });
    }

    // ==================== RENDER CALENDAR & AGENDA ====================
    function renderAll() {
      document.getElementById('currentYearLabel').textContent = state.currentYear;
      const branchFilter = document.getElementById('filterBranch').value;
      const pulsePanel = document.getElementById('pulseDailyPanel');
      const cibuburPanel = document.getElementById('cibuburDailyPanel');

      if (pulsePanel) pulsePanel.style.display = (branchFilter === 'ALL' || branchFilter === 'Pulse Pilates Jakarta') ? 'block' : 'none';
      if (cibuburPanel) cibuburPanel.style.display = (branchFilter === 'ALL' || branchFilter === 'Cibubur Pilates') ? 'block' : 'none';

      renderStats();

      if (state.calendarMode === 'year') {
        document.getElementById('monthsGrid').style.display = 'grid';
        document.getElementById('listViewContainer').style.display = 'none';
        renderTwelveMonths();
      } else {
        document.getElementById('monthsGrid').style.display = 'none';
        document.getElementById('listViewContainer').style.display = 'block';
        renderListView();
      }

      renderSelectedDayPanels();
      updateAdminModeUI();
    }

    function getFilteredSessions() {
      const branch = document.getElementById('filterBranch').value;
      const teacher = document.getElementById('filterTeacher').value;
      const cat = document.getElementById('filterCategory').value;

      return state.sessions.filter(s => {
        if (!s.date.startsWith(String(state.currentYear))) return false;
        if (branch !== 'ALL' && s.branch !== branch) return false;
        if (teacher !== 'ALL' && s.teacher !== teacher) return false;
        if (cat !== 'ALL' && s.category !== cat) return false;
        return true;
      });
    }

    function renderStats() {
      const filtered = getFilteredSessions();
      const totalBooked = filtered.reduce((acc, s) => acc + (s.bookedClients ? s.bookedClients.length : 0), 0);
      const yearHolidays = state.holidays.filter(h => h.date.startsWith(String(state.currentYear))).length;
      const totalRevenue = state.invoices
        .filter(inv => inv.date.startsWith(String(state.currentYear)))
        .reduce((sum, inv) => sum + (inv.total || 0), 0);

      document.getElementById('statsGrid').innerHTML = `
        <div class="stat-card">
          <div class="stat-label">Total Jadwal (${state.currentYear})</div>
          <div class="stat-val">${filtered.length}</div>
          <div class="stat-sub">Sesi Reformer, Mat & Private</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">Klien Terdaftar</div>
          <div class="stat-val">${totalBooked}</div>
          <div class="stat-sub">Reservasi aktif tahun ${state.currentYear}</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">Invoice Diterbitkan</div>
          <div class="stat-val">${state.invoices.length}</div>
          <div class="stat-sub">Total: ${formatRupiah(totalRevenue)}</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">Hari Libur Studio</div>
          <div class="stat-val">${yearHolidays}</div>
          <div class="stat-sub">Tanggal merah & libur studio</div>
        </div>
      `;
    }

    function renderTwelveMonths() {
      const filtered = getFilteredSessions();
      const sessionsByDate = {};
      filtered.forEach(s => {
        if (!sessionsByDate[s.date]) sessionsByDate[s.date] = [];
        sessionsByDate[s.date].push(s);
      });

      const holidaySet = new Set(state.holidays.map(h => h.date));
      const container = document.getElementById('monthsGrid');
      if (!container) return;
      let html = '';
      const jktToday = getJakartaNowParts().isoDate;

      for (let m = 0; m < 12; m++) {
        const firstDay = new Date(state.currentYear, m, 1).getDay();
        const daysInMonth = new Date(state.currentYear, m + 1, 0).getDate();
        let monthCount = 0;
        let cellsHtml = '';

        for (let i = 0; i < firstDay; i++) {
          cellsHtml += `<div class="day-cell empty"></div>`;
        }

        for (let day = 1; day <= daysInMonth; day++) {
          const dateStr = `${state.currentYear}-${String(m + 1).padStart(2, '0')}-${String(day).padStart(2, '0')}`;
          const daySessions = sessionsByDate[dateStr] || [];
          monthCount += daySessions.length;

          const isToday = dateStr === jktToday;
          const isSelected = dateStr === state.selectedDate;
          const isHoliday = holidaySet.has(dateStr);

          const dotsHtml = daySessions.slice(0, 3).map(s => `<span class="dot ${s.category}"></span>`).join('');

          cellsHtml += `
            <button type="button"
              class="day-cell ${isToday ? 'today' : ''} ${isSelected ? 'selected' : ''} ${isHoliday ? 'holiday' : ''}"
              onclick="selectDate('${dateStr}')"
              title="${dateStr} (${daySessions.length} sesi)">
              <span>${day}</span>
              <div class="day-dots">${dotsHtml}</div>
            </button>
          `;
        }

        html += `
          <div class="month-card">
            <div class="month-card-header">
              <h3>${MONTH_NAMES[m]} ${state.currentYear}</h3>
              <span class="month-badge">${monthCount} sesi</span>
            </div>
            <div class="weekdays-row">
              <span>Min</span><span>Sen</span><span>Sel</span><span>Rab</span><span>Kam</span><span>Jum</span><span>Sab</span>
            </div>
            <div class="days-grid">${cellsHtml}</div>
          </div>
        `;
      }

      container.innerHTML = html;
    }

    function renderListView() {
      const filtered = getFilteredSessions().sort((a, b) => (a.date + a.start).localeCompare(b.date + b.start)).slice(0, 150);
      const container = document.getElementById('listViewContainer');
      if (!container) return;
      if (!filtered.length) {
        container.innerHTML = `<div style="padding:28px; text-align:center; color:var(--muted);">Belum ada jadwal untuk filter ini.</div>`;
        return;
      }

      const rows = filtered.map(s => `
        <tr>
          <td><strong>${formatDateIndo(s.date)}</strong></td>
          <td>${s.start} – ${s.end}</td>
          <td><strong>${s.title}</strong></td>
          <td>Teacher ${s.teacher}</td>
          <td><span class="branch-tag">${s.branch}</span></td>
          <td>${(s.bookedClients || []).length}/${s.capacity}</td>
          <td>
            <button class="btn btn-sm btn-gold" onclick="openBookingModal('${s.date}', '${s.id}')">✨ Book</button>
          </td>
        </tr>
      `).join('');

      container.innerHTML = `
        <table>
          <thead>
            <tr>
              <th>Tanggal</th>
              <th>Jam</th>
              <th>Nama Kelas</th>
              <th>Teacher</th>
              <th>Cabang</th>
              <th>Kuota</th>
              <th>Aksi</th>
            </tr>
          </thead>
          <tbody>${rows}</tbody>
        </table>
      `;
    }

    function renderSelectedDayPanels() {
      const formattedDate = formatDateIndo(state.selectedDate);
      document.querySelectorAll('.selectedDateTitleSync').forEach(el => { el.textContent = formattedDate; });
      document.querySelectorAll('.selectedDateBadgePulse, .selectedDateBadgeCibubur').forEach(el => { el.textContent = state.selectedDate; });

      const holiday = state.holidays.find(h => h.date === state.selectedDate);
      const holidayHtml = holiday
        ? `<div style="background:var(--holiday-bg); border:1px solid rgba(184,66,57,0.35); color:var(--holiday-red); padding:10px 12px; border-radius:10px; font-size:0.8rem; font-weight:700; margin-bottom:12px;">🗓️ Hari Libur: ${holiday.name}</div>`
        : '';
      document.querySelectorAll('.holidayBannerSync').forEach(el => { el.innerHTML = holidayHtml; });

      renderBranchDaySlots('Pulse Pilates Jakarta', 'pulse', 'daySessionsListPulse');
      renderBranchDaySlots('Cibubur Pilates', 'cibubur', 'daySessionsListCibubur');
    }

    function renderBranchDaySlots(branchName, branchKey, listContainerId) {
      const teacherFilter = document.getElementById('filterTeacher').value;
      const catFilter = document.getElementById('filterCategory').value;

      const daySessions = state.sessions
        .filter(s => s.date === state.selectedDate && s.branch === branchName)
        .filter(s => teacherFilter === 'ALL' || s.teacher === teacherFilter)
        .filter(s => catFilter === 'ALL' || s.category === catFilter)
        .sort((a, b) => a.start.localeCompare(b.start));

      const listEl = document.getElementById(listContainerId);
      if (!listEl) return;
      const defaultTeacher = teacherFilter !== 'ALL' ? teacherFilter : 'Mila';

      let slotsHtml = '<div class="hourly-schedule-list">';
      for (let hour = 6; hour <= 19; hour++) {
        const startStr = `${String(hour).padStart(2, '0')}:00`;
        const endStr = `${String(hour + 1).padStart(2, '0')}:00`;
        const matchingSessions = daySessions.filter(s => s.start && s.start.startsWith(`${String(hour).padStart(2, '0')}:`));

        if (matchingSessions.length > 0) {
          const cardsHtml = matchingSessions.map(s => {
            const bookedCount = (s.bookedClients || []).length;
            const clientNames = bookedCount ? s.bookedClients.map(c => c.name).join(', ') : '0 klien';
            return `
              <div style="margin-bottom:${matchingSessions.length > 1 ? '8px' : '0'};">
                <div style="display:flex; justify-content:space-between; align-items:center; gap:6px; margin-bottom:4px;">
                  <span class="branch-tag">${s.branch}</span>
                  <span style="font-size:0.7rem; color:var(--muted); font-weight:600;">Teacher ${s.teacher} • ${bookedCount}/${s.capacity}</span>
                </div>
                <input type="text"
                  class="hour-slot-input"
                  style="font-weight:700;"
                  value="${escapeHtmlAttr(s.title)}"
                  placeholder="Ketik nama kelas..."
                  onchange="updateHourlySlotTitle('${s.id}', this.value)"
                  onkeydown="if(event.key==='Enter'){ event.preventDefault(); this.blur(); }" />
                <div style="font-size:0.72rem; color:var(--muted); margin-top:4px;">👥 ${clientNames}</div>
                <div class="session-actions" style="margin-top:6px;">
                  <button type="button" class="btn btn-sm btn-gold" onclick="openBookingModal('${s.date}', '${s.id}')">✨ Book</button>
                  <button type="button" class="btn btn-sm" onclick="openSessionModal('${s.id}')">✎ Detail</button>
                  <button type="button" class="btn btn-sm btn-danger" onclick="deleteSession('${s.id}')">🗑️</button>
                </div>
              </div>
            `;
          }).join('');

          slotsHtml += `
            <div class="hour-slot-row has-class">
              <div class="hour-slot-time">${startStr}<br/><span style="font-size:0.65rem; font-weight:500; color:var(--muted);">${endStr}</span></div>
              <div>${cardsHtml}</div>
            </div>
          `;
        } else {
          slotsHtml += `
            <div class="hour-slot-row">
              <div class="hour-slot-time">${startStr}<br/><span style="font-size:0.65rem; font-weight:500; color:var(--muted);">${endStr}</span></div>
              <div>
                <input type="text"
                  id="slotInput_${branchKey}_${hour}"
                  class="hour-slot-input"
                  placeholder="+ Ketik kelas ${branchKey === 'pulse' ? 'Pulse' : 'Cibubur'} jam ${startStr}..."
                  onkeydown="if(event.key==='Enter'){ event.preventDefault(); quickSaveHourlySlot('${branchKey}', ${hour}); }" />
                <div class="hour-slot-controls">
                  <select id="slotTeacher_${branchKey}_${hour}" class="hour-mini-select">
                    <option value="Mila" ${defaultTeacher === 'Mila' ? 'selected' : ''}>Mila</option>
                    <option value="Niken" ${defaultTeacher === 'Niken' ? 'selected' : ''}>Niken</option>
                    <option value="Bunga" ${defaultTeacher === 'Bunga' ? 'selected' : ''}>Bunga</option>
                    <option value="Safi" ${defaultTeacher === 'Safi' ? 'selected' : ''}>Safi</option>
                  </select>
                  <button type="button" class="btn btn-sm btn-primary" style="padding:3px 9px; font-size:0.7rem;" onclick="quickSaveHourlySlot('${branchKey}', ${hour})">+ Simpan</button>
                </div>
              </div>
            </div>
          `;
        }
      }
      slotsHtml += '</div>';
      listEl.innerHTML = slotsHtml;
    }

    function quickSaveHourlySlot(branchKey, hour) {
      const inputEl = document.getElementById(`slotInput_${branchKey}_${hour}`);
      if (!inputEl) return;
      const title = inputEl.value.trim();
      if (!title) {
        showToast('⚠️ Ketik nama kelas terlebih dahulu pada slot jam tersebut.');
        inputEl.focus();
        return;
      }

      const teacherEl = document.getElementById(`slotTeacher_${branchKey}_${hour}`);
      const teacher = teacherEl ? teacherEl.value : 'Mila';
      const branch = branchKey === 'pulse' ? 'Pulse Pilates Jakarta' : 'Cibubur Pilates';
      const start = `${String(hour).padStart(2, '0')}:00`;
      const end = `${String(hour + 1).padStart(2, '0')}:00`;

      const lower = title.toLowerCase();
      let category = 'reformer';
      if (lower.includes('private') || lower.includes('1-on-1') || lower.includes('1on1')) category = 'private';
      else if (lower.includes('prenatal') || lower.includes('rehab') || lower.includes('postnatal')) category = 'prenatal';
      else if (lower.includes('mat') || lower.includes('core')) category = 'mat';

      state.sessions.push({
        id: `sess_${Date.now()}_${branchKey}_${hour}`,
        date: state.selectedDate,
        start,
        end,
        title,
        teacher,
        category,
        branch,
        capacity: category === 'private' ? 1 : 6,
        bookedClients: [],
        notes: ''
      });

      saveStateToStorage();
      renderAll();
      showToast(`✅ Kelas "${title}" (${start}) tersimpan permanen di ${branch}.`);
    }

    function openBookingModalForBranch(branchName) {
      openBookingModal(state.selectedDate);
      document.getElementById('bookBranch').value = branchName;
      populateAvailableSessionsForBooking();
    }

    function openSessionModalForBranch(branchName) {
      openSessionModal(null, state.selectedDate);
      if (state.isAdmin) {
        document.getElementById('sessBranch').value = branchName;
      }
    }

    function updateHourlySlotTitle(sessionId, newTitle) {
      const trimmed = String(newTitle || '').trim();
      if (!trimmed) return;
      const sess = state.sessions.find(s => s.id === sessionId);
      if (!sess || sess.title === trimmed) return;
      sess.title = trimmed;
      saveStateToStorage();
      renderAll();
      showToast(`✅ Nama kelas diperbarui menjadi "${trimmed}".`);
    }

    function escapeHtmlAttr(str) {
      return String(str || '')
        .replace(/&/g, '&amp;')
        .replace(/"/g, '&quot;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;');
    }

    function selectDate(dateStr) {
      state.selectedDate = dateStr;
      renderAll();
    }

    function changeYear(delta) {
      state.currentYear += delta;
      state.selectedDate = `${state.currentYear}-01-01`;
      renderAll();
    }

    function jumpToToday() {
      const jkt = getJakartaNowParts();
      state.currentYear = jkt.year;
      state.selectedDate = jkt.isoDate;
      renderAll();
      renderJakartaLiveMiniCalendar(true);
    }

    function setCalendarMode(mode) {
      state.calendarMode = mode;
      document.getElementById('btnViewYear').classList.toggle('active', mode === 'year');
      document.getElementById('btnViewList').classList.toggle('active', mode === 'list');
      renderAll();
    }

    // ==================== BOOKING TEACHER & INVOICE PRICELIST SYSTEM ====================
    function openBookingModal(dateStr, preselectSessionId, preselectTeacher) {
      const targetDate = dateStr || state.selectedDate || getJakartaNowParts().isoDate;
      document.getElementById('bookDate').value = targetDate;

      if (state.currentUser && state.currentUser.role === 'client') {
        document.getElementById('bookClientName').value = state.currentUser.name || '';
        document.getElementById('bookClientPhone').value = state.currentUser.phone || '';
      }

      if (preselectTeacher) {
        document.getElementById('bookTeacher').value = preselectTeacher;
      } else if (preselectSessionId) {
        const found = state.sessions.find(s => s.id === preselectSessionId);
        if (found) {
          document.getElementById('bookBranch').value = found.branch;
          document.getElementById('bookTeacher').value = found.teacher;
        }
      }

      populatePackageDropdown();
      populateAvailableSessionsForBooking(preselectSessionId);
      switchBookingModalTab('form');
      updateInvoiceHistoryBadge();
      openModal('bookingModal');
    }

    function switchBookingModalTab(tabName) {
      document.getElementById('bookingTabForm').style.display = tabName === 'form' ? 'block' : 'none';
      document.getElementById('bookingTabReceipt').style.display = tabName === 'receipt' ? 'block' : 'none';
      document.getElementById('bookingTabHistory').style.display = tabName === 'history' ? 'block' : 'none';

      document.getElementById('tabBtnNewBooking').classList.toggle('active', tabName === 'form');
      document.getElementById('tabBtnInvoiceReceipt').classList.toggle('active', tabName === 'receipt');
      document.getElementById('tabBtnInvoiceHistory').classList.toggle('active', tabName === 'history');

      if (tabName === 'receipt') {
        if (lastGeneratedInvoice) {
          renderInvoiceReceipt(lastGeneratedInvoice);
        } else if (state.invoices.length > 0) {
          renderInvoiceReceipt(state.invoices[0]);
        } else {
          document.getElementById('printableInvoiceArea').innerHTML = `<p style="text-align:center; color:var(--muted); padding:20px;">Belum ada invoice yang diterbitkan.</p>`;
          document.getElementById('invoiceActionButtons').innerHTML = '';
        }
      }

      if (tabName === 'history') {
        renderInvoiceHistoryList();
      }
    }

    function populatePackageDropdown() {
      const pkgSelect = document.getElementById('bookPackageSelect');
      const selectedBranch = document.getElementById('bookBranch') ? document.getElementById('bookBranch').value : '';
      const branchPackages = state.packages.filter(p => !p.branch || p.branch === selectedBranch);
      const listToShow = branchPackages.length ? branchPackages : state.packages;

      pkgSelect.innerHTML = listToShow.map(p =>
        `<option value="${p.id}" data-price="${p.price}">${p.name} — ${formatRupiah(p.price)}</option>`
      ).join('');
      recalculateBookingInvoice();
    }

    function populateAvailableSessionsForBooking(preselectSessionId) {
      const dateVal = document.getElementById('bookDate').value;
      const branchVal = document.getElementById('bookBranch').value;
      const teacherVal = document.getElementById('bookTeacher').value;
      const selectEl = document.getElementById('bookSessionSelect');

      populatePackageDropdown();

      const matching = state.sessions.filter(s =>
        s.date === dateVal && s.branch === branchVal && s.teacher === teacherVal
      );

      let optionsHtml = matching.map(s =>
        `<option value="${s.id}" data-cat="${s.category}">${s.start}–${s.end} • ${s.title}</option>`
      ).join('');

      optionsHtml += `
        <option value="CUSTOM_09:00" data-cat="reformer">09:00–10:00 • Reformer Group Request (${teacherVal})</option>
        <option value="CUSTOM_11:00" data-cat="private">11:00–12:00 • Private 1-on-1 Session (${teacherVal})</option>
        <option value="CUSTOM_16:00" data-cat="prenatal">16:00–17:00 • Prenatal / Rehab Session (${teacherVal})</option>
      `;

      selectEl.innerHTML = optionsHtml;
      if (preselectSessionId) {
        selectEl.value = preselectSessionId;
      }
      autoMatchPricelistFromSession();
    }

    function autoMatchPricelistFromSession() {
      const selectEl = document.getElementById('bookSessionSelect');
      const selectedOpt = selectEl.options[selectEl.selectedIndex];
      if (!selectedOpt) return;

      const cat = selectedOpt.getAttribute('data-cat');
      const pkgSelect = document.getElementById('bookPackageSelect');
      const selectedBranch = document.getElementById('bookBranch') ? document.getElementById('bookBranch').value : '';
      const branchPackages = state.packages.filter(p => !p.branch || p.branch === selectedBranch);
      const pool = branchPackages.length ? branchPackages : state.packages;

      if (cat === 'private') {
        const privPkg = pool.find(p => p.category === 'private');
        if (privPkg) pkgSelect.value = privPkg.id;
      } else if (cat === 'prenatal') {
        const prePkg = pool.find(p => p.category === 'prenatal');
        if (prePkg) pkgSelect.value = prePkg.id;
      } else {
        const regPkg = pool.find(p => p.category === 'reformer') || pool[0];
        if (regPkg) pkgSelect.value = regPkg.id;
      }

      recalculateBookingInvoice();
    }

    function recalculateBookingInvoice() {
      const pkgId = document.getElementById('bookPackageSelect').value;
      const pkg = state.packages.find(p => p.id === pkgId) || state.packages[0];
      const basePrice = pkg ? Number(pkg.price) : 0;
      const discount = Math.max(0, Number(document.getElementById('bookDiscount').value || 0));
      const total = Math.max(0, basePrice - discount);

      document.getElementById('calcBasePrice').textContent = formatRupiah(basePrice);
      document.getElementById('calcDiscountPrice').textContent = `- ${formatRupiah(discount)}`;
      document.getElementById('calcTotalPrice').textContent = formatRupiah(total);
    }

    function submitClientBookingWithInvoice(e) {
      e.preventDefault();
      const clientName = document.getElementById('bookClientName').value.trim();
      const clientPhone = document.getElementById('bookClientPhone').value.trim();
      const branch = document.getElementById('bookBranch').value;
      const teacher = document.getElementById('bookTeacher').value;
      const date = document.getElementById('bookDate').value;
      const sessSelect = document.getElementById('bookSessionSelect');
      const sessionId = sessSelect.value;
      const sessionLabel = sessSelect.options[sessSelect.selectedIndex].text;
      const pkgId = document.getElementById('bookPackageSelect').value;
      const pkg = state.packages.find(p => p.id === pkgId) || state.packages[0];
      const discount = Math.max(0, Number(document.getElementById('bookDiscount').value || 0));
      const paymentMethod = document.getElementById('bookPaymentMethod').value;
      const paymentStatus = document.getElementById('bookPaymentStatus').value;
      const notes = document.getElementById('bookNotes').value.trim();

      const basePrice = Number(pkg.price);
      const total = Math.max(0, basePrice - discount);

      let targetSession = state.sessions.find(s => s.id === sessionId);
      if (!targetSession) {
        const timePart = sessionId.replace('CUSTOM_', '') || '09:00';
        const endHour = String(Number(timePart.split(':')[0]) + 1).padStart(2, '0') + ':00';
        targetSession = {
          id: `sess_${Date.now()}`,
          date,
          start: timePart,
          end: endHour,
          title: sessionLabel.split('•')[1] ? sessionLabel.split('•')[1].trim() : `Kelas bersama ${teacher}`,
          teacher,
          category: pkg.category || 'reformer',
          branch,
          capacity: pkg.category === 'private' ? 1 : 6,
          bookedClients: [],
          notes
        };
        state.sessions.push(targetSession);
      }

      if (!targetSession.bookedClients) targetSession.bookedClients = [];
      targetSession.bookedClients.push({
        name: clientName,
        phone: clientPhone,
        packageName: pkg.name,
        notes
      });

      const invNumber = `INV-PP-${date.replace(/-/g, '')}-${Math.floor(1000 + Math.random() * 9000)}`;
      const invoiceObj = {
        invoiceNumber: invNumber,
        createdAt: new Date().toLocaleDateString('id-ID', { day: '2-digit', month: 'long', year: 'numeric' }),
        clientName,
        clientPhone,
        branch,
        teacher,
        date,
        sessionLabel,
        packageName: pkg.name,
        packageSessions: pkg.sessions,
        basePrice,
        discount,
        total,
        paymentMethod,
        paymentStatus,
        notes
      };

      state.invoices.unshift(invoiceObj);
      lastGeneratedInvoice = invoiceObj;
      state.selectedDate = date;
      state.currentYear = Number(date.split('-')[0]);

      saveStateToStorage();
      renderAll();
      updateInvoiceHistoryBadge();
      switchBookingModalTab('receipt');
      showToast(`🧾 Booking & Invoice ${invNumber} berhasil diterbitkan!`);
    }

    function renderInvoiceReceipt(inv) {
      const statusHtml = inv.paymentStatus === 'PAID'
        ? `<span class="status-badge status-paid">LUNAS / PAID</span>`
        : `<span class="status-badge status-unpaid">MENUNGGU PEMBAYARAN</span>`;

      document.getElementById('printableInvoiceArea').innerHTML = `
        <div class="invoice-paper-head">
          <div>
            <div style="font-size:0.72rem; font-weight:800; letter-spacing:0.08em; color:var(--pulse-gold); text-transform:uppercase;">Official Studio Invoice</div>
            <h3 style="font-size:1.55rem; color:#131312;">${state.settings.studioName}</h3>
            <div style="font-size:0.76rem; color:var(--muted);">${inv.branch} • ${state.settings.studioEmail}</div>
          </div>
          <div style="text-align:right;">
            <div style="font-weight:800; font-size:0.86rem; color:#131312;">${inv.invoiceNumber}</div>
            <div style="font-size:0.75rem; color:var(--muted);">Terbit: ${inv.createdAt}</div>
            <div style="margin-top:4px;">${statusHtml}</div>
          </div>
        </div>

        <div style="display:grid; grid-template-columns:1fr 1fr; gap:12px; font-size:0.82rem; margin-bottom:12px; background:var(--surface-soft); padding:12px; border-radius:10px;">
          <div>
            <span style="color:var(--muted); font-size:0.74rem;">DITAGIHKAN KEPADA:</span><br/>
            <strong>${inv.clientName}</strong><br/>
            <span>WA: ${inv.clientPhone}</span>
          </div>
          <div>
            <span style="color:var(--muted); font-size:0.74rem;">DETAIL RESERVASI:</span><br/>
            <strong>Teacher ${inv.teacher}</strong> (${inv.branch})<br/>
            <span>${formatDateIndo(inv.date)}</span>
          </div>
        </div>

        <table class="invoice-table">
          <thead>
            <tr>
              <th>Deskripsi Paket & Kelas</th>
              <th style="text-align:right;">Tarif Pricelist</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>
                <strong>${inv.packageName}</strong><br/>
                <span style="font-size:0.76rem; color:var(--muted);">${inv.sessionLabel} (${inv.packageSessions})</span>
              </td>
              <td style="text-align:right; font-weight:700;">${formatRupiah(inv.basePrice)}</td>
            </tr>
            <tr>
              <td style="color:var(--muted);">Potongan / Diskon</td>
              <td style="text-align:right; color:var(--holiday-red);">- ${formatRupiah(inv.discount)}</td>
            </tr>
            <tr style="background:var(--pulse-gold-soft);">
              <td><strong>TOTAL TAGIHAN (${inv.paymentMethod})</strong></td>
              <td style="text-align:right; font-size:1.05rem; font-weight:800; color:#131312;">${formatRupiah(inv.total)}</td>
            </tr>
          </tbody>
        </table>

        ${inv.notes ? `<div style="font-size:0.78rem; color:var(--muted); margin-top:6px;">📝 Catatan: ${inv.notes}</div>` : ''}
      `;

      document.getElementById('invoiceActionButtons').innerHTML = `
        <button type="button" class="btn btn-gold" onclick="sendInvoiceToClientWA('${inv.invoiceNumber}')">📲 Kirim Invoice ke WA Klien</button>
        <button type="button" class="btn btn-primary" onclick="sendInvoiceToAdminWA('${inv.invoiceNumber}')">📲 Kirim ke WA Admin Cabang</button>
        <button type="button" class="btn" onclick="toggleInvoicePaidStatus('${inv.invoiceNumber}')">🔄 Ubah Status Lunas/Pending</button>
        <button type="button" class="btn" onclick="window.print()">🖨️ Cetak / PDF</button>
      `;
    }

    function toggleInvoicePaidStatus(invNumber) {
      const inv = state.invoices.find(i => i.invoiceNumber === invNumber);
      if (!inv) return;
      inv.paymentStatus = inv.paymentStatus === 'PAID' ? 'UNPAID' : 'PAID';
      saveStateToStorage();
      renderInvoiceReceipt(inv);
      renderStats();
      showToast(`Status invoice ${invNumber} diperbarui menjadi ${inv.paymentStatus === 'PAID' ? 'LUNAS' : 'BELUM LUNAS'}`);
    }

    function buildInvoiceWhatsAppText(inv) {
      const statusText = inv.paymentStatus === 'PAID' ? 'LUNAS (PAID)' : 'MENUNGGU PEMBAYARAN';
      return [
        `*INVOICE RESMI — ${state.settings.studioName.toUpperCase()}*`,
        `No. Invoice: *${inv.invoiceNumber}*`,
        `Status: *${statusText}*`,
        `--------------------------------`,
        `Nama Klien: *${inv.clientName}*`,
        `Cabang: *${inv.branch}*`,
        `Teacher: *${inv.teacher}*`,
        `Tanggal: *${formatDateIndo(inv.date)}*`,
        `Jadwal: ${inv.sessionLabel}`,
        `Paket Pricelist: *${inv.packageName}*`,
        `--------------------------------`,
        `Harga Paket: ${formatRupiah(inv.basePrice)}`,
        `Diskon: - ${formatRupiah(inv.discount)}`,
        `*TOTAL TAGIHAN: ${formatRupiah(inv.total)}*`,
        `Metode: ${inv.paymentMethod}`,
        `--------------------------------`,
        `Terima kasih telah berlatih bersama ${state.settings.studioName}!`
      ].join('\n');
    }

    function sendInvoiceToClientWA(invNumber) {
      const inv = state.invoices.find(i => i.invoiceNumber === invNumber);
      if (!inv) return;
      const phone = normalizePhoneWA(inv.clientPhone);
      const msg = encodeURIComponent(buildInvoiceWhatsAppText(inv));
      window.open(`https://wa.me/${phone}?text=${msg}`, '_blank');
    }

    function sendInvoiceToAdminWA(invNumber) {
      const inv = state.invoices.find(i => i.invoiceNumber === invNumber);
      if (!inv) return;
      const adminPhone = inv.branch === 'Cibubur Pilates' ? state.settings.waCibubur : state.settings.waJakarta;
      const msg = encodeURIComponent(buildInvoiceWhatsAppText(inv));
      window.open(`https://wa.me/${normalizePhoneWA(adminPhone)}?text=${msg}`, '_blank');
    }

    function updateInvoiceHistoryBadge() {
      const el = document.getElementById('invoiceCountBadge');
      if (el) el.textContent = state.invoices.length;
    }

    function renderInvoiceHistoryList() {
      const container = document.getElementById('invoiceHistoryList');
      if (!state.invoices.length) {
        container.innerHTML = `<p style="text-align:center; color:var(--muted); padding:20px;">Belum ada riwayat invoice tersimpan.</p>`;
        return;
      }
      container.innerHTML = state.invoices.map(inv => `
        <div class="session-card" style="display:flex; justify-content:space-between; align-items:center; gap:10px;">
          <div>
            <div style="font-size:0.75rem; font-weight:800; color:var(--sage-dark);">${inv.invoiceNumber} • ${formatDateIndo(inv.date)}</div>
            <div style="font-weight:700; font-size:0.9rem;">${inv.clientName} — Teacher ${inv.teacher}</div>
            <div style="font-size:0.78rem; color:var(--muted);">${inv.packageName} • <strong>${formatRupiah(inv.total)}</strong></div>
          </div>
          <button class="btn btn-sm btn-gold" onclick="viewSpecificInvoice('${inv.invoiceNumber}')">🧾 Buka</button>
        </div>
      `).join('');
    }

    function viewSpecificInvoice(invNumber) {
      const inv = state.invoices.find(i => i.invoiceNumber === invNumber);
      if (!inv) return;
      lastGeneratedInvoice = inv;
      switchBookingModalTab('receipt');
    }

    // ==================== TEACHER PROFILE & AVATAR EDITOR ====================
    function getTeacherProfileData(teacherName) {
      const base = OFFICIAL_TEACHERS.find(item => item.name === teacherName) || OFFICIAL_TEACHERS[0];
      const custom = (state.teacherProfiles && state.teacherProfiles[base.name]) || {};
      return {
        ...base,
        role: custom.role !== undefined ? custom.role : base.role,
        cert: custom.cert !== undefined ? custom.cert : base.cert,
        bio: custom.bio !== undefined ? custom.bio : base.bio,
        specialties: Array.isArray(custom.specialties) && custom.specialties.length ? custom.specialties : base.specialties
      };
    }

    function getTeacherAvatarHtml(teacherName, sizePx, withEditButton) {
      const rawAvatarUrl = (state.teacherAvatars && state.teacherAvatars[teacherName]) || LOCKED_TEACHER_AVATARS[teacherName] || '';
      const avatarUrl = normalizeGoogleDriveImageUrl(rawAvatarUrl);
      const zoom = (state.teacherAvatarZooms && state.teacherAvatarZooms[teacherName]) || 100;
      const styleSize = sizePx ? `width:${sizePx}px; height:${sizePx}px;` : '';
      const innerContent = avatarUrl
        ? `<img src="${escapeHtmlAttr(avatarUrl)}" alt="Teacher ${escapeHtmlAttr(teacherName)}" style="transform:scale(${zoom / 100});" onerror="handleTeacherAvatarImgError(this, '${escapeHtmlAttr(teacherName[0])}')" />`
        : `${teacherName[0]}`;

      if (withEditButton) {
        return `
          <div class="teacher-avatar-wrap" onclick="event.stopPropagation(); openTeacherAvatarEditorModal('${escapeHtmlAttr(teacherName)}')" title="Klik untuk ganti / edit foto Teacher ${escapeHtmlAttr(teacherName)}">
            <div class="teacher-avatar" style="${styleSize} margin-bottom:0;">${innerContent}</div>
            <button type="button" class="teacher-avatar-edit-btn" onclick="event.stopPropagation(); openTeacherAvatarEditorModal('${escapeHtmlAttr(teacherName)}')">✎ Edit</button>
          </div>
        `;
      }
      return `<div class="teacher-avatar" style="${styleSize}">${innerContent}</div>`;
    }

    window.openTeacherAvatarEditorModal = function(teacherName) {
      activeEditingTeacherAvatar = teacherName || 'Mila';
      tempTeacherAvatarUrl = (state.teacherAvatars && state.teacherAvatars[activeEditingTeacherAvatar]) || '';
      tempTeacherAvatarZoom = (state.teacherAvatarZooms && state.teacherAvatarZooms[activeEditingTeacherAvatar]) || 100;

      const titleEl = document.getElementById('teacherAvatarModalTitle');
      if (titleEl) titleEl.textContent = `👩‍🏫 Edit Foto Profil — Teacher ${activeEditingTeacherAvatar}`;

      const fileInp = document.getElementById('teacherAvatarFileInput');
      const urlInp = document.getElementById('teacherAvatarUrlInput');
      const zoomInp = document.getElementById('teacherAvatarZoomRangeInput');
      if (fileInp) fileInp.value = '';
      if (urlInp) urlInp.value = tempTeacherAvatarUrl.startsWith('data:') ? '' : tempTeacherAvatarUrl;
      if (zoomInp) zoomInp.value = tempTeacherAvatarZoom;

      updateTeacherAvatarModalPreview();
      openModal('teacherAvatarEditorModal');
    };

    function updateTeacherAvatarModalPreview() {
      const box = document.getElementById('teacherAvatarModalPreviewBox');
      const lbl = document.getElementById('teacherAvatarZoomLabel');
      if (lbl) lbl.textContent = `${tempTeacherAvatarZoom}%`;
      if (!box) return;
      if (tempTeacherAvatarUrl) {
        box.innerHTML = `<img src="${escapeHtmlAttr(tempTeacherAvatarUrl)}" alt="Preview Teacher" style="transform:scale(${tempTeacherAvatarZoom / 100});" onerror="handleTeacherAvatarImgError(this, '${escapeHtmlAttr(activeEditingTeacherAvatar[0])}')" />`;
      } else {
        box.textContent = activeEditingTeacherAvatar[0];
      }
    }

    window.previewUploadedTeacherAvatarFile = function(e) {
      const file = e.target.files && e.target.files[0];
      if (!file) return;
      compressImageFileToDataUrl(file, 600, 0.86, (dataUrl) => {
        tempTeacherAvatarUrl = dataUrl;
        updateTeacherAvatarModalPreview();
      });
    };

    window.previewTeacherAvatarUrlInput = function(val) {
      tempTeacherAvatarUrl = normalizeGoogleDriveImageUrl(val);
      updateTeacherAvatarModalPreview();
    };

    window.previewTeacherAvatarZoomInput = function(val) {
      tempTeacherAvatarZoom = Number(val || 100);
      updateTeacherAvatarModalPreview();
    };

    window.saveTeacherAvatarEditor = function(e) {
      e.preventDefault();
      if (!state.teacherAvatars) state.teacherAvatars = {};
      if (!state.teacherAvatarZooms) state.teacherAvatarZooms = {};
      const typedUrl = normalizeGoogleDriveImageUrl((document.getElementById('teacherAvatarUrlInput') && document.getElementById('teacherAvatarUrlInput').value) || '');
      const finalAvatar = (tempTeacherAvatarUrl && tempTeacherAvatarUrl.startsWith('data:')) ? tempTeacherAvatarUrl : (typedUrl || tempTeacherAvatarUrl);
      state.teacherAvatars[activeEditingTeacherAvatar] = finalAvatar;
      state.teacherAvatarZooms[activeEditingTeacherAvatar] = tempTeacherAvatarZoom;
      saveStateToStorage();
      closeModal('teacherAvatarEditorModal');
      if (state.activePage === 'teachers') renderTeachersPage();
      if (state.activePage === 'teacher-detail') renderTeacherDetailPage(state.selectedTeacherProfile);
      showToast(`✅ Foto profil Teacher ${activeEditingTeacherAvatar} disimpan & dikunci permanen!`);
    };

    window.resetTeacherAvatarDefault = function() {
      tempTeacherAvatarUrl = normalizeGoogleDriveImageUrl(LOCKED_TEACHER_AVATARS[activeEditingTeacherAvatar] || '');
      tempTeacherAvatarZoom = 100;
      if (!state.teacherAvatars) state.teacherAvatars = {};
      if (!state.teacherAvatarZooms) state.teacherAvatarZooms = {};
      state.teacherAvatars[activeEditingTeacherAvatar] = tempTeacherAvatarUrl;
      state.teacherAvatarZooms[activeEditingTeacherAvatar] = 100;
      saveStateToStorage();
      updateTeacherAvatarModalPreview();
      if (state.activePage === 'teachers') renderTeachersPage();
      if (state.activePage === 'teacher-detail') renderTeacherDetailPage(state.selectedTeacherProfile);
      showToast(`🔄 Foto Teacher ${activeEditingTeacherAvatar} dikembalikan ke pengaturan awal.`);
    };

    function renderTeachersPage() {
      const grid = document.getElementById('teachersPageGrid');
      if (!grid) return;
      grid.innerHTML = OFFICIAL_TEACHERS.map(item => {
        const t = getTeacherProfileData(item.name);
        const count = state.sessions.filter(s => s.teacher === t.name && s.date.startsWith(String(state.currentYear))).length;
        const mediaCount = ((state.teacherMedia && state.teacherMedia[t.name]) || []).length;
        const tags = t.specialties.map(sp => `<span class="month-badge" style="margin-right:4px;">${sp}</span>`).join('');
        return `
          <div class="luxury-card teacher-card-clickable" onclick="openTeacherProfilePage('${t.name}')">
            ${getTeacherAvatarHtml(t.name, 72, true)}
            <h3 style="font-size:1.6rem; color:var(--ink); text-decoration:underline; text-decoration-color:rgba(212,175,55,0.6);">Teacher ${t.name} →</h3>
            <div style="font-size:0.78rem; font-weight:700; color:var(--sage); margin-bottom:4px;">${t.role}</div>
            <div style="font-size:0.74rem; color:var(--muted); margin-bottom:10px;">${t.cert}</div>
            <p style="font-size:0.84rem; color:var(--ink); margin-bottom:12px;">${t.bio}</p>
            <div style="margin-bottom:12px;">${tags}</div>
            <div style="font-size:0.76rem; color:var(--muted); margin-bottom:14px;">
              📅 <strong>${count} sesi</strong> terjadwal • 🎬 <strong>${mediaCount} foto/video</strong> mengajar
            </div>
            <div style="display:flex; flex-direction:column; gap:8px;">
              <button type="button" class="btn btn-primary" style="width:100%; justify-content:center;" onclick="event.stopPropagation(); openTeacherProfilePage('${t.name}')">🎬 Buka Profil, Foto & Video</button>
              <button type="button" class="btn btn-gold" style="width:100%; justify-content:center;" onclick="event.stopPropagation(); openBookingModal(state.selectedDate, null, '${t.name}')">✨ Book ${t.name} + Invoice</button>
            </div>
          </div>
        `;
      }).join('');
    }

    function renderTeacherDetailPage(teacherName) {
      const t = getTeacherProfileData(teacherName);
      const mediaList = (state.teacherMedia && state.teacherMedia[t.name]) || [];
      const upcomingSessions = state.sessions
        .filter(s => s.teacher === t.name && s.date >= state.selectedDate)
        .sort((a, b) => (a.date + a.start).localeCompare(b.date + b.start))
        .slice(0, 4);

      document.getElementById('teacherDetailHeader').innerHTML = `
        <div style="display:flex; align-items:center; gap:18px; flex-wrap:wrap;">
          ${getTeacherAvatarHtml(t.name, 82, true)}
          <div>
            <span class="month-badge" style="margin-bottom:4px; display:inline-block;">${t.role}</span>
            <h2>Teacher ${t.name} — Profil, Foto & Video Mengajar</h2>
            <p>${t.cert}</p>
          </div>
        </div>
        <div class="subpage-nav-btns">
          <button type="button" class="btn" onclick="openTeacherAvatarEditorModal('${t.name}')">🖼️ Ganti Foto Profil</button>
          <button type="button" class="btn btn-primary" onclick="openTeacherMediaModal('${t.name}', 'video')">🎬 Upload Foto / Video Mengajar</button>
          <button type="button" class="btn btn-gold" onclick="openBookingModal(state.selectedDate, null, '${t.name}')">✨ Book ${t.name} + Invoice</button>
          <button type="button" class="btn" onclick="openInNewBrowserTab('teacher-detail', { teacher: '${t.name}' })">↗ Tab Baru</button>
          <button type="button" class="btn" onclick="navigateToPage('teachers')">← Semua Teacher</button>
        </div>
      `;

      const mediaCardsHtml = mediaList.length
        ? mediaList.map(m => {
            const mediaElement = renderMediaEmbedOrElement(m.url, m.type || 'video', m.title);
            return `
              <div class="teacher-media-card">
                ${mediaElement}
                <div class="teacher-media-body">
                  <div>
                    <span class="month-badge" style="margin-bottom:4px; display:inline-block;">${m.type === 'video' ? '🎬 Video Mengajar' : '📸 Foto Mengajar'}</span>
                    <div style="font-weight:700; color:var(--ink);">${m.title}</div>
                  </div>
                  <button type="button" class="btn btn-sm btn-danger" onclick="deleteTeacherMedia('${t.name}', '${m.id}')">🗑️</button>
                </div>
              </div>
            `;
          }).join('')
        : `<div class="luxury-card" style="text-align:center; color:var(--muted);">Belum ada foto atau video mengajar untuk Teacher ${t.name}. Klik tombol <strong>🎬 Upload Foto / Video Mengajar</strong> untuk menambahkan.</div>`;

      const sessionsHtml = upcomingSessions.length
        ? upcomingSessions.map(s => `
            <div style="display:flex; justify-content:space-between; align-items:center; padding:10px 14px; background:var(--surface-soft); border:1px solid var(--border); border-radius:12px; margin-bottom:8px; flex-wrap:wrap; gap:8px;">
              <div>
                <strong>${formatDateIndo(s.date)}</strong> • ⏰ ${s.start}–${s.end}<br/>
                <span style="font-size:0.82rem; color:var(--muted);">${s.title} (${s.branch})</span>
              </div>
              <button type="button" class="btn btn-sm btn-gold" onclick="openBookingModal('${s.date}', '${s.id}')">✨ Book Sesi Ini</button>
            </div>
          `).join('')
        : `<p style="font-size:0.84rem; color:var(--muted);">Silakan pilih tanggal pada kalender untuk reservasi sesi bersama Teacher ${t.name}.</p>`;

      document.getElementById('teacherDetailBody').innerHTML = `
        <div class="cards-grid-2" style="margin-bottom:24px;">
          <div class="luxury-card">
            <div style="display:flex; justify-content:space-between; align-items:center; gap:8px; margin-bottom:10px; flex-wrap:wrap;">
              <h3 style="font-size:1.5rem; margin:0;">Tentang Teacher ${t.name}</h3>
              <button type="button" id="toggleEditTeacherBioBtn" class="btn btn-sm btn-gold" onclick="toggleTeacherBioEditor('${t.name}')">✎ Edit Deskripsi</button>
            </div>

            <div id="teacherBioReadView">
              <p style="font-size:0.88rem; color:var(--ink); margin-bottom:12px; white-space:pre-line;">${t.bio}</p>
              <div style="display:flex; flex-wrap:wrap; gap:6px; margin-bottom:14px;">
                ${t.specialties.map(sp => `<span class="month-badge">${sp}</span>`).join('')}
              </div>
            </div>

            <form id="teacherBioEditForm" style="display:none; background:var(--surface-soft); border:1px solid var(--border); border-radius:12px; padding:12px; margin-bottom:14px;" onsubmit="saveTeacherBioEditor(event, '${t.name}')">
              <div class="form-group">
                <label>Jabatan / Spesialisasi Utama</label>
                <input type="text" id="editTeacherRoleInput" class="form-control" value="${escapeHtmlAttr(t.role)}" required />
              </div>
              <div class="form-group">
                <label>Sertifikasi & Pengalaman</label>
                <input type="text" id="editTeacherCertInput" class="form-control" value="${escapeHtmlAttr(t.cert)}" required />
              </div>
              <div class="form-group">
                <label>Deskripsi Lengkap Teacher ${t.name}</label>
                <textarea id="editTeacherBioTextarea" class="form-control" rows="4" required placeholder="Tulis profil, gaya mengajar, dan keahlian Teacher ${t.name}...">${t.bio}</textarea>
              </div>
              <div class="form-group">
                <label>Tag Keahlian (Pisahkan dengan koma)</label>
                <input type="text" id="editTeacherTagsInput" class="form-control" value="${escapeHtmlAttr(t.specialties.join(', '))}" placeholder="Reformer Flow, Core, Private 1-on-1" />
              </div>
              <div style="display:flex; gap:8px; justify-content:flex-end;">
                <button type="button" class="btn btn-sm" onclick="toggleTeacherBioEditor('${t.name}')">Batal</button>
                <button type="submit" class="btn btn-sm btn-primary">💾 Simpan Deskripsi</button>
              </div>
            </form>

            <div style="display:flex; flex-wrap:wrap; gap:8px;">
              <button type="button" class="btn btn-primary" onclick="openTeacherMediaModal('${t.name}', 'photo')">📸 Upload Foto Mengajar</button>
              <button type="button" class="btn btn-gold" onclick="openTeacherMediaModal('${t.name}', 'video')">🎬 Upload Video Mengajar</button>
            </div>
          </div>
          <div class="luxury-card">
            <h3 style="font-size:1.5rem; margin-bottom:10px;">📅 Jadwal Mengajar Terdekat</h3>
            ${sessionsHtml}
          </div>
        </div>

        <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:14px; flex-wrap:wrap; gap:10px;">
          <h3 style="font-size:1.65rem;">🎬 Dokumentasi Foto & Video Mengajar (${mediaList.length})</h3>
          <button type="button" class="btn btn-gold" onclick="openTeacherMediaModal('${t.name}', 'video')">+ Tambah Dokumentasi Baru</button>
        </div>
        <div class="teacher-media-grid">${mediaCardsHtml}</div>
      `;
    }

    function toggleTeacherBioEditor(teacherName) {
      const readView = document.getElementById('teacherBioReadView');
      const editForm = document.getElementById('teacherBioEditForm');
      const btn = document.getElementById('toggleEditTeacherBioBtn');
      if (!readView || !editForm) return;
      const isEditing = editForm.style.display === 'block';
      editForm.style.display = isEditing ? 'none' : 'block';
      readView.style.display = isEditing ? 'block' : 'none';
      if (btn) btn.textContent = isEditing ? '✎ Edit Deskripsi' : '✕ Tutup Editor';
    }

    function saveTeacherBioEditor(e, teacherName) {
      e.preventDefault();
      const role = document.getElementById('editTeacherRoleInput').value.trim();
      const cert = document.getElementById('editTeacherCertInput').value.trim();
      const bio = document.getElementById('editTeacherBioTextarea').value.trim();
      const tagsRaw = document.getElementById('editTeacherTagsInput').value;
      const specialties = tagsRaw.split(',').map(s => s.trim()).filter(Boolean);

      if (!state.teacherProfiles) state.teacherProfiles = {};
      state.teacherProfiles[teacherName] = {
        role,
        cert,
        bio,
        specialties: specialties.length ? specialties : ['Reformer Pilates']
      };

      saveStateToStorage();
      renderTeacherDetailPage(teacherName);
      showToast(`✅ Deskripsi Teacher ${teacherName} berhasil disimpan permanen!`);
    }

    function openTeacherMediaModal(teacherName, defaultType) {
      const target = teacherName || state.selectedTeacherProfile || 'Mila';
      document.getElementById('mediaTargetTeacher').value = target;
      document.getElementById('teacherMediaModalTitle').textContent = `🎬 Upload Dokumentasi — Teacher ${target}`;
      document.getElementById('mediaTypeSelect').value = defaultType || 'video';
      document.getElementById('mediaTitleInput').value = '';
      document.getElementById('mediaFileInput').value = '';
      document.getElementById('mediaUrlInput').value = '';
      document.getElementById('mediaSetAsAvatar').checked = false;
      toggleTeacherMediaInputMode();
      openModal('teacherMediaModal');
    }

    function toggleTeacherMediaInputMode() {
      const type = document.getElementById('mediaTypeSelect').value;
      const fileInput = document.getElementById('mediaFileInput');
      const avatarCheckWrap = document.getElementById('mediaSetAsAvatar').parentElement;
      if (type === 'video') {
        fileInput.accept = 'video/*';
        avatarCheckWrap.style.display = 'none';
      } else {
        fileInput.accept = 'image/*';
        avatarCheckWrap.style.display = 'flex';
      }
    }

    function saveTeacherTeachingMedia(e) {
      e.preventDefault();
      const teacherName = document.getElementById('mediaTargetTeacher').value;
      const type = document.getElementById('mediaTypeSelect').value;
      const title = document.getElementById('mediaTitleInput').value.trim();
      const rawUrl = document.getElementById('mediaUrlInput').value.trim();
      const urlVal = type === 'video' ? rawUrl : normalizeGoogleDriveImageUrl(rawUrl);
      const fileInput = document.getElementById('mediaFileInput');
      const setAsAvatar = document.getElementById('mediaSetAsAvatar').checked;

      const finalizeMedia = (finalUrl) => {
        if (!finalUrl) {
          showToast('⚠️ Pilih file dari perangkat atau masukkan URL foto/video.');
          return;
        }
        if (!state.teacherMedia[teacherName]) state.teacherMedia[teacherName] = [];
        state.teacherMedia[teacherName].unshift({
          id: `tm_${Date.now()}`,
          type,
          title,
          url: finalUrl
        });
        if (type === 'photo' && setAsAvatar) {
          state.teacherAvatars[teacherName] = finalUrl;
        }
        saveStateToStorage();
        closeModal('teacherMediaModal');
        if (state.activePage === 'teacher-detail') {
          renderTeacherDetailPage(teacherName);
        } else {
          renderTeachersPage();
        }
        showToast(`✅ ${type === 'video' ? 'Video' : 'Foto'} mengajar Teacher ${teacherName} tersimpan & terkunci!`);
      };

      if (fileInput.files && fileInput.files[0]) {
        const file = fileInput.files[0];
        if (type === 'photo') {
          compressImageFileToDataUrl(file, 900, 0.82, finalizeMedia);
        } else {
          const reader = new FileReader();
          reader.onload = (ev) => finalizeMedia(ev.target.result);
          reader.readAsDataURL(file);
        }
      } else {
        finalizeMedia(urlVal);
      }
    }

    function compressImageFileToDataUrl(file, maxWidth, quality, callback) {
      const reader = new FileReader();
      reader.onload = (ev) => {
        const img = new Image();
        img.onload = () => {
          const scale = Math.min(1, maxWidth / img.width);
          const canvas = document.createElement('canvas');
          canvas.width = Math.round(img.width * scale);
          canvas.height = Math.round(img.height * scale);
          const ctx = canvas.getContext('2d');
          ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
          callback(canvas.toDataURL('image/jpeg', quality));
        };
        img.onerror = () => callback(ev.target.result);
        img.src = ev.target.result;
      };
      reader.readAsDataURL(file);
    }

    function deleteTeacherMedia(teacherName, mediaId) {
      state.teacherMedia[teacherName] = (state.teacherMedia[teacherName] || []).filter(m => m.id !== mediaId);
      saveStateToStorage();
      renderTeacherDetailPage(teacherName);
      showToast('🗑️ Dokumentasi dihapus.');
    }

    function renderLocationsPage() {
      const grid = document.getElementById('locationsPageGrid');
      if (!grid) return;
      grid.innerHTML = BRANCHES.map(b => `
        <div class="luxury-card">
          <span class="month-badge" style="margin-bottom:8px; display:inline-block;">${b.badge}</span>
          <h3 style="font-size:1.7rem; margin-bottom:6px;">${b.name}</h3>
          <p style="font-size:0.86rem; color:var(--muted); margin-bottom:6px;">📍 ${b.address}</p>
          <p style="font-size:0.84rem; font-weight:600; color:var(--sage-dark); margin-bottom:14px;">🕒 ${b.hours} • Instagram: ${b.ig}</p>
          <div style="border-radius:14px; overflow:hidden; border:1px solid var(--border); margin-bottom:14px; height:250px;">
            <iframe src="${b.embedUrl}" width="100%" height="100%" style="border:0;" loading="lazy" referrerpolicy="no-referrer-when-downgrade" title="Peta ${escapeHtmlAttr(b.name)}"></iframe>
          </div>
          <div style="display:flex; flex-wrap:wrap; gap:8px;">
            <a href="${b.mapsUrl}" target="_blank" rel="noopener" class="btn btn-gold" style="flex:1; justify-content:center;">🗺️ Buka di Google Maps</a>
            <button class="btn btn-primary" onclick="openBookingModal()">✨ Booking Cabang Ini</button>
          </div>
        </div>
      `).join('');
    }

    // ==================== GALLERY STUDIO (FOTO & VIDEO) ====================
    function renderGalleryPage() {
      const pulseGrid = document.getElementById('galleryPulseGrid');
      const cibuburGrid = document.getElementById('galleryCibuburGrid');
      if (!pulseGrid || !cibuburGrid) return;

      const renderBranchGallery = (branchName, gridEl) => {
        const branchItems = state.gallery.filter(item =>
          branchName === 'Pulse Pilates Jakarta'
            ? (!item.branch || item.branch === 'Pulse Pilates Jakarta')
            : item.branch === 'Cibubur Pilates'
        );

        const cardsHtml = branchItems.map(item => `
          <div class="gallery-item">
            ${renderMediaEmbedOrElement(item.url, item.type || 'photo', item.caption)}
            <div class="gallery-caption">
              <span><span class="media-type-pill">${item.type === 'video' ? '🎬 Video' : '📸 Foto'}</span> ${escapeHtmlAttr(item.caption)}</span>
              <button type="button" class="btn btn-sm btn-danger" onclick="deleteGalleryItem('${item.id}')" title="Hapus media ini">🗑️</button>
            </div>
          </div>
        `).join('');

        gridEl.innerHTML = cardsHtml || `<p style="font-size:0.82rem; color:var(--muted);">Belum ada foto atau video untuk ${branchName}.</p>`;
      };

      renderBranchGallery('Pulse Pilates Jakarta', pulseGrid);
      renderBranchGallery('Cibubur Pilates', cibuburGrid);
    }

    function renderPackagesPage() {
      const renderBranchCards = (branchName) => {
        const branchItems = state.packages.filter(p => p.branch === branchName);
        return branchItems.map(p => `
          <div class="luxury-card" style="display:flex; flex-direction:column; justify-content:space-between; padding:18px;">
            <div>
              <div style="display:flex; justify-content:space-between; align-items:center; gap:6px;">
                <span class="month-badge">${p.sessions}</span>
                ${state.isAdmin ? `<button type="button" class="btn btn-sm" style="padding:3px 9px; font-size:0.72rem;" onclick="openEditSinglePackageModal('${p.id}')">✎ Edit</button>` : ''}
              </div>
              <h3 style="font-size:1.35rem; margin:10px 0 4px;">${p.name}</h3>
              <div style="font-family:'Tenor Sans',serif; font-size:1.85rem; font-weight:700; color:var(--sage-dark); margin-bottom:10px;">
                ${formatRupiah(p.price)}
              </div>
              <p style="font-size:0.82rem; color:var(--muted); margin-bottom:14px;">${p.desc}</p>
            </div>
            <button class="btn btn-gold" style="width:100%; justify-content:center; font-size:0.78rem;" onclick="openBookingWithSpecificPackage('${p.id}')">🧾 Pilih Paket & Terbitkan Invoice</button>
          </div>
        `).join('');
      };

      const jktGrid = document.getElementById('packagesJakartaGrid');
      const cbbGrid = document.getElementById('packagesCibuburGrid');
      if (jktGrid) jktGrid.innerHTML = renderBranchCards('Pulse Pilates Jakarta');
      if (cbbGrid) cbbGrid.innerHTML = renderBranchCards('Cibubur Pilates');

      const faqList = document.getElementById('faqPageList');
      if (faqList) {
        faqList.innerHTML = DEFAULT_FAQS.map(f => `
          <div style="background:var(--surface-soft); padding:16px; border-radius:14px; border:1px solid var(--border);">
            <strong style="display:block; font-size:0.9rem; color:var(--ink); margin-bottom:6px;">${f.q}</strong>
            <p style="font-size:0.82rem; color:var(--muted);">${f.a}</p>
          </div>
        `).join('');
      }
      updateAdminModeUI();
    }

    function openEditPricelistModal(targetBranch) {
      if (!state.isAdmin) {
        showToast('🔒 Hanya Admin yang dapat mengedit harga pricelist.');
        return;
      }
      const renderEditGroup = (branchName) => {
        const items = state.packages.filter(p => p.branch === branchName);
        return `
          <div style="margin-bottom:16px; padding:12px; background:var(--surface-soft); border:1px solid var(--border); border-radius:12px;">
            <strong style="display:block; margin-bottom:10px; color:var(--sage-dark);">📍 ${branchName}</strong>
            ${items.map(p => `
              <div style="background:#FFFFFF; border:1px solid var(--border); border-radius:10px; padding:10px; margin-bottom:10px;">
                <div class="form-grid">
                  <div class="form-group" style="margin-bottom:6px;">
                    <label>Nama Paket</label>
                    <input type="text" id="edit_pkg_name_${p.id}" class="form-control" value="${escapeHtmlAttr(p.name)}" required />
                  </div>
                  <div class="form-group" style="margin-bottom:6px;">
                    <label>Harga (Rp)</label>
                    <input type="number" id="edit_pkg_${p.id}" class="form-control" value="${p.price}" min="0" step="5000" required />
                  </div>
                </div>
                <div class="form-grid">
                  <div class="form-group" style="margin-bottom:0;">
                    <label>Masa Berlaku / Sesi</label>
                    <input type="text" id="edit_pkg_sess_${p.id}" class="form-control" value="${escapeHtmlAttr(p.sessions)}" required />
                  </div>
                  <div class="form-group" style="margin-bottom:0;">
                    <label>Deskripsi Singkat</label>
                    <input type="text" id="edit_pkg_desc_${p.id}" class="form-control" value="${escapeHtmlAttr(p.desc)}" required />
                  </div>
                </div>
              </div>
            `).join('')}
          </div>
        `;
      };

      if (targetBranch) {
        document.getElementById('pricelistEditFields').innerHTML = renderEditGroup(targetBranch);
      } else {
        document.getElementById('pricelistEditFields').innerHTML =
          renderEditGroup('Pulse Pilates Jakarta') + renderEditGroup('Cibubur Pilates');
      }
      openModal('pricelistModal');
    }

    function openEditSinglePackageModal(pkgId) {
      if (!state.isAdmin) {
        showToast('🔒 Hanya Admin yang dapat mengedit paket kelas.');
        return;
      }
      const p = state.packages.find(item => item.id === pkgId);
      if (!p) return;
      document.getElementById('pricelistEditFields').innerHTML = `
        <div style="margin-bottom:12px; padding:12px; background:var(--surface-soft); border:1px solid var(--border); border-radius:12px;">
          <strong style="display:block; margin-bottom:10px; color:var(--sage-dark);">📍 ${p.branch}</strong>
          <div class="form-group">
            <label>Nama Paket</label>
            <input type="text" id="edit_pkg_name_${p.id}" class="form-control" value="${escapeHtmlAttr(p.name)}" required />
          </div>
          <div class="form-group">
            <label>Harga (Rp)</label>
            <input type="number" id="edit_pkg_${p.id}" class="form-control" value="${p.price}" min="0" step="5000" required />
          </div>
          <div class="form-group">
            <label>Masa Berlaku / Sesi</label>
            <input type="text" id="edit_pkg_sess_${p.id}" class="form-control" value="${escapeHtmlAttr(p.sessions)}" required />
          </div>
          <div class="form-group" style="margin-bottom:0;">
            <label>Deskripsi Singkat</label>
            <input type="text" id="edit_pkg_desc_${p.id}" class="form-control" value="${escapeHtmlAttr(p.desc)}" required />
          </div>
        </div>
      `;
      openModal('pricelistModal');
    }

    function savePricelistForm(e) {
      e.preventDefault();
      if (!state.isAdmin) return;
      state.packages.forEach(p => {
        const priceInput = document.getElementById(`edit_pkg_${p.id}`);
        const nameInput = document.getElementById(`edit_pkg_name_${p.id}`);
        const sessInput = document.getElementById(`edit_pkg_sess_${p.id}`);
        const descInput = document.getElementById(`edit_pkg_desc_${p.id}`);
        if (priceInput) p.price = Number(priceInput.value || p.price);
        if (nameInput && nameInput.value.trim()) p.name = nameInput.value.trim();
        if (sessInput && sessInput.value.trim()) p.sessions = sessInput.value.trim();
        if (descInput && descInput.value.trim()) p.desc = descInput.value.trim();
      });
      saveStateToStorage();
      closeModal('pricelistModal');
      renderPackagesPage();
      showToast('💎 Pricelist diperbarui & otomatis tersinkronisasi ke Invoice.');
    }

    function openBookingWithSpecificPackage(pkgId) {
      const pkg = state.packages.find(p => p.id === pkgId);
      openBookingModal(state.selectedDate);
      if (pkg && pkg.branch) {
        document.getElementById('bookBranch').value = pkg.branch;
        populateAvailableSessionsForBooking();
      }
      document.getElementById('bookPackageSelect').value = pkgId;
      recalculateBookingInvoice();
    }

    function renderContactPage() {
      const container = document.getElementById('contactCardsContainer');
      if (!container) return;
      container.innerHTML = `
        <h3 style="font-size:1.55rem; margin-bottom:14px;">📲 Kontak Resmi Cabang Studio</h3>
        <div style="display:flex; flex-direction:column; gap:12px;">
          <div style="background:var(--surface-soft); padding:14px; border-radius:12px; border:1px solid var(--border);">
            <strong>📍 Admin Cibubur Pilates</strong>
            <p style="font-size:0.82rem; color:var(--muted); margin:4px 0 10px;">WhatsApp: +${state.settings.waCibubur} • IG: @cibuburpilates</p>
            <a href="https://wa.me/${normalizePhoneWA(state.settings.waCibubur)}" target="_blank" class="btn btn-gold btn-sm">💬 Chat WA Cibubur</a>
          </div>
          <div style="background:var(--surface-soft); padding:14px; border-radius:12px; border:1px solid var(--border);">
            <strong>📍 Admin Pulse Pilates Jakarta</strong>
            <p style="font-size:0.82rem; color:var(--muted); margin:4px 0 10px;">WhatsApp: +${state.settings.waJakarta} • IG: @pulsepilates_jakarta</p>
            <a href="https://wa.me/${normalizePhoneWA(state.settings.waJakarta)}" target="_blank" class="btn btn-gold btn-sm">💬 Chat WA Jakarta</a>
          </div>
          <div style="background:var(--surface-soft); padding:14px; border-radius:12px; border:1px solid var(--border);">
            <strong>✉️ Email Manajemen & Kerja Sama</strong>
            <p style="font-size:0.82rem; color:var(--muted); margin-top:4px;">${state.settings.studioEmail}</p>
          </div>
        </div>
      `;
    }

    // ==================== CRUD SESSIONS, HOLIDAYS, SETTINGS, GALLERY ====================
    function openSessionModal(sessionId, prefillDate) {
      if (!state.isAdmin) {
        showToast('🔒 Aktifkan Mode Admin terlebih dahulu.');
        return;
      }
      const existing = sessionId ? state.sessions.find(s => s.id === sessionId) : null;
      document.getElementById('sessionModalTitle').textContent = existing ? '✎ Edit Jadwal Kelas' : '+ Tambah Jadwal Kelas';
      document.getElementById('editSessionId').value = existing ? existing.id : '';
      document.getElementById('sessTitle').value = existing ? existing.title : '';
      document.getElementById('sessBranch').value = existing ? existing.branch : 'Cibubur Pilates';
      document.getElementById('sessTeacher').value = existing ? existing.teacher : 'Mila';
      document.getElementById('sessCategory').value = existing ? existing.category : 'reformer';
      document.getElementById('sessDate').value = existing ? existing.date : (prefillDate || state.selectedDate);
      document.getElementById('sessStart').value = existing ? existing.start : '09:00';
      document.getElementById('sessEnd').value = existing ? existing.end : '10:00';
      document.getElementById('sessCapacity').value = existing ? existing.capacity : 6;
      document.getElementById('sessNotes').value = existing ? (existing.notes || '') : '';
      document.getElementById('repeatGroup').style.display = existing ? 'none' : 'flex';
      openModal('sessionModal');
    }

    function saveSessionForm(e) {
      e.preventDefault();
      const id = document.getElementById('editSessionId').value;
      const title = document.getElementById('sessTitle').value.trim();
      const branch = document.getElementById('sessBranch').value;
      const teacher = document.getElementById('sessTeacher').value;
      const category = document.getElementById('sessCategory').value;
      const date = document.getElementById('sessDate').value;
      const start = document.getElementById('sessStart').value;
      const end = document.getElementById('sessEnd').value;
      const capacity = Number(document.getElementById('sessCapacity').value || 6);
      const notes = document.getElementById('sessNotes').value.trim();
      const repeatWeeks = Number(document.getElementById('sessRepeatWeeks').value || 1);

      if (id) {
        const idx = state.sessions.findIndex(s => s.id === id);
        if (idx !== -1) {
          state.sessions[idx] = { ...state.sessions[idx], title, branch, teacher, category, date, start, end, capacity, notes };
        }
        showToast('✅ Jadwal berhasil diperbarui.');
      } else {
        const baseDate = new Date(date + 'T00:00:00');
        for (let w = 0; w < repeatWeeks; w++) {
          const d = new Date(baseDate);
          d.setDate(d.getDate() + w * 7);
          const iso = formatDateISO(d);
          state.sessions.push({
            id: `sess_${Date.now()}_${w}`,
            date: iso,
            start,
            end,
            title,
            teacher,
            category,
            branch,
            capacity,
            bookedClients: [],
            notes
          });
        }
        showToast(`✅ ${repeatWeeks} sesi jadwal berhasil ditambahkan.`);
      }

      state.selectedDate = date;
      saveStateToStorage();
      closeModal('sessionModal');
      renderAll();
    }

    function deleteSession(id) {
      if (!state.isAdmin) return;
      state.sessions = state.sessions.filter(s => s.id !== id);
      saveStateToStorage();
      renderAll();
      showToast('🗑️ Jadwal sesi dihapus.');
    }

    function openHolidayModal() {
      if (!state.isAdmin) return;
      document.getElementById('holDate').value = state.selectedDate;
      renderHolidayList();
      openModal('holidayModal');
    }

    function renderHolidayList() {
      const container = document.getElementById('holidayListContainer');
      const sorted = [...state.holidays].sort((a, b) => a.date.localeCompare(b.date));
      container.innerHTML = sorted.map(h => `
        <div style="display:flex; justify-content:space-between; align-items:center; padding:8px 12px; background:var(--holiday-bg); border-radius:10px; margin-bottom:6px; font-size:0.82rem;">
          <span><strong>${formatDateIndo(h.date)}</strong> — ${h.name}</span>
          <button class="btn btn-sm btn-danger" onclick="removeHoliday('${h.date}')">Hapus</button>
        </div>
      `).join('');
    }

    function addHoliday(e) {
      e.preventDefault();
      const date = document.getElementById('holDate').value;
      const name = document.getElementById('holName').value.trim();
      state.holidays = state.holidays.filter(h => h.date !== date);
      state.holidays.push({ date, name });
      saveStateToStorage();
      renderHolidayList();
      renderAll();
      showToast('🗓️ Hari libur ditambahkan.');
    }

    function removeHoliday(date) {
      state.holidays = state.holidays.filter(h => h.date !== date);
      saveStateToStorage();
      renderHolidayList();
      renderAll();
    }

    function openSettingsModal() {
      if (!state.isAdmin) return;
      document.getElementById('setStudioName').value = state.settings.studioName;
      document.getElementById('setStudioSubtitle').value = state.settings.studioSubtitle;
      document.getElementById('setWaCibubur').value = state.settings.waCibubur;
      document.getElementById('setWaJakarta').value = state.settings.waJakarta;
      document.getElementById('setStudioEmail').value = state.settings.studioEmail;
      document.getElementById('setAdminPin').value = state.settings.adminPin;
      openModal('settingsModal');
    }

    function saveSettingsForm(e) {
      e.preventDefault();
      state.settings.studioName = document.getElementById('setStudioName').value.trim();
      state.settings.studioSubtitle = document.getElementById('setStudioSubtitle').value.trim();
      state.settings.waCibubur = document.getElementById('setWaCibubur').value.trim();
      state.settings.waJakarta = document.getElementById('setWaJakarta').value.trim();
      state.settings.studioEmail = document.getElementById('setStudioEmail').value.trim();
      state.settings.adminPin = document.getElementById('setAdminPin').value.trim() || '1234';
      saveStateToStorage();
      applySettingsUI();
      closeModal('settingsModal');
      showToast('⚙️ Pengaturan studio disimpan.');
    }

    function applySettingsUI() {
      document.getElementById('studioNameDisplay').textContent = state.settings.studioName;
      document.getElementById('studioSubtitleDisplay').textContent = state.settings.studioSubtitle;
      renderStudioLogoBadge();
    }

    function openAddGalleryModal(defaultBranch) {
      tempGalleryUploadedFiles = [];
      const branchSel = document.getElementById('galBranchSelect');
      const typeSel = document.getElementById('galMediaTypeSelect');
      const fileInp = document.getElementById('galLaptopFileInput');
      const previewBox = document.getElementById('galLaptopSelectedPreview');
      const captionInp = document.getElementById('galCaptionInput');
      const urlInp = document.getElementById('galUrlInput');
      if (branchSel && defaultBranch) branchSel.value = defaultBranch;
      if (typeSel) typeSel.value = 'photo';
      if (fileInp) fileInp.value = '';
      if (previewBox) previewBox.innerHTML = '';
      if (captionInp) captionInp.value = '';
      if (urlInp) urlInp.value = '';
      openModal('addGalleryModal');
    }

    function previewGalleryLaptopFiles(e) {
      const file = e.target.files && e.target.files[0];
      const previewBox = document.getElementById('galLaptopSelectedPreview');
      if (!file) return;
      const isVid = file.type && file.type.startsWith('video/');
      if (isVid) {
        document.getElementById('galMediaTypeSelect').value = 'video';
        const reader = new FileReader();
        reader.onload = (ev) => {
          tempGalleryUploadedFiles = [{ name: file.name, type: 'video', dataUrl: ev.target.result }];
          previewBox.innerHTML = `<span style="font-size:0.78rem; color:var(--sage-dark); font-weight:700;">🎬 Video siap disimpan: ${escapeHtmlAttr(file.name)}</span>`;
        };
        reader.readAsDataURL(file);
      } else {
        document.getElementById('galMediaTypeSelect').value = 'photo';
        compressImageFileToDataUrl(file, 1000, 0.84, (dataUrl) => {
          tempGalleryUploadedFiles = [{ name: file.name, type: 'photo', dataUrl }];
          previewBox.innerHTML = `<img src="${dataUrl}" alt="Preview" style="width:82px; height:82px; object-fit:cover; border-radius:10px; border:1.5px solid var(--pulse-gold);" />`;
        });
      }
    }

    function saveGalleryItem(e) {
      e.preventDefault();
      const targetBranch = document.getElementById('galBranchSelect') ? document.getElementById('galBranchSelect').value : 'Pulse Pilates Jakarta';
      const mediaType = document.getElementById('galMediaTypeSelect') ? document.getElementById('galMediaTypeSelect').value : 'photo';
      const customCaption = document.getElementById('galCaptionInput').value.trim();
      const rawUrl = document.getElementById('galUrlInput').value.trim();
      const url = mediaType === 'video' ? rawUrl : normalizeGoogleDriveImageUrl(rawUrl);

      if (tempGalleryUploadedFiles.length > 0) {
        const item = tempGalleryUploadedFiles[0];
        state.gallery.unshift({
          id: `gal_${Date.now()}_${Math.floor(Math.random() * 1000)}`,
          type: item.type || mediaType,
          branch: targetBranch,
          caption: customCaption || item.name,
          url: item.dataUrl
        });
        saveStateToStorage();
        closeModal('addGalleryModal');
        renderGalleryPage();
        showToast(`✅ Media tersimpan & terkunci permanen di Gallery ${targetBranch}!`);
        tempGalleryUploadedFiles = [];
        return;
      }

      if (!url) {
        showToast('⚠️ Silakan pilih file dari perangkat atau masukkan URL foto/video.');
        return;
      }

      state.gallery.unshift({
        id: `gal_${Date.now()}`,
        type: mediaType,
        branch: targetBranch,
        caption: customCaption || `Ruang Latihan ${targetBranch}`,
        url
      });
      saveStateToStorage();
      closeModal('addGalleryModal');
      renderGalleryPage();
      showToast(`✅ ${mediaType === 'video' ? 'Video' : 'Foto'} tersimpan permanen di Gallery ${targetBranch}.`);
    }

    function deleteGalleryItem(id) {
      state.gallery = state.gallery.filter(g => g.id !== id);
      saveStateToStorage();
      renderGalleryPage();
      showToast('🗑️ Media dihapus dari Gallery.');
    }

    function shareDayScheduleWA() {
      const targetPhone = '628118281718';
      const daySessions = state.sessions.filter(s => s.date === state.selectedDate);
      const lines = daySessions.length
        ? daySessions.map(s => `• ${s.start}–${s.end} | ${s.title} (${s.teacher} - ${s.branch})`).join('\n')
        : 'Belum ada jadwal kelas pada tanggal ini.';
      const msg = encodeURIComponent(`*JADWAL ${state.settings.studioName.toUpperCase()}*\n📅 ${formatDateIndo(state.selectedDate)}\n\n${lines}`);
      window.open(`https://wa.me/${targetPhone}?text=${msg}`, '_blank', 'noopener');
    }

    // ==================== FORM JADWAL INTERNAL TEACHER (EXCEL-STYLE) ====================
    function openTeacherExcelModal(defaultTeacher) {
      activeExcelTeacher = defaultTeacher || activeExcelTeacher || 'Mila';
      switchTeacherExcelTab(activeExcelTeacher);
      openModal('teacherExcelModal');
    }

    function switchTeacherExcelTab(teacherName) {
      activeExcelTeacher = teacherName;
      OFFICIAL_TEACHERS.forEach(t => {
        const btn = document.getElementById(`excelTab_${t.name}`);
        if (btn) btn.classList.toggle('active', t.name === teacherName);
      });
      renderTeacherExcelTable();
    }

    function getCombinedTeacherExcelRows(teacherName) {
      if (!Array.isArray(state.teacherExcelRows)) state.teacherExcelRows = [];
      const customRows = state.teacherExcelRows.filter(r => r.teacher === teacherName);

      const existingSessionIds = new Set(customRows.map(r => r.linkedSessionId).filter(Boolean));
      const syncedFromCalendar = state.sessions
        .filter(s => s.teacher === teacherName && !existingSessionIds.has(s.id))
        .map(s => {
          const monthIdx = Number((s.date || '2026-12-17').split('-')[1]) - 1;
          const clientStr = (s.bookedClients && s.bookedClients.length)
            ? s.bookedClients.map(c => c.name).join(', ')
            : '';
          let classTypeLabel = 'Reformer Group';
          if (s.category === 'private') classTypeLabel = 'Private 1-on-1';
          else if (s.category === 'prenatal') classTypeLabel = 'Prenatal / Rehab';
          else if (s.category === 'mat') classTypeLabel = 'Mat & Core';
          return {
            id: `xls_sync_${s.id}`,
            linkedSessionId: s.id,
            teacher: teacherName,
            date: s.date,
            month: MONTH_NAMES[monthIdx] || 'Desember',
            time: `${s.start} - ${s.end}`,
            classType: s.title ? `${classTypeLabel} (${s.title})` : classTypeLabel,
            branch: s.branch || 'Cibubur Pilates',
            clientName: clientStr,
            isCalendarSynced: true
          };
        });

      return [...customRows, ...syncedFromCalendar].sort((a, b) => (a.date + a.time).localeCompare(b.date + b.time));
    }

    function renderTeacherExcelTable() {
      const tbody = document.getElementById('teacherExcelTableBody');
      if (!tbody) return;
      const monthFilter = document.getElementById('excelMonthFilter') ? document.getElementById('excelMonthFilter').value : 'ALL';
      let rows = getCombinedTeacherExcelRows(activeExcelTeacher);

      if (monthFilter !== 'ALL') {
        rows = rows.filter(r => (r.date || '').split('-')[1] === monthFilter);
      }

      const summaryEl = document.getElementById('teacherExcelSummaryLabel');
      if (summaryEl) {
        summaryEl.textContent = `Teacher ${activeExcelTeacher} • Menampilkan ${rows.length} baris jadwal internal.`;
      }

      renderTeacherRecapPreview(rows, monthFilter);

      if (!rows.length) {
        tbody.innerHTML = `
          <tr>
            <td colspan="8" style="text-align:center; padding:26px; color:var(--muted);">
              Belum ada baris jadwal untuk <strong>Teacher ${activeExcelTeacher}</strong>. Klik <strong>+ Tambah Baris</strong> di atas untuk mulai mengisi jadwal seperti Excel.
            </td>
          </tr>
        `;
        return;
      }

      tbody.innerHTML = rows.map((row, idx) => `
        <tr style="background:${idx % 2 === 0 ? '#FFFFFF' : '#FAF7F0'};">
          <td style="text-align:center; font-weight:700; color:var(--muted); border-right:1px solid var(--border); padding:6px;">${idx + 1}</td>
          <td style="border-right:1px solid var(--border); padding:5px;">
            <input type="date" class="form-control" style="padding:6px 8px; font-size:0.8rem;" value="${escapeHtmlAttr(row.date)}"
              onchange="updateTeacherExcelCell('${row.id}', 'date', this.value, ${Boolean(row.isCalendarSynced)}, '${row.linkedSessionId || ''}')" />
          </td>
          <td style="border-right:1px solid var(--border); padding:5px;">
            <input type="text" class="form-control" style="padding:6px 8px; font-size:0.8rem; font-weight:600;" value="${escapeHtmlAttr(row.month)}"
              placeholder="Bulan"
              onchange="updateTeacherExcelCell('${row.id}', 'month', this.value, ${Boolean(row.isCalendarSynced)}, '${row.linkedSessionId || ''}')" />
          </td>
          <td style="border-right:1px solid var(--border); padding:5px;">
            <input type="text" class="form-control" style="padding:6px 8px; font-size:0.8rem;" value="${escapeHtmlAttr(row.time)}"
              placeholder="09:00 - 10:00"
              onchange="updateTeacherExcelCell('${row.id}', 'time', this.value, ${Boolean(row.isCalendarSynced)}, '${row.linkedSessionId || ''}')" />
          </td>
          <td style="border-right:1px solid var(--border); padding:5px;">
            <input type="text" list="excelClassTypeOptions" class="form-control" style="padding:6px 8px; font-size:0.8rem;" value="${escapeHtmlAttr(row.classType)}"
              placeholder="Private / Reformer / Mat"
              onchange="updateTeacherExcelCell('${row.id}', 'classType', this.value, ${Boolean(row.isCalendarSynced)}, '${row.linkedSessionId || ''}')" />
          </td>
          <td style="border-right:1px solid var(--border); padding:5px;">
            <select class="form-control" style="padding:6px 8px; font-size:0.8rem;"
              onchange="updateTeacherExcelCell('${row.id}', 'branch', this.value, ${Boolean(row.isCalendarSynced)}, '${row.linkedSessionId || ''}')">
              <option value="Cibubur Pilates" ${row.branch === 'Cibubur Pilates' ? 'selected' : ''}>Cibubur Pilates</option>
              <option value="Pulse Pilates Jakarta" ${row.branch === 'Pulse Pilates Jakarta' ? 'selected' : ''}>Pulse Pilates Jakarta</option>
            </select>
          </td>
          <td style="border-right:1px solid var(--border); padding:5px;">
            <input type="text" class="form-control" style="padding:6px 8px; font-size:0.8rem; font-weight:600;" value="${escapeHtmlAttr(row.clientName)}"
              placeholder="Ketik nama klien..."
              onchange="updateTeacherExcelCell('${row.id}', 'clientName', this.value, ${Boolean(row.isCalendarSynced)}, '${row.linkedSessionId || ''}')" />
          </td>
          <td style="text-align:center; padding:5px;">
            <button type="button" class="btn btn-sm btn-danger" style="padding:4px 8px;" onclick="deleteTeacherExcelRow('${row.id}', ${Boolean(row.isCalendarSynced)}, '${row.linkedSessionId || ''}')">🗑️</button>
          </td>
        </tr>
      `).join('') + `
        <datalist id="excelClassTypeOptions">
          <option value="Private 1-on-1"></option>
          <option value="Reformer Group"></option>
          <option value="Mat & Core"></option>
          <option value="Prenatal / Rehab"></option>
          <option value="Duet Private"></option>
        </datalist>
      `;
    }

    function addNewTeacherExcelRow() {
      if (!Array.isArray(state.teacherExcelRows)) state.teacherExcelRows = [];
      const defaultDate = state.selectedDate || '2026-12-17';
      const monthIdx = Number(defaultDate.split('-')[1]) - 1;
      state.teacherExcelRows.push({
        id: `xls_${Date.now()}_${Math.floor(Math.random() * 1000)}`,
        teacher: activeExcelTeacher,
        date: defaultDate,
        month: MONTH_NAMES[monthIdx] || 'Desember',
        time: '09:00 - 10:00',
        classType: 'Private 1-on-1',
        branch: 'Cibubur Pilates',
        clientName: ''
      });
      saveStateToStorage();
      renderTeacherExcelTable();
      showToast(`➕ Baris baru ditambahkan untuk Teacher ${activeExcelTeacher}.`);
    }

    function updateTeacherExcelCell(rowId, field, value, isSynced, linkedSessionId) {
      if (!Array.isArray(state.teacherExcelRows)) state.teacherExcelRows = [];
      let target = state.teacherExcelRows.find(r => r.id === rowId);

      if (!target && isSynced) {
        const syncedRow = getCombinedTeacherExcelRows(activeExcelTeacher).find(r => r.id === rowId);
        if (syncedRow) {
          target = {
            id: `xls_${Date.now()}`,
            linkedSessionId: linkedSessionId || syncedRow.linkedSessionId,
            teacher: activeExcelTeacher,
            date: syncedRow.date,
            month: syncedRow.month,
            time: syncedRow.time,
            classType: syncedRow.classType,
            branch: syncedRow.branch,
            clientName: syncedRow.clientName
          };
          state.teacherExcelRows.push(target);
        }
      }

      if (!target) return;
      target[field] = value;

      if (field === 'date' && value) {
        const mIdx = Number(value.split('-')[1]) - 1;
        if (MONTH_NAMES[mIdx]) target.month = MONTH_NAMES[mIdx];
      }

      saveStateToStorage();
      if (field === 'date') {
        renderTeacherExcelTable();
      } else {
        const monthFilter = document.getElementById('excelMonthFilter') ? document.getElementById('excelMonthFilter').value : 'ALL';
        let rows = getCombinedTeacherExcelRows(activeExcelTeacher);
        if (monthFilter !== 'ALL') {
          rows = rows.filter(r => (r.date || '').split('-')[1] === monthFilter);
        }
        renderTeacherRecapPreview(rows, monthFilter);
      }
    }

    function renderTeacherRecapPreview(rows, monthFilter) {
      const printArea = document.getElementById('printableTeacherScheduleArea');
      if (!printArea) return;

      const monthLabel = monthFilter === 'ALL'
        ? 'Semua Bulan'
        : (MONTH_NAMES[Number(monthFilter) - 1] || monthFilter);

      const branchConfigs = [
        { branchName: 'Pulse Pilates Jakarta', pageLabel: 'Halaman 1 • Pulse Pilates Jakarta', accentColor: '#161614' },
        { branchName: 'Cibubur Pilates', pageLabel: 'Halaman 2 • Cibubur Pilates', accentColor: '#3F5747' }
      ];

      let totalAllSessions = 0;

      const branchPagesHtml = branchConfigs.map((cfg, bIdx) => {
        let branchSessionCount = 0;
        const teachersTablesHtml = OFFICIAL_TEACHERS.map(t => {
          let tRows = getCombinedTeacherExcelRows(t.name).filter(r => r.branch === cfg.branchName);
          if (monthFilter !== 'ALL') {
            tRows = tRows.filter(r => (r.date || '').split('-')[1] === monthFilter);
          }
          branchSessionCount += tRows.length;
          totalAllSessions += tRows.length;

          const bodyRowsHtml = tRows.length
            ? tRows.map((r, i) => `
                <tr>
                  <td style="border:1px solid #D6CCB2; padding:5px; text-align:center;">${i + 1}</td>
                  <td style="border:1px solid #D6CCB2; padding:5px;">${formatDateIndo(r.date)}</td>
                  <td style="border:1px solid #D6CCB2; padding:5px;">${r.month || monthLabel}</td>
                  <td style="border:1px solid #D6CCB2; padding:5px;">${r.time || '-'}</td>
                  <td style="border:1px solid #D6CCB2; padding:5px;">${r.classType || '-'}</td>
                  <td style="border:1px solid #D6CCB2; padding:5px; font-weight:700;">${r.clientName || '-'}</td>
                </tr>
              `).join('')
            : `<tr><td colspan="6" style="border:1px solid #D6CCB2; padding:8px; text-align:center; color:#666B67;">Belum ada jadwal untuk Teacher ${t.name} di ${cfg.branchName}.</td></tr>`;

          return `
            <div style="margin-bottom:10px;">
              <div style="display:flex; justify-content:space-between; align-items:center; background:#FAF7F0; border:1px solid #D6CCB2; border-left:4px solid #D4AF37; padding:5px 10px; border-radius:6px 6px 0 0;">
                <strong style="font-size:12.5px; color:#131312;">👩‍🏫 Teacher ${t.name}</strong>
                <span style="font-size:11px; font-weight:700; color:#3F5747;">${tRows.length} Sesi</span>
              </div>
              <table style="width:100%; border-collapse:collapse; font-size:11px;">
                <thead>
                  <tr style="background:#161614; color:#F2D377;">
                    <th style="border:1px solid #161614; padding:5px; width:34px; background:#161614; color:#F2D377;">No</th>
                    <th style="border:1px solid #161614; padding:5px; background:#161614; color:#F2D377;">Tanggal</th>
                    <th style="border:1px solid #161614; padding:5px; background:#161614; color:#F2D377;">Bulan</th>
                    <th style="border:1px solid #161614; padding:5px; background:#161614; color:#F2D377;">Jam Kelas</th>
                    <th style="border:1px solid #161614; padding:5px; background:#161614; color:#F2D377;">Jenis Kelas</th>
                    <th style="border:1px solid #161614; padding:5px; background:#161614; color:#F2D377;">Nama Klien</th>
                  </tr>
                </thead>
                <tbody>${bodyRowsHtml}</tbody>
              </table>
            </div>
          `;
        }).join('');

        return `
          <div style="border:1.5px solid #D6CCB2; border-radius:12px; padding:12px; margin-bottom:${bIdx === 0 ? '16px' : '0'}; background:#FFFFFF;">
            <div style="display:flex; justify-content:space-between; align-items:center; background:${cfg.accentColor}; color:#F2D377; padding:8px 12px; border-radius:8px; margin-bottom:10px; flex-wrap:wrap; gap:6px;">
              <strong style="font-size:13px;">📍 ${cfg.pageLabel} — Semua Teacher (Mila, Niken, Bunga & Safi)</strong>
              <span style="font-size:11px; font-weight:700; background:rgba(255,255,255,0.14); padding:2px 9px; border-radius:999px; color:#FFFFFF;">${branchSessionCount} Sesi</span>
            </div>
            ${teachersTablesHtml}
          </div>
        `;
      }).join('');

      printArea.innerHTML = `
        <div style="font-family:'Outfit',sans-serif; color:#1D211E;">
          <div style="display:flex; justify-content:space-between; align-items:center; border-bottom:2px solid #161614; padding-bottom:10px; margin-bottom:12px;">
            <div>
              <div style="font-size:11px; font-weight:800; letter-spacing:1px; color:#9E7B1C; text-transform:uppercase;">${state.settings.studioName}</div>
              <h2 style="font-size:18px; margin:3px 0;">Rekapan Jadwal Semua Teacher per Cabang Studio</h2>
              <div style="font-size:12px; color:#666B67;">Periode: <strong>${monthLabel}</strong> • Total Seluruh Sesi: <strong>${totalAllSessions}</strong> • <strong>Hal. 1: Pulse Pilates Jakarta</strong> | <strong>Hal. 2: Cibubur Pilates</strong></div>
            </div>
            <div style="text-align:right; font-size:11px; color:#666B67;">
              Tanggal Cetak:<br/><strong>${new Date().toLocaleDateString('id-ID', { day: '2-digit', month: 'long', year: 'numeric' })}</strong>
            </div>
          </div>
          ${branchPagesHtml}
        </div>
      `;
    }

    function deleteTeacherExcelRow(rowId, isSynced, linkedSessionId) {
      if (isSynced && linkedSessionId) {
        state.sessions = state.sessions.filter(s => s.id !== linkedSessionId);
      }
      state.teacherExcelRows = (state.teacherExcelRows || []).filter(r => r.id !== rowId);
      saveStateToStorage();
      renderTeacherExcelTable();
      renderAll();
      showToast('🗑️ Baris jadwal internal dihapus.');
    }

    function exportTeacherExcelCSV() {
      const rows = getCombinedTeacherExcelRows(activeExcelTeacher);
      const headers = ['No', 'Teacher', 'Tanggal', 'Bulan', 'Jam Kelas', 'Jenis Kelas', 'Cabang Studio', 'Nama Klien'];
      const csvLines = [
        headers.join(','),
        ...rows.map((r, i) => [
          i + 1,
          `"${activeExcelTeacher}"`,
          `"${r.date || ''}"`,
          `"${r.month || ''}"`,
          `"${(r.time || '').replace(/"/g, '""')}"`,
          `"${(r.classType || '').replace(/"/g, '""')}"`,
          `"${(r.branch || '').replace(/"/g, '""')}"`,
          `"${(r.clientName || '').replace(/"/g, '""')}"`
        ].join(','))
      ];
      const blob = new Blob(['\uFEFF' + csvLines.join('\n')], { type: 'text/csv;charset=utf-8;' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `Jadwal-Teacher-${activeExcelTeacher}.csv`;
      a.click();
      URL.revokeObjectURL(url);
      showToast(`⬇️ File Excel (.CSV) Jadwal Teacher ${activeExcelTeacher} diunduh.`);
    }

    function exportTeacherSchedulePDF() {
      const monthFilter = document.getElementById('excelMonthFilter') ? document.getElementById('excelMonthFilter').value : 'ALL';
      const monthLabel = monthFilter === 'ALL'
        ? 'Semua Bulan'
        : (MONTH_NAMES[Number(monthFilter) - 1] || monthFilter);

      const branchPages = [
        { branchName: 'Pulse Pilates Jakarta', headerFill: [22, 22, 20] },
        { branchName: 'Cibubur Pilates', headerFill: [43, 61, 49] }
      ];

      renderTeacherRecapPreview([], monthFilter);
      const filename = `Rekapan-Jadwal-Pulse-dan-Cibubur-Pilates-${monthLabel.replace(/\s+/g, '-')}.pdf`;

      try {
        const jspdfLib = window.jspdf;
        if (jspdfLib && jspdfLib.jsPDF) {
          const doc = new jspdfLib.jsPDF({ orientation: 'landscape', unit: 'mm', format: 'a4' });
          const printDate = new Date().toLocaleDateString('id-ID', { day: '2-digit', month: 'long', year: 'numeric' });

          branchPages.forEach((branchCfg, pageIdx) => {
            if (pageIdx > 0) doc.addPage();

            const branchTeachers = OFFICIAL_TEACHERS.map(t => {
              let tRows = getCombinedTeacherExcelRows(t.name).filter(r => r.branch === branchCfg.branchName);
              if (monthFilter !== 'ALL') {
                tRows = tRows.filter(r => (r.date || '').split('-')[1] === monthFilter);
              }
              return { name: t.name, rows: tRows };
            });

            const totalBranchSessions = branchTeachers.reduce((sum, item) => sum + item.rows.length, 0);

            doc.setFillColor(...branchCfg.headerFill);
            doc.rect(10, 8, 277, 15, 'F');

            doc.setTextColor(212, 175, 55);
            doc.setFontSize(7.8);
            doc.setFont('helvetica', 'bold');
            doc.text(`${String(state.settings.studioName || 'PULSE & CIBUBUR PILATES').toUpperCase()} — HALAMAN ${pageIdx + 1} DARI ${branchPages.length}`, 14, 13);

            doc.setTextColor(255, 255, 255);
            doc.setFontSize(11.5);
            doc.text(`${branchCfg.branchName.toUpperCase()} — Jadwal Semua Teacher (Mila, Niken, Bunga & Safi)`, 14, 19.5);

            doc.setTextColor(242, 211, 119);
            doc.setFontSize(7.8);
            doc.setFont('helvetica', 'normal');
            doc.text(
              `Periode: ${monthLabel}  |  Total Cabang: ${totalBranchSessions} Sesi  |  Cetak: ${printDate}`,
              283,
              19.5,
              { align: 'right' }
            );

            const gridPositions = [
              { x: 10, y: 26, w: 136 },
              { x: 151, y: 26, w: 136 },
              { x: 10, y: 116, w: 136 },
              { x: 151, y: 116, w: 136 }
            ];

            branchTeachers.forEach((tData, tIdx) => {
              const pos = gridPositions[tIdx];
              const maxRowsPerBox = 11;
              const visibleRows = tData.rows.slice(0, maxRowsPerBox);
              const hiddenCount = Math.max(0, tData.rows.length - maxRowsPerBox);

              doc.setFillColor(250, 247, 240);
              doc.setDrawColor(212, 175, 55);
              doc.rect(pos.x, pos.y, pos.w, 6.5, 'FD');

              doc.setTextColor(22, 22, 20);
              doc.setFontSize(8.8);
              doc.setFont('helvetica', 'bold');
              doc.text(`TEACHER ${tData.name.toUpperCase()} (${tData.rows.length} Sesi)`, pos.x + 3, pos.y + 4.4);

              if (hiddenCount > 0) {
                doc.setFontSize(6.8);
                doc.setTextColor(158, 123, 28);
                doc.text(`+${hiddenCount} lainnya`, pos.x + pos.w - 3, pos.y + 4.4, { align: 'right' });
              }

              const tableBody = visibleRows.length
                ? visibleRows.map((r, i) => [
                    String(i + 1),
                    formatDateIndo(r.date),
                    r.time || '-',
                    r.classType || '-',
                    r.clientName || '-'
                  ])
                : [['-', '-', '-', `Belum ada jadwal di ${branchCfg.branchName}`, '-']];

              if (typeof doc.autoTable === 'function') {
                doc.autoTable({
                  startY: pos.y + 7.2,
                  margin: { left: pos.x, right: 297 - (pos.x + pos.w), bottom: 5 },
                  tableWidth: pos.w,
                  head: [['No', 'Tanggal / Bulan', 'Jam', 'Jenis Kelas', 'Nama Klien']],
                  body: tableBody,
                  theme: 'grid',
                  pageBreak: 'avoid',
                  styles: {
                    font: 'helvetica',
                    fontSize: 6.8,
                    cellPadding: 1.4,
                    overflow: 'ellipsize',
                    textColor: [29, 33, 30],
                    lineColor: [214, 204, 178],
                    lineWidth: 0.2
                  },
                  headStyles: {
                    fillColor: branchCfg.headerFill,
                    textColor: [242, 211, 119],
                    fontStyle: 'bold',
                    fontSize: 7,
                    cellPadding: 1.6
                  },
                  alternateRowStyles: {
                    fillColor: [250, 247, 240]
                  },
                  columnStyles: {
                    0: { halign: 'center', cellWidth: 8 },
                    1: { cellWidth: 32 },
                    2: { cellWidth: 20 },
                    3: { cellWidth: 42 },
                    4: { fontStyle: 'bold' }
                  }
                });
              }
            });
          });

          doc.save(filename);
          showToast(`📄 PDF terpisah berhasil diunduh (Hal. 1: Pulse Pilates Jakarta, Hal. 2: Cibubur Pilates)!`);
          return;
        }
      } catch (err) {
        console.error('PDF generation error:', err);
      }

      const prevTitle = document.title;
      document.title = filename.replace('.pdf', '');
      window.print();
      setTimeout(() => { document.title = prevTitle; }, 500);
    }

    function shareTeacherExcelToGroupWA() {
      const targetPhone = '628118281718';
      const monthFilter = document.getElementById('excelMonthFilter') ? document.getElementById('excelMonthFilter').value : 'ALL';
      let rows = getCombinedTeacherExcelRows(activeExcelTeacher);

      if (monthFilter !== 'ALL') {
        rows = rows.filter(r => (r.date || '').split('-')[1] === monthFilter);
      }

      const monthLabel = monthFilter === 'ALL'
        ? 'Semua Bulan'
        : (MONTH_NAMES[Number(monthFilter) - 1] || monthFilter);

      const lines = rows.length
        ? rows.map((r, i) => {
            const clientInfo = r.clientName ? ` • Klien: *${r.clientName}*` : '';
            return `${i + 1}. *${formatDateIndo(r.date)}* (${r.month || monthLabel})\n   ⏰ ${r.time || '-'} | ${r.classType || '-'} | ${r.branch || '-'}${clientInfo}`;
          }).join('\n')
        : 'Belum ada jadwal tercatat untuk periode ini.';

      const msg = encodeURIComponent(
        `*JADWAL INTERNAL TEACHER ${activeExcelTeacher.toUpperCase()}*\n` +
        `Studio: *${state.settings.studioName}*\n` +
        `Periode: *${monthLabel}*\n` +
        `--------------------------------\n` +
        `${lines}`
      );
      window.open(`https://wa.me/${targetPhone}?text=${msg}`, '_blank', 'noopener');
    }

    function submitQuickContactWA(e) {
      e.preventDefault();
      const name = document.getElementById('contactName').value.trim();
      const branch = document.getElementById('contactBranch').value;
      const msgText = document.getElementById('contactMsg').value.trim();
      const phone = branch === 'Cibubur Pilates' ? state.settings.waCibubur : state.settings.waJakarta;
      const fullMsg = encodeURIComponent(`Halo Admin *${branch}*,\nSaya *${name}*:\n\n${msgText}`);
      window.open(`https://wa.me/${normalizePhoneWA(phone)}?text=${fullMsg}`, '_blank');
    }

    function submitCollabProposal(e) {
      e.preventDefault();
      const pic = document.getElementById('collabPic').value.trim();
      const brand = document.getElementById('collabBrand').value.trim();
      const type = document.getElementById('collabType').value;
      const branch = document.getElementById('collabBranch').value;
      const date = document.getElementById('collabDate').value;
      const pax = document.getElementById('collabPax').value;
      const notes = document.getElementById('collabNotes').value.trim();

      const text = encodeURIComponent(
        `*PENGAJUAN KERJA SAMA — ${state.settings.studioName.toUpperCase()}*\n` +
        `PIC: *${pic}* (${brand})\n` +
        `Skema: *${type}*\n` +
        `Cabang: *${branch}*\n` +
        `Estimasi Tanggal: ${date} (${pax} peserta)\n` +
        `Konsep: ${notes}`
      );
      window.open(`https://wa.me/${normalizePhoneWA(state.settings.waCibubur)}?text=${text}`, '_blank');
    }

    function sendCollabEmail() {
      const pic = document.getElementById('collabPic').value.trim() || 'Calon Mitra';
      const brand = document.getElementById('collabBrand').value.trim() || 'Partner';
      const subject = encodeURIComponent(`Proposal Kerja Sama — ${brand} x ${state.settings.studioName}`);
      window.location.href = `mailto:${state.settings.studioEmail}?subject=${subject}&body=Halo%20Tim%20${encodeURIComponent(state.settings.studioName)},%0A%0ASaya%20${encodeURIComponent(pic)}%20dari%20${encodeURIComponent(brand)}%20ingin%20mengajukan%20kerja%20sama.`;
    }

    // ==================== BACKUP & HELPERS ====================
    function openBackupModal() {
      if (!state.isAdmin) return;
      openModal('backupModal');
    }

    function exportBackupJSON() {
      const blob = new Blob([JSON.stringify(state, null, 2)], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `pulse-pilates-backup-${state.selectedDate}.json`;
      a.click();
      URL.revokeObjectURL(url);
      showToast('⬇️ File backup JSON berhasil diunduh.');
    }

    function importBackupJSON(e) {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (ev) => {
        try {
          const imported = JSON.parse(ev.target.result);
          state = { ...state, ...imported };
          saveStateToStorage();
          applySettingsUI();
          renderAll();
          if (state.activePage === 'teachers') renderTeachersPage();
          if (state.activePage === 'gallery') renderGalleryPage();
          closeModal('backupModal');
          showToast('⬆️ Data & foto berhasil dipulihkan dan dikunci dari JSON.');
        } catch (err) {
          showToast('❌ Format file JSON tidak valid.');
        }
      };
      reader.readAsText(file);
    }

    function resetToDefaultSeed() {
      localStorage.removeItem(STORAGE_KEY);
      if (window.indexedDB) {
        indexedDB.deleteDatabase(MEDIA_DB_NAME);
      }
      location.reload();
    }

    function openModal(id) {
      document.getElementById(id).classList.add('open');
    }

    function closeModal(id) {
      document.getElementById(id).classList.remove('open');
    }

    function formatDateISO(d) {
      return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}-${String(d.getDate()).padStart(2, '0')}`;
    }

    function formatDateIndo(dateStr) {
      if (!dateStr) return '-';
      const [y, m, d] = dateStr.split('-').map(Number);
      const dt = new Date(y, m - 1, d);
      return `${DAY_NAMES[dt.getDay()]}, ${d} ${MONTH_NAMES[m - 1]} ${y}`;
    }

    function formatRupiah(num) {
      return 'Rp ' + Number(num || 0).toLocaleString('id-ID');
    }

    function normalizePhoneWA(raw) {
      let clean = String(raw || '').replace(/\D/g, '');
      if (clean.startsWith('0')) clean = '62' + clean.slice(1);
      return clean || '6281200001111';
    }

    function showToast(msg) {
      const t = document.getElementById('toast');
      t.textContent = msg;
      t.classList.add('show');
      clearTimeout(window.__toastTimer);
      window.__toastTimer = setTimeout(() => t.classList.remove('show'), 3200);
    }

    window.onload = initApp;
  </script>
</body>
</html>
