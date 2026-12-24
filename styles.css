/* ==========================================================================
   RECTIFICADORA RENACER (JOB 8:7) — SISTEMA INTEGRAL DE PRODUCCIÓN Y CONTROL
   styles.css — Identidad Visual Industrial Premium (Azul Motor #182254 + Oro #F5DF00)
   ========================================================================== */

:root {
  /* Paleta Oficial Rectificadora Renacer */
  --renacer-navy:       #182254;
  --renacer-navy-dark:  #0f1638;
  --renacer-navy-light: #24347a;
  --renacer-gold:       #f5df00;
  --renacer-gold-warm:  #eab308;
  --renacer-gold-soft:  rgba(245, 223, 0, 0.16);

  /* Tema Claro (Por defecto en escritorio / recepción) */
  --bg-main:            #f1f5f9;
  --bg-elevated:        #ffffff;
  --bg-card:            #ffffff;
  --bg-subtle:          #f8fafc;
  --bg-input:           #f8fafc;
  --text-main:          #0f172a;
  --text-secondary:     #334155;
  --text-muted:         #64748b;
  --border-color:       #cbd5e1;
  --border-subtle:      #e2e8f0;
  --gold-readable:      #92400e;
  --gold-readable-bg:   rgba(217, 119, 6, 0.12);
  --gold-readable-bdr:  rgba(217, 119, 6, 0.42);

  /* Estados Semánticos */
  --status-diag:        #6366f1;
  --status-wait:        #d97706;
  --status-exec:        #0284c7;
  --status-qc:          #8b5cf6;
  --status-done:        #16a34a;
  --status-danger:      #dc2626;

  /* Sombras y Radios */
  --shadow-sm:          0 2px 6px rgba(15, 23, 42, 0.06);
  --shadow-md:          0 8px 24px rgba(15, 23, 42, 0.10);
  --shadow-lg:          0 16px 40px rgba(15, 23, 42, 0.18);
  --radius-sm:          10px;
  --radius-md:          16px;
  --radius-lg:          22px;
}

[data-theme="dark"] {
  --bg-main:            #0b1120;
  --bg-elevated:        #131c31;
  --bg-card:            #162038;
  --bg-subtle:          #1e293b;
  --bg-input:           #0f172a;
  --text-main:          #f8fafc;
  --text-secondary:     #e2e8f0;
  --text-muted:         #94a3b8;
  --border-color:       #2dd4bf22;
  --border-subtle:      #263554;
  --gold-readable:      #f5df00;
  --gold-readable-bg:   rgba(245, 223, 0, 0.15);
  --gold-readable-bdr:  rgba(245, 223, 0, 0.45);
  --shadow-sm:          0 2px 8px rgba(0, 0, 0, 0.45);
  --shadow-md:          0 10px 28px rgba(0, 0, 0, 0.55);
  --shadow-lg:          0 20px 48px rgba(0, 0, 0, 0.75);
}

*, *::before, *::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

html, body {
  width: 100%;
  max-width: 100vw;
  overflow-x: hidden;
  position: relative;
  -webkit-text-size-adjust: 100%;
  text-size-adjust: 100%;
}

.app-shell {
  width: 100%;
  max-width: 100vw;
  overflow-x: hidden;
  position: relative;
}

.hidden,
#login-view.hidden,
#workspace.hidden,
.renacer-workspace-layout.hidden,
.unlock-screen.hidden {
  display: none !important;
}

body {
  font-family: 'Inter', system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  background-color: var(--bg-main);
  color: var(--text-main);
  min-height: 100dvh;
  -webkit-font-smoothing: antialiased;
  transition: background-color 0.2s ease, color 0.2s ease;
}

/* ==========================================================================
   PANTALLA DE LOGIN — RECTIFICADORA RENACER (JOB 8:7)
   ========================================================================== */
.unlock-screen {
  position: relative;
  min-height: 100dvh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 28px 18px 40px;
  background: radial-gradient(circle at 20% 15%, #253682 0%, #162052 45%, #0a0f29 100%);
  color: #ffffff;
  overflow-x: hidden;
}

.login-bg-decor {
  position: absolute;
  inset: 0;
  pointer-events: none;
  overflow: hidden;
  z-index: 0;
}

.login-bg-circle {
  position: absolute;
  border-radius: 50%;
  filter: blur(50px);
}

.login-bg-circle--1 {
  width: 420px;
  height: 420px;
  background: rgba(245, 223, 0, 0.14);
  top: -120px;
  right: -100px;
}

.login-bg-circle--2 {
  width: 360px;
  height: 360px;
  background: rgba(56, 189, 248, 0.12);
  bottom: -100px;
  left: -100px;
}

.login-card-clean {
  position: relative;
  z-index: 1;
  width: 100%;
  max-width: 440px;
  background: rgba(15, 22, 56, 0.88);
  border: 1.5px solid rgba(245, 223, 0, 0.35);
  border-radius: 26px;
  padding: 34px 28px;
  backdrop-filter: blur(20px);
  box-shadow: 0 24px 60px rgba(0, 0, 0, 0.75);
  display: flex;
  flex-direction: column;
  gap: 18px;
  animation: modalFadeIn 0.25s ease-out;
}

.login-clean-header {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}

.login-clean-title {
  font-size: 24px;
  font-weight: 900;
  letter-spacing: -0.5px;
  color: #ffffff;
  margin-top: 10px;
  text-shadow: 0 2px 10px rgba(0, 0, 0, 0.4);
}

.login-clean-sub {
  font-size: 12px;
  color: #94a3b8;
  font-weight: 700;
  margin-top: 2px;
  text-transform: uppercase;
  letter-spacing: 0.8px;
}

.login-clean-form {
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.login-input-wrap {
  position: relative;
  width: 100%;
}

.login-input-wrap input {
  width: 100%;
  padding: 12px 14px;
  border-radius: 12px;
  border: 1.5px solid rgba(255, 255, 255, 0.22);
  background: rgba(15, 23, 42, 0.9);
  color: #ffffff;
  font-size: 15px;
  font-weight: 600;
  outline: none;
  transition: all 0.16s ease;
}

.login-input-wrap input:focus {
  border-color: var(--renacer-gold);
  box-shadow: 0 0 0 3px rgba(245, 223, 0, 0.2);
}

.btn-clean-link {
  background: none;
  border: none;
  color: var(--renacer-gold);
  font-size: 12px;
  font-weight: 800;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 2px 4px;
}

.btn-clean-link:hover {
  text-decoration: underline;
}

.login-resume-banner {
  background: rgba(245, 223, 0, 0.12);
  border: 1px solid rgba(245, 223, 0, 0.4);
  border-radius: 12px;
  padding: 10px 14px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 10px;
}

.login-container {
  position: relative;
  z-index: 1;
  width: 100%;
  max-width: 920px;
  display: grid;
  grid-template-columns: 1fr 1.15fr;
  gap: 28px;
  align-items: center;
  background: rgba(15, 22, 56, 0.78);
  border: 1px solid rgba(245, 223, 0, 0.28);
  border-radius: 26px;
  padding: 32px;
  backdrop-filter: blur(16px);
  box-shadow: 0 24px 60px rgba(0, 0, 0, 0.65);
}

@media (max-width: 820px) {
  .login-container {
    grid-template-columns: 1fr;
    padding: 22px 18px;
  }
}

.login-brand-col {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}

.login-logo-wrapper {
  position: relative;
  margin-bottom: 16px;
}

.login-logo {
  width: 148px;
  height: 148px;
  object-fit: cover;
  border-radius: 50%;
  border: 4px solid var(--renacer-gold);
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.6), 0 0 0 8px rgba(245, 223, 0, 0.15);
  background: var(--renacer-navy);
}

.login-biblical-badge {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  background: var(--renacer-gold);
  color: #0f1638;
  font-weight: 900;
  font-size: 11px;
  letter-spacing: 1.8px;
  padding: 4px 12px;
  border-radius: 999px;
  margin-top: -14px;
  position: relative;
  z-index: 2;
  box-shadow: 0 4px 12px rgba(0,0,0,0.4);
}

.login-brand-sub {
  font-size: 11px;
  font-weight: 800;
  letter-spacing: 2.5px;
  color: var(--renacer-gold);
  text-transform: uppercase;
  margin-top: 12px;
}

.login-brand-name {
  font-size: 32px;
  font-weight: 900;
  letter-spacing: -0.5px;
  line-height: 1.05;
  color: #ffffff;
  margin-top: 4px;
  text-shadow: 0 2px 12px rgba(0,0,0,0.4);
}

.login-brand-tag {
  font-size: 13px;
  color: #cbd5e1;
  margin-top: 6px;
  max-width: 320px;
  line-height: 1.4;
}

/* Acceso rápido de perfiles para la demostración / taller */
.quick-profiles-box {
  margin-top: 18px;
  width: 100%;
  text-align: left;
}

.quick-profiles-title {
  font-size: 11px;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 1.2px;
  color: var(--renacer-gold);
  margin-bottom: 10px;
  display: flex;
  align-items: center;
  gap: 6px;
}

.quick-profiles-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 8px;
}

@media (max-width: 480px) {
  .quick-profiles-grid {
    grid-template-columns: 1fr;
  }
}

.profile-quick-card {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 12px;
  border-radius: 12px;
  background: rgba(255, 255, 255, 0.07);
  border: 1px solid rgba(255, 255, 255, 0.14);
  color: #ffffff;
  cursor: pointer;
  text-align: left;
  transition: all 0.18s ease;
}

.profile-quick-card:hover {
  background: rgba(245, 223, 0, 0.16);
  border-color: var(--renacer-gold);
  transform: translateY(-2px);
}

.profile-quick-icon {
  width: 36px;
  height: 36px;
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 16px;
  flex-shrink: 0;
}

.profile-quick-info strong {
  display: block;
  font-size: 13px;
  font-weight: 800;
  color: #fff;
}

.profile-quick-info span {
  display: block;
  font-size: 11px;
  color: #cbd5e1;
}

.unlock-form {
  display: flex;
  flex-direction: column;
  gap: 12px;
  background: rgba(255, 255, 255, 0.04);
  padding: 22px;
  border-radius: 18px;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.unlock-form label {
  font-size: 12px;
  font-weight: 700;
  color: #e2e8f0;
  text-transform: uppercase;
  letter-spacing: 0.6px;
}

.unlock-form input,
.unlock-form select {
  width: 100%;
  padding: 12px 14px;
  border-radius: 12px;
  border: 1px solid rgba(255, 255, 255, 0.22);
  background: rgba(15, 23, 42, 0.85);
  color: #ffffff;
  font-size: 15px;
  font-weight: 600;
  outline: none;
}

.unlock-form input:focus,
.unlock-form select:focus {
  border-color: var(--renacer-gold);
  box-shadow: 0 0 0 3px rgba(245, 223, 0, 0.25);
}

.login-submit-btn {
  margin-top: 6px;
  padding: 14px;
  border-radius: 12px;
  border: none;
  background: linear-gradient(135deg, #f5df00 0%, #eab308 100%);
  color: #0f1638;
  font-weight: 900;
  font-size: 15px;
  text-transform: uppercase;
  letter-spacing: 0.8px;
  cursor: pointer;
  box-shadow: 0 6px 20px rgba(245, 223, 0, 0.35);
  transition: transform 0.15s ease, box-shadow 0.15s ease;
}

.login-submit-btn:hover {
  transform: translateY(-1px);
  box-shadow: 0 10px 26px rgba(245, 223, 0, 0.5);
}

/* ==========================================================================
   HEADER PRINCIPAL STICKY — RECTIFICADORA RENACER
   ========================================================================== */
.renacer-main-header {
  position: sticky;
  top: 0;
  z-index: 100;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 10px 18px;
  background: linear-gradient(90deg, #141d47 0%, #1d2963 60%, #141d47 100%);
  border-bottom: 3px solid var(--renacer-gold);
  color: #ffffff;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
  width: 100%;
  max-width: 100vw;
  box-sizing: border-box;
}

@media (min-width: 861px) {
  .renacer-header-top,
  .renacer-header-actions-row {
    display: contents;
  }
  .renacer-header-brand {
    order: 1;
    flex: 0 0 auto;
  }
  .renacer-header-search {
    order: 2;
    flex: 1 1 auto;
    max-width: 360px;
    min-width: 180px;
    position: relative;
  }
  .renacer-header-buttons {
    order: 3;
    display: flex;
    align-items: center;
    gap: 8px;
  }
  .renacer-header-user-zone {
    order: 4;
    display: flex;
    align-items: center;
    gap: 8px;
  }
}

.renacer-header-brand {
  display: flex;
  align-items: center;
  gap: 12px;
  cursor: pointer;
  text-decoration: none;
  color: inherit;
}

.renacer-brand-logo {
  width: 44px;
  height: 44px;
  border-radius: 50%;
  border: 2px solid var(--renacer-gold);
  object-fit: cover;
  background: #0f1638;
}

.renacer-brand-title {
  font-size: 17px;
  font-weight: 900;
  letter-spacing: 0.4px;
  color: #ffffff;
  display: flex;
  align-items: center;
  gap: 8px;
}

.renacer-brand-title .job-pill {
  font-size: 10px;
  background: var(--renacer-gold);
  color: #0f1638;
  padding: 2px 7px;
  border-radius: 99px;
  font-weight: 900;
  flex-shrink: 0;
  white-space: nowrap;
  letter-spacing: 0.5px;
}

.renacer-brand-sub {
  font-size: 11px;
  color: #cbd5e1;
  font-weight: 500;
}

.renacer-header-search {
  position: relative;
}

.renacer-header-search .search-icon {
  position: absolute;
  left: 12px;
  top: 50%;
  transform: translateY(-50%);
  color: #94a3b8;
  font-size: 12.5px;
  pointer-events: none;
}

.renacer-search-input {
  width: 100%;
  padding: 8px 12px 8px 34px;
  border-radius: 999px;
  border: 1px solid rgba(245, 223, 0, 0.4);
  background: rgba(15, 23, 42, 0.75);
  color: #ffffff;
  font-size: 13px;
  font-weight: 600;
  outline: none;
  box-sizing: border-box;
  transition: all 0.15s ease;
}

.renacer-search-input:focus {
  border-color: var(--renacer-gold);
  background: rgba(15, 23, 42, 0.95);
  box-shadow: 0 0 0 2px rgba(245, 223, 0, 0.25);
}

.renacer-header-controls,
.renacer-header-buttons,
.renacer-header-user-zone {
  display: flex;
  align-items: center;
  gap: 8px;
}

.header-action-btn {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  padding: 8px 14px;
  border-radius: 999px;
  font-size: 12.5px;
  font-weight: 800;
  border: none;
  cursor: pointer;
  transition: all 0.18s ease;
}

.header-action-btn--gold {
  background: var(--renacer-gold);
  color: #0f1638;
  box-shadow: 0 3px 12px rgba(245, 223, 0, 0.35);
}

.header-action-btn--gold:hover {
  background: #fef08a;
  transform: translateY(-1px);
}

.header-action-btn--enrique {
  background: rgba(255, 255, 255, 0.14);
  color: #ffffff;
  border: 1px solid rgba(245, 223, 0, 0.5);
}

.header-action-btn--enrique:hover {
  background: rgba(245, 223, 0, 0.22);
}

.control-btn-circle {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  border: 1px solid rgba(255, 255, 255, 0.18);
  background: rgba(255, 255, 255, 0.08);
  color: #ffffff;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  font-size: 14px;
  position: relative;
  transition: all 0.15s ease;
}

.control-btn-circle:hover {
  background: rgba(245, 223, 0, 0.2);
  border-color: var(--renacer-gold);
}

.bell-badge {
  position: absolute;
  top: -4px;
  right: -4px;
  background: #ef4444;
  color: #ffffff;
  font-size: 10px;
  font-weight: 900;
  min-width: 18px;
  height: 18px;
  border-radius: 99px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0 4px;
  border: 2px solid #141d47;
}

.user-role-pill {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  background: rgba(15, 23, 42, 0.65);
  border: 1px solid rgba(245, 223, 0, 0.45);
  color: #ffffff;
  padding: 6px 12px;
  border-radius: 999px;
  font-size: 12px;
  font-weight: 700;
  cursor: pointer;
}

.user-role-pill .role-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #22c55e;
  box-shadow: 0 0 8px #22c55e;
}

/* ==========================================================================
   BARRA DE NAVEGACIÓN DE FASES Y MÓDULOS
   ========================================================================== */
.renacer-tabs-bar {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 10px 18px;
  background: var(--bg-elevated);
  border-bottom: 1px solid var(--border-subtle);
  overflow-x: auto;
  scrollbar-width: thin;
}

.renacer-tab-btn {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  padding: 9px 14px;
  border-radius: 12px;
  border: 1px solid transparent;
  background: transparent;
  color: var(--text-secondary);
  font-size: 13px;
  font-weight: 700;
  white-space: nowrap;
  cursor: pointer;
  transition: all 0.16s ease;
}

.renacer-tab-btn:hover {
  background: var(--bg-subtle);
  color: var(--text-main);
}

.renacer-tab-btn.active {
  background: var(--renacer-navy);
  color: #ffffff;
  border-color: var(--renacer-gold);
  box-shadow: 0 4px 12px rgba(24, 34, 84, 0.25);
}

[data-theme="dark"] .renacer-tab-btn.active {
  background: linear-gradient(135deg, #24347a 0%, #182254 100%);
  color: var(--renacer-gold);
  border-color: var(--renacer-gold);
}

.tab-count-badge {
  font-size: 11px;
  font-weight: 800;
  padding: 2px 7px;
  border-radius: 999px;
  background: rgba(100, 116, 139, 0.18);
  color: inherit;
}

.renacer-tab-btn.active .tab-count-badge {
  background: var(--renacer-gold);
  color: #0f1638;
}

/* ==========================================================================
   CONTENEDOR PRINCIPAL Y FLUJO VISUAL DE LA FASE 1
   ========================================================================== */
.main-workspace {
  width: 100%;
  max-width: 1440px;
  margin: 0 auto;
  padding: 20px 18px 96px;
  box-sizing: border-box;
  overflow-x: hidden;
}

/* Banner de Flujo de Estados de la Fase 1 */
.phase-stepper-banner {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  gap: 10px;
  margin-bottom: 20px;
}

@media (max-width: 980px) {
  .phase-stepper-banner {
    grid-template-columns: repeat(2, 1fr);
  }
}
@media (max-width: 540px) {
  .phase-stepper-banner {
    grid-template-columns: 1fr;
  }
}

.phase-step-card {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 14px 16px;
  border-radius: 16px;
  background: var(--bg-card);
  border: 2px solid var(--border-subtle);
  cursor: pointer;
  transition: all 0.18s ease;
  box-shadow: var(--shadow-sm);
}

.phase-step-card:hover {
  transform: translateY(-2px);
  box-shadow: var(--shadow-md);
}

.phase-step-card.active-filter {
  border-color: var(--renacer-navy);
  background: linear-gradient(135deg, rgba(24, 34, 84, 0.08), rgba(245, 223, 0, 0.10));
}

[data-theme="dark"] .phase-step-card.active-filter {
  border-color: var(--renacer-gold);
  background: rgba(245, 223, 0, 0.08);
}

.phase-step-left {
  display: flex;
  align-items: center;
  gap: 12px;
}

.phase-step-num {
  width: 38px;
  height: 38px;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 900;
  font-size: 16px;
  flex-shrink: 0;
}

.phase-step-info h4 {
  font-size: 13px;
  font-weight: 800;
  color: var(--text-main);
  line-height: 1.2;
}

.phase-step-info p {
  font-size: 11px;
  color: var(--text-muted);
  margin-top: 2px;
}

.phase-step-count {
  font-size: 22px;
  font-weight: 900;
  color: var(--text-main);
}

/* ==========================================================================
   MODO PRÁCTICO JEFE DE TALLER (SR. ENRIQUE) — BOTONES GIGANTES
   ========================================================================== */
.enrique-hero-box {
  background: linear-gradient(135deg, #182254 0%, #0f1638 100%);
  color: #ffffff;
  border: 2px solid var(--renacer-gold);
  border-radius: 22px;
  padding: 22px 24px;
  margin-bottom: 22px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 16px;
  box-shadow: var(--shadow-md);
}

.enrique-giant-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 18px;
  margin-bottom: 28px;
}

.giant-action-tile {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  justify-content: space-between;
  padding: 24px 22px;
  border-radius: 22px;
  background: var(--bg-card);
  border: 2px solid var(--border-subtle);
  cursor: pointer;
  text-align: left;
  transition: all 0.2s ease;
  box-shadow: var(--shadow-md);
  min-height: 165px;
  position: relative;
  overflow: hidden;
}

.giant-action-tile:hover {
  transform: translateY(-4px);
  border-color: var(--renacer-gold-warm);
  box-shadow: var(--shadow-lg);
}

.giant-tile-icon {
  width: 60px;
  height: 60px;
  border-radius: 18px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 28px;
  margin-bottom: 14px;
}

.giant-tile-title {
  font-size: 20px;
  font-weight: 900;
  color: var(--text-main);
  line-height: 1.2;
  margin-bottom: 6px;
}

.giant-tile-desc {
  font-size: 13.5px;
  color: var(--text-muted);
  line-height: 1.4;
}

.giant-tile-badge {
  position: absolute;
  top: 18px;
  right: 18px;
  font-size: 15px;
  font-weight: 900;
  padding: 6px 14px;
  border-radius: 999px;
}

/* ==========================================================================
   TARJETAS DE ORDEN ESTILO TELEGRAM (FOTO ARRIBA + DATOS ABAJO)
   ========================================================================== */
.orders-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(355px, 1fr));
  gap: 20px;
}

@media (max-width: 420px) {
  .orders-grid {
    grid-template-columns: 1fr;
  }
}

.renacer-order-card {
  background: var(--bg-card);
  border: 1.5px solid var(--border-subtle);
  border-radius: 20px;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  box-shadow: var(--shadow-sm);
  transition: transform 0.18s ease, box-shadow 0.18s ease, border-color 0.18s ease;
}

.renacer-order-card:hover {
  transform: translateY(-3px);
  box-shadow: var(--shadow-md);
}

.renacer-order-card.priority-high,
.renacer-order-card.qc-returned-card {
  border: 2px solid #ef4444;
  box-shadow: 0 8px 26px rgba(239, 68, 68, 0.18);
}

.renacer-order-card.priority-green {
  border: 2px solid #22c55e;
  box-shadow: 0 8px 26px rgba(34, 197, 94, 0.2);
}

.renacer-order-card.warranty-active-card {
  border: 3px solid transparent;
  background:
    linear-gradient(var(--bg-card), var(--bg-card)) padding-box,
    repeating-linear-gradient(135deg, #ef4444 0 10px, #ffffff 10px 20px) border-box;
  box-shadow: 0 0 26px rgba(239, 68, 68, 0.42);
}

/* Cabecera Fotográfica Estilo Telegram */
.order-card-photo-header {
  position: relative;
  height: 195px;
  background: #0f172a;
  overflow: hidden;
  cursor: pointer;
}

.order-card-photo-header img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.35s ease;
}

.order-card-photo-header:hover img {
  transform: scale(1.04);
}

.photo-header-overlay-top {
  position: absolute;
  top: 10px;
  left: 10px;
  right: 10px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 6px;
  z-index: 2;
}

.troquel-badge-lg {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  background: var(--renacer-gold);
  color: #0f1638;
  font-family: 'Inter', monospace;
  font-weight: 900;
  font-size: 14px;
  padding: 5px 12px;
  border-radius: 10px;
  border: 2px solid #0f1638;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.55);
  letter-spacing: 0.5px;
}

.priority-fire-badge {
  background: linear-gradient(135deg, #22c55e, #15803d);
  color: #ffffff;
  font-size: 11px;
  font-weight: 900;
  padding: 5px 10px;
  border-radius: 999px;
  box-shadow: 0 4px 12px rgba(34, 197, 94, 0.48);
  display: inline-flex;
  align-items: center;
  gap: 4px;
}

.photo-header-overlay-bottom {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  padding: 26px 12px 10px;
  background: linear-gradient(to top, rgba(10, 15, 36, 0.94) 0%, rgba(10, 15, 36, 0.55) 65%, transparent 100%);
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: 8px;
}

.gallery-counter-pills {
  display: flex;
  gap: 6px;
  flex-wrap: wrap;
}

.gallery-pill {
  font-size: 11px;
  font-weight: 800;
  padding: 4px 9px;
  border-radius: 8px;
  background: rgba(255, 255, 255, 0.16);
  color: #ffffff;
  backdrop-filter: blur(6px);
  display: inline-flex;
  align-items: center;
  gap: 5px;
}

.gallery-pill--spares {
  background: rgba(245, 223, 0, 0.25);
  color: #fef08a;
  border: 1px solid rgba(245, 223, 0, 0.45);
}

/* Cuerpo de la Tarjeta de Orden */
.order-card-body {
  padding: 16px;
  display: flex;
  flex-direction: column;
  gap: 12px;
  flex: 1;
}

.order-status-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  flex-wrap: wrap;
}

.state-badge {
  font-size: 11px;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  padding: 4px 10px;
  border-radius: 999px;
  display: inline-flex;
  align-items: center;
  gap: 5px;
  background: rgba(15, 23, 42, 0.08);
  color: var(--text-main);
}
[data-theme="dark"] .state-badge {
  background: rgba(255, 255, 255, 0.1);
}

.state-badge--recep   { background: rgba(24, 34, 84, 0.12); color: #182254; }
.state-badge--diag    { background: rgba(99, 102, 241, 0.15); color: #4338ca; }
.state-badge--wait    { background: rgba(217, 119, 6, 0.16); color: #b45309; }
.state-badge--exec    { background: rgba(2, 132, 199, 0.16); color: #0369a1; }
.state-badge--qc      { background: rgba(139, 92, 246, 0.16); color: #6d28d9; }
.state-badge--done    { background: rgba(22, 163, 74, 0.16); color: #15803d; }
.state-badge--archive { background: rgba(100, 116, 139, 0.16); color: #334155; }
.state-badge--danger  { background: rgba(220, 38, 38, 0.15); color: #b91c1c; }

[data-theme="dark"] .state-badge--recep   { background: rgba(96, 165, 250, 0.16); color: #93c5fd; }
[data-theme="dark"] .state-badge--diag    { color: #a5b4fc; }
[data-theme="dark"] .state-badge--wait    { color: #fcd34d; }
[data-theme="dark"] .state-badge--exec    { color: #7dd3fc; }
[data-theme="dark"] .state-badge--qc      { color: #c4b5fd; }
[data-theme="dark"] .state-badge--done    { color: #86efac; }
[data-theme="dark"] .state-badge--archive { background: rgba(148, 163, 184, 0.18); color: #cbd5e1; }
[data-theme="dark"] .state-badge--danger  { background: rgba(239, 68, 68, 0.2); color: #fca5a5; }

/* Sub-estado dentro de Asignación (Empezado / Pausado / Terminado) */
.substate-tag {
  font-size: 11px;
  font-weight: 800;
  padding: 3px 9px;
  border-radius: 8px;
  display: inline-flex;
  align-items: center;
  gap: 5px;
}

.substate-tag--pendiente { background: rgba(100, 116, 139, 0.16); color: var(--text-secondary); }
.substate-tag--empezado  { background: rgba(14, 165, 233, 0.18); color: #0284c7; border: 1px solid rgba(14, 165, 233, 0.4); }
.substate-tag--pausado   { background: rgba(245, 158, 11, 0.20); color: #d97706; border: 1px solid rgba(245, 158, 11, 0.45); }
.substate-tag--terminado { background: rgba(34, 197, 94, 0.18); color: #16a34a; border: 1px solid rgba(34, 197, 94, 0.4); }

[data-theme="dark"] .substate-tag--empezado  { color: #38bdf8; }
[data-theme="dark"] .substate-tag--pausado   { color: #fbbf24; }
[data-theme="dark"] .substate-tag--terminado { color: #4ade80; }

.order-motor-title {
  font-size: 16px;
  font-weight: 900;
  color: var(--text-main);
  line-height: 1.25;
}

.order-client-line {
  font-size: 13px;
  color: var(--text-secondary);
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}

/* Bloque Financiero en la Tarjeta */
.order-finance-strip {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 6px;
  padding: 10px;
  border-radius: 12px;
  background: var(--bg-subtle);
  border: 1px solid var(--border-subtle);
  text-align: center;
}

.finance-cell span {
  display: block;
  font-size: 10px;
  font-weight: 700;
  text-transform: uppercase;
  color: var(--text-muted);
}

.finance-cell strong {
  font-size: 14px;
  font-weight: 900;
  color: var(--text-main);
}

/* Lista de Subtareas y Técnicos en la Tarjeta */
.subtasks-mini-list {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.subtask-mini-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  padding: 7px 10px;
  border-radius: 10px;
  background: var(--bg-subtle);
  font-size: 12px;
  border-left: 3px solid var(--renacer-navy);
}

.subtask-mini-item.done {
  border-left-color: #16a34a;
  background: rgba(22, 163, 74, 0.07);
}

.order-card-footer {
  padding: 12px 16px;
  border-top: 1px solid var(--border-subtle);
  background: var(--bg-subtle);
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  flex-wrap: wrap;
}

/* ==========================================================================
   BOTONES Y CONTROLES GENERALES
   ========================================================================== */
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 7px;
  padding: 9px 14px;
  border-radius: 11px;
  font-size: 12.5px;
  font-weight: 800;
  border: 1px solid transparent;
  cursor: pointer;
  transition: all 0.15s ease;
  text-decoration: none;
}

.btn--primary {
  background: var(--renacer-navy);
  color: #ffffff;
}
.btn--primary:hover {
  background: var(--renacer-navy-light);
}

.btn--gold {
  background: var(--renacer-gold);
  color: #0f1638;
  border-color: #eab308;
}
.btn--gold:hover {
  background: #fde047;
}

.btn--success {
  background: #16a34a;
  color: #ffffff;
}
.btn--success:hover {
  background: #15803d;
}

.btn--warning {
  background: #d97706;
  color: #ffffff;
}

.btn--danger {
  background: #dc2626;
  color: #ffffff;
}

.btn--ghost {
  background: var(--bg-card);
  color: var(--text-main);
  border-color: var(--border-color);
}
.btn--ghost:hover {
  border-color: var(--renacer-navy);
}

.btn--lg {
  padding: 13px 20px;
  font-size: 14px;
  border-radius: 14px;
}

/* ==========================================================================
   MODALES Y FORMULARIOS INTERACTIVOS (PASO 1, 2, 3, CRM, QC)
   ========================================================================== */
.modal-backdrop {
  position: fixed;
  inset: 0;
  z-index: 9999;
  background: rgba(10, 15, 36, 0.76);
  backdrop-filter: blur(6px);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 16px;
  overflow-y: auto;
}

.modal-box {
  background: var(--bg-card);
  color: var(--text-main);
  width: 100%;
  max-width: 860px;
  max-height: 92dvh;
  border-radius: 24px;
  border: 2px solid var(--border-subtle);
  box-shadow: var(--shadow-lg);
  display: flex;
  flex-direction: column;
  overflow: hidden;
  animation: modalFadeIn 0.18s ease-out;
}

@keyframes modalFadeIn {
  from { opacity: 0; transform: translateY(10px) scale(0.98); }
  to   { opacity: 1; transform: translateY(0) scale(1); }
}

.modal-header {
  padding: 18px 22px;
  background: linear-gradient(90deg, #182254, #24347a);
  color: #ffffff;
  border-bottom: 3px solid var(--renacer-gold);
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
}

.modal-header h3 {
  font-size: 18px;
  font-weight: 900;
  display: flex;
  align-items: center;
  gap: 10px;
}

.modal-close-btn {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  border: none;
  background: rgba(255, 255, 255, 0.15);
  color: #ffffff;
  font-size: 18px;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}

.modal-body {
  padding: 20px 22px;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 14px;
}

/* Evitar que tablas (.data-table-wrapper) o secciones con overflow se aplasten verticalmente dentro de modales */
.modal-body > * {
  flex-shrink: 0;
}

.modal-footer {
  padding: 14px 22px;
  background: var(--bg-subtle);
  border-top: 1px solid var(--border-subtle);
  display: flex;
  align-items: center;
  justify-content: flex-end;
  gap: 10px;
  flex-wrap: wrap;
}

/* Secciones de Formulario */
.form-section-card {
  background: var(--bg-subtle);
  border: 1px solid var(--border-subtle);
  border-radius: 16px;
  padding: 16px;
}

.form-section-title {
  font-size: 13px;
  font-weight: 900;
  text-transform: uppercase;
  letter-spacing: 0.7px;
  color: var(--renacer-navy);
  margin-bottom: 12px;
  display: flex;
  align-items: center;
  gap: 8px;
}

[data-theme="dark"] .form-section-title {
  color: var(--renacer-gold);
}

.form-grid-2 {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
}

.form-grid-3 {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 12px;
}

@media (max-width: 640px) {
  .form-grid-2, .form-grid-3 {
    grid-template-columns: 1fr;
  }
}

.field-group {
  display: flex;
  flex-direction: column;
  gap: 5px;
}

.field-group label {
  font-size: 12px;
  font-weight: 800;
  color: var(--text-secondary);
}

.field-group input,
.field-group select,
.field-group textarea {
  width: 100%;
  padding: 10px 12px;
  border-radius: 10px;
  border: 1.5px solid var(--border-color);
  background: var(--bg-card);
  color: var(--text-main);
  font-size: 14px;
  font-family: inherit;
}

.field-group input:focus,
.field-group select:focus,
.field-group textarea:focus {
  outline: none;
  border-color: var(--renacer-navy);
  box-shadow: 0 0 0 3px rgba(24, 34, 84, 0.15);
}

/* Destacado Especial para Código de Troquel */
.troquel-input-highlight {
  background: rgba(245, 223, 0, 0.14) !important;
  border: 2px solid #eab308 !important;
  font-weight: 900 !important;
  font-size: 18px !important;
  letter-spacing: 1px;
}

/* Galerías de Fotos (Estado de Pieza y Repuestos del Cliente) */
.photo-dropzone {
  border: 2px dashed var(--border-color);
  border-radius: 14px;
  padding: 14px;
  text-align: center;
  background: var(--bg-card);
  cursor: pointer;
  transition: all 0.15s ease;
}

.photo-dropzone:hover {
  border-color: var(--renacer-gold-warm);
  background: rgba(245, 223, 0, 0.05);
}

.photo-thumbs-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(95px, 1fr));
  gap: 10px;
  margin-top: 10px;
}

.photo-thumb-item {
  position: relative;
  height: 86px;
  border-radius: 10px;
  overflow: hidden;
  border: 1.5px solid var(--border-color);
}

.photo-thumb-item img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.photo-thumb-remove {
  position: absolute;
  top: 4px;
  right: 4px;
  width: 22px;
  height: 22px;
  border-radius: 50%;
  border: none;
  background: rgba(220, 38, 38, 0.9);
  color: #fff;
  font-size: 11px;
  cursor: pointer;
}

/* Selector de las 3 Opciones de Condición Financiera (Paso 2) */
.financial-options-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 12px;
}

@media (max-width: 680px) {
  .financial-options-grid {
    grid-template-columns: 1fr;
  }
}

.fin-option-card {
  padding: 16px;
  border-radius: 16px;
  border: 2px solid var(--border-color);
  background: var(--bg-card);
  cursor: pointer;
  transition: all 0.16s ease;
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.fin-option-card.selected {
  border-color: var(--renacer-navy);
  background: rgba(24, 34, 84, 0.06);
  box-shadow: 0 6px 18px rgba(24, 34, 84, 0.12);
}

[data-theme="dark"] .fin-option-card.selected {
  border-color: var(--renacer-gold);
  background: rgba(245, 223, 0, 0.1);
}

/* Hilo de Bitácora / Mini-CRM por Orden */
.crm-chat-stream {
  display: flex;
  flex-direction: column;
  gap: 10px;
  max-height: 360px;
  overflow-y: auto;
  padding: 12px;
  background: var(--bg-main);
  border-radius: 14px;
  border: 1px solid var(--border-subtle);
}

.crm-bubble {
  max-width: 85%;
  padding: 10px 14px;
  border-radius: 14px;
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  box-shadow: var(--shadow-sm);
  align-self: flex-start;
}

.crm-bubble.mine {
  align-self: flex-end;
  background: rgba(24, 34, 84, 0.1);
  border-color: rgba(24, 34, 84, 0.25);
}

[data-theme="dark"] .crm-bubble.mine {
  background: rgba(245, 223, 0, 0.12);
  border-color: rgba(245, 223, 0, 0.3);
}

.crm-bubble-meta {
  font-size: 11px;
  font-weight: 800;
  color: var(--text-muted);
  margin-bottom: 4px;
  display: flex;
  justify-content: space-between;
  gap: 10px;
}

/* Barra Inferior Mobile */
.mobile-bottom-nav {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  z-index: 95;
  background: var(--bg-elevated);
  border-top: 2px solid var(--renacer-gold);
  display: none;
  justify-content: space-around;
  padding: 6px 8px env(safe-area-inset-bottom, 8px);
  box-shadow: 0 -4px 18px rgba(0, 0, 0, 0.15);
}

@media (max-width: 860px) {
  .mobile-bottom-nav {
    display: flex;
  }
}

.bottom-nav-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 3px;
  border: none;
  background: none;
  color: var(--text-muted);
  font-size: 10.5px;
  font-weight: 800;
  padding: 6px 10px;
  border-radius: 10px;
  cursor: pointer;
}

.bottom-nav-item i {
  font-size: 17px;
}

.bottom-nav-item.active {
  color: var(--renacer-navy);
  background: rgba(245, 223, 0, 0.22);
}

[data-theme="dark"] .bottom-nav-item.active {
  color: var(--renacer-gold);
}

/* Toast Notification (v41: siempre por encima de modales y alertas) */
.renacer-toast {
  position: fixed;
  bottom: 24px;
  right: 20px;
  z-index: 260000;
  background: #182254;
  color: #ffffff;
  border-left: 5px solid var(--renacer-gold);
  padding: 13px 18px;
  border-radius: 12px;
  font-size: 13.5px;
  font-weight: 700;
  max-width: min(440px, calc(100vw - 32px));
  box-shadow: 0 14px 36px rgba(0, 0, 0, 0.55);
  transition: all 0.25s ease;
}
.renacer-toast--error {
  background: #7f1d1d;
  border-left-color: #ef4444;
}
.renacer-toast--warning {
  background: #78350f;
  border-left-color: #f59e0b;
}
.renacer-toast--info {
  background: #0c4a6e;
  border-left-color: #38bdf8;
}
.renacer-toast--success {
  background: #14532d;
  border-left-color: #22c55e;
}
.voucher-order-block {
  background: rgba(15, 23, 42, 0.45);
  border: 1px solid var(--border-color);
  border-radius: 12px;
  padding: 12px 14px;
  margin-bottom: 10px;
}
[data-theme="light"] .voucher-order-block {
  background: #f8fafc;
}
.voucher-order-head {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 8px;
  padding-bottom: 8px;
  margin-bottom: 8px;
  border-bottom: 1px dashed var(--border-subtle);
}


/* ==========================================================================
   ESTILOS ADICIONALES FASE 2: 6 ESTADOS, CUENTAS POR COBRAR Y CHAT INTEGRADO
   ========================================================================== */
.phase-stepper-banner-6 {
  display: grid;
  grid-template-columns: repeat(6, 1fr);
  gap: 8px;
  margin-bottom: 20px;
}

@media (max-width: 1180px) {
  .phase-stepper-banner-6 {
    grid-template-columns: repeat(3, 1fr);
  }
}
@media (max-width: 680px) {
  .phase-stepper-banner-6 {
    grid-template-columns: repeat(2, 1fr);
  }
}
@media (max-width: 440px) {
  .phase-stepper-banner-6 {
    grid-template-columns: 1fr;
  }
}

.state-badge--term {
  background: rgba(14, 165, 233, 0.16);
  color: #0369a1;
}
[data-theme="dark"] .state-badge--term {
  color: #7dd3fc;
}

/* Tabla Moderna de Cuentas por Cobrar (Diseño Ejecutivo Renacer 2026) */
.ar-excel-table {
  width: 100%;
  border-collapse: separate;
  border-spacing: 0;
  background: var(--bg-card);
  border-radius: 14px;
  overflow: hidden;
  border: 1.5px solid rgba(255, 255, 255, 0.08);
  font-size: 13px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.25);
}

.ar-excel-table thead th {
  background: linear-gradient(135deg, #182254 0%, #0f1638 100%);
  color: #fde047;
  font-weight: 800;
  text-align: left;
  padding: 12px 14px;
  border-bottom: 2px solid rgba(245, 223, 0, 0.35);
  font-size: 11.5px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.ar-excel-table tbody td {
  padding: 10px 14px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
  color: var(--text-main);
  vertical-align: middle;
}

.ar-order-item-row:hover td {
  background: rgba(255, 255, 255, 0.025);
}

.ar-client-group-row td {
  background: linear-gradient(90deg, rgba(24, 34, 84, 0.5) 0%, rgba(15, 22, 56, 0.3) 100%);
  font-weight: 800;
  font-size: 13.5px;
  color: #fff;
  border-top: 1.5px solid rgba(245, 223, 0, 0.3);
  border-bottom: 1px solid rgba(245, 223, 0, 0.15);
  padding: 10px 14px;
}

[data-theme="dark"] .ar-client-group-row td {
  background: linear-gradient(90deg, rgba(245, 223, 0, 0.09) 0%, rgba(24, 34, 84, 0.4) 100%);
  color: #fde047;
}

.ar-total-general-row td {
  background: linear-gradient(135deg, #182254 0%, #0f1638 100%);
  color: #fde047 !important;
  font-weight: 900;
  font-size: 15px;
  padding: 13px 14px;
  border-top: 2px solid var(--renacer-gold);
}

/* Preview de Bitácora y Chat Integrado dentro de la tarjeta de orden */
.inline-chat-box {
  background: var(--bg-subtle);
  border: 1px solid var(--border-subtle);
  border-radius: 12px;
  padding: 10px;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.inline-chat-messages {
  max-height: 110px;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 5px;
  font-size: 11.5px;
}

.inline-chat-item {
  padding: 5px 8px;
  border-radius: 8px;
  background: var(--bg-card);
  border-left: 3px solid var(--renacer-navy);
}


/* ==========================================================================
   SISTEMA UNIFICADO DE TARJETAS KPI, FORMULARIOS, TABLAS Y PANEL TÉCNICO
   ========================================================================== */
:root {
  --bg-input: var(--bg-subtle);
}

/* KPI Strip (Cuentas por Cobrar y Libro Diario) */
.kpi-strip {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 14px;
  margin-bottom: 18px;
}

@media (max-width: 980px) {
  .kpi-strip {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 520px) {
  .kpi-strip {
    grid-template-columns: 1fr;
  }
}

.kpi-card {
  background: var(--bg-card);
  border: 1.5px solid var(--border-subtle);
  border-radius: 16px;
  padding: 16px 18px;
  display: flex;
  flex-direction: column;
  gap: 6px;
  box-shadow: var(--shadow-sm);
  transition: transform 0.16s ease, border-color 0.16s ease, box-shadow 0.16s ease;
}

.kpi-card:hover {
  transform: translateY(-2px);
  box-shadow: var(--shadow-md);
}

.kpi-card.active-kpi {
  border: 2px solid var(--renacer-gold);
  background: rgba(245, 223, 0, 0.06);
}

.kpi-label {
  font-size: 11.5px;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  color: var(--text-muted);
}

.kpi-value {
  font-family: 'JetBrains Mono', monospace;
  font-size: 24px;
  font-weight: 900;
  line-height: 1.15;
  color: var(--text-main);
}

.kpi-sub {
  font-size: 11.5px;
  color: var(--text-muted);
  font-weight: 600;
}

/* Formularios y Filtros (Consistentes en Modo Claro y Oscuro) */
.form-grid-4 {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 12px;
}

@media (max-width: 960px) {
  .form-grid-4 {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 540px) {
  .form-grid-4 {
    grid-template-columns: 1fr;
  }
}

.form-section-box {
  background: var(--bg-subtle);
  border: 1px solid var(--border-subtle);
  border-radius: 16px;
  padding: 16px;
  margin-bottom: 14px;
}

.form-field {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.form-field label {
  font-size: 12px;
  font-weight: 800;
  color: var(--text-secondary);
}

.form-field input,
.form-field select,
.form-field textarea {
  width: 100%;
  padding: 10px 12px;
  border-radius: 10px;
  border: 1.5px solid var(--border-color);
  background: var(--bg-card);
  color: var(--text-main);
  font-size: 13.5px;
  font-weight: 600;
  font-family: inherit;
  transition: border-color 0.15s ease, box-shadow 0.15s ease;
}

.form-field input:focus,
.form-field select:focus,
.form-field textarea:focus {
  outline: none;
  border-color: var(--renacer-gold);
  box-shadow: 0 0 0 3px rgba(245, 223, 0, 0.15);
}

/* Modal Dialog (Unificado con .modal-box) */
.modal-dialog {
  background: var(--bg-card);
  color: var(--text-main);
  width: 100%;
  max-width: 780px;
  max-height: 92dvh;
  border-radius: 22px;
  border: 1.5px solid var(--border-subtle);
  box-shadow: var(--shadow-lg);
  display: flex;
  flex-direction: column;
  overflow: hidden;
  animation: modalFadeIn 0.18s ease-out;
}

.modal-header-title {
  display: flex;
  align-items: center;
  gap: 10px;
}

/* Galerías en Modales */
.dual-gallery-container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 14px;
}

@media (max-width: 720px) {
  .dual-gallery-container {
    grid-template-columns: 1fr;
  }
}

.gallery-upload-card {
  background: var(--bg-card);
  border: 1.5px dashed var(--border-color);
  border-radius: 14px;
  padding: 14px;
}

.gallery-upload-card.spares-gallery {
  border-color: rgba(245, 196, 0, 0.55);
  background: rgba(245, 196, 0, 0.04);
}

.gallery-upload-header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 10px;
  margin-bottom: 10px;
}

.gallery-thumbs-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(84px, 1fr));
  gap: 8px;
}

.gallery-thumb-item {
  position: relative;
  height: 76px;
  border-radius: 10px;
  overflow: hidden;
  border: 1px solid var(--border-color);
  background: #0f172a;
}

.gallery-thumb-item img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.thumb-remove-btn {
  position: absolute;
  top: 4px;
  right: 4px;
  width: 22px;
  height: 22px;
  border-radius: 50%;
  border: none;
  background: rgba(220, 38, 38, 0.92);
  color: #fff;
  font-size: 13px;
  font-weight: 900;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
}

/* Opciones Financieras (Estado 2) */
.fin-options-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 12px;
}

@media (max-width: 720px) {
  .fin-options-grid {
    grid-template-columns: 1fr;
  }
}

.fin-option-badge {
  display: inline-block;
  font-size: 10.5px;
  font-weight: 900;
  padding: 3px 8px;
  border-radius: 999px;
  width: fit-content;
}

.fin-option-card h4 {
  font-size: 15px;
  font-weight: 900;
  color: var(--text-main);
}

.fin-option-card p {
  font-size: 12px;
  color: var(--text-muted);
  line-height: 1.4;
}

/* Tablas Generales (.renacer-table) */
.data-table-wrapper {
  width: 100%;
  flex-shrink: 0;
  overflow-x: auto;
  border-radius: 16px;
  border: 1.5px solid var(--border-subtle);
  background: var(--bg-card);
  box-shadow: var(--shadow-sm);
}

.renacer-table {
  width: 100%;
  border-collapse: collapse;
  font-size: 13.5px;
}

.renacer-table thead th {
  background: var(--bg-subtle);
  color: var(--text-secondary);
  font-weight: 900;
  font-size: 11.5px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  text-align: left;
  padding: 12px 14px;
  border-bottom: 1.5px solid var(--border-subtle);
}

.renacer-table tbody td {
  padding: 12px 14px;
  border-bottom: 1px solid var(--border-subtle);
  color: var(--text-main);
  vertical-align: middle;
}

.renacer-table tbody tr:last-child td {
  border-bottom: none;
}

.renacer-table input,
.renacer-table select {
  background: var(--bg-card);
  color: var(--text-main);
  border: 1.5px solid var(--border-color);
  border-radius: 8px;
  outline: none;
  transition: border-color 0.15s ease, box-shadow 0.15s ease;
}

.renacer-table input:focus,
.renacer-table select:focus {
  border-color: var(--renacer-gold);
  box-shadow: 0 0 0 3px var(--renacer-gold-soft);
}

.modal-box input:not([type="checkbox"]):not([type="radio"]):not([type="submit"]):not([type="button"]),
.modal-box select,
.modal-box textarea {
  background: var(--bg-card);
  color: var(--text-main);
}


/* Panel del Técnico (Tarjetas y Botones de Estado de Trabajo) */
.worker-task-card {
  background: var(--bg-card);
  border: 1.5px solid var(--border-subtle);
  border-radius: 18px;
  margin-bottom: 16px;
  overflow: hidden;
  box-shadow: var(--shadow-sm);
}

.worker-task-header {
  padding: 14px 18px;
  background: var(--bg-subtle);
  border-bottom: 1px solid var(--border-subtle);
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  flex-wrap: wrap;
}

.worker-task-body {
  padding: 16px 18px;
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.worker-big-buttons {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
}

@media (max-width: 620px) {
  .worker-big-buttons {
    grid-template-columns: 1fr;
  }
}

.worker-state-btn {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 4px;
  padding: 13px 12px;
  border-radius: 12px;
  border: 1.5px solid var(--border-color);
  background: var(--bg-subtle);
  color: var(--text-main);
  font-family: inherit;
  cursor: pointer;
  transition: all 0.16s ease;
}

.worker-state-btn span {
  font-size: 13px;
  font-weight: 900;
}

.worker-state-btn small {
  color: var(--text-muted);
}

.worker-state-btn.btn-start:hover,
.worker-state-btn.btn-start.active-state {
  background: rgba(2, 132, 199, 0.16);
  border-color: #0284c7;
  color: #38bdf8;
}

.worker-state-btn.btn-pause:hover,
.worker-state-btn.btn-pause.active-state {
  background: rgba(217, 119, 6, 0.18);
  border-color: #d97706;
  color: #fbbf24;
}

.worker-state-btn.btn-finish {
  background: rgba(22, 163, 74, 0.14);
  border-color: rgba(22, 163, 74, 0.45);
  color: #4ade80;
}

.worker-state-btn.btn-finish:hover {
  background: #16a34a;
  color: #ffffff;
}

/* Chat / Bitácora en Modal (Optimizado para Desktop y Móvil) */
.crm-chat-feed {
  display: flex;
  flex-direction: column;
  gap: 8px;
  height: 50vh;
  min-height: 320px;
  max-height: 520px;
  overflow-y: auto;
  padding: 14px;
  background: var(--bg-subtle);
  border-radius: 14px;
  border: 1px solid var(--border-subtle);
  scroll-behavior: smooth;
}

.crm-msg-bubble {
  padding: 10px 14px;
  border-radius: 12px;
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  max-width: 92%;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
}

.crm-msg-bubble--mine {
  align-self: flex-end;
  background: rgba(24, 34, 84, 0.45);
  border-color: rgba(245, 223, 0, 0.3);
}

.crm-msg-meta {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 8px;
  font-size: 11px;
  color: var(--text-muted);
  margin-bottom: 4px;
}

.crm-msg-text {
  font-size: 13px;
  color: var(--text-main);
  line-height: 1.45;
  word-break: break-word;
}

.crm-msg-photo {
  margin-top: 8px;
  max-width: 260px;
  max-height: 200px;
  object-fit: cover;
  border-radius: 8px;
  border: 1px solid var(--border-color);
  cursor: pointer;
}

/* Badges y Chips de Bancos y Métodos */
.bank-badge {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 3px 8px;
  border-radius: 6px;
  font-size: 11px;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 0.3px;
}
.bank-badge--efectivo {
  background: rgba(34, 197, 94, 0.14);
  color: #4ade80;
  border: 1px solid rgba(34, 197, 94, 0.3);
}
.bank-badge--mercantil {
  background: rgba(2, 132, 199, 0.14);
  color: #38bdf8;
  border: 1px solid rgba(2, 132, 199, 0.3);
}
.bank-badge--bnc {
  background: rgba(14, 165, 233, 0.14);
  color: #7dd3fc;
  border: 1px solid rgba(14, 165, 233, 0.3);
}
.bank-badge--banesco {
  background: rgba(234, 179, 8, 0.14);
  color: #fde047;
  border: 1px solid rgba(234, 179, 8, 0.3);
}
.bank-badge--zelle {
  background: rgba(168, 85, 247, 0.14);
  color: #c084fc;
  border: 1px solid rgba(168, 85, 247, 0.3);
}

/* Cabecera Limpia de Tarjeta de Orden (Sin texto superpuesto - Diseño Imagen 6) */
.order-clean-card {
  background: #0b132b;
  border: 1.5px solid rgba(255, 255, 255, 0.08);
  border-radius: 20px;
  padding: 16px 18px;
  display: flex;
  flex-direction: column;
  gap: 12px;
  box-shadow: 0 8px 28px rgba(0, 0, 0, 0.4);
  transition: transform 0.18s ease, box-shadow 0.18s ease;
}
[data-theme="light"] .order-clean-card {
  background: #ffffff;
  border-color: #cbd5e1;
  box-shadow: 0 4px 18px rgba(0, 0, 0, 0.06);
}

.order-clean-card.priority-high,
.order-clean-card.qc-returned-card {
  border: 2px solid #ef4444;
  box-shadow: 0 0 20px rgba(239, 68, 68, 0.25);
}

.order-clean-card.priority-green {
  border: 2px solid #22c55e;
  box-shadow: 0 0 20px rgba(34, 197, 94, 0.24);
}

.order-clean-card.warranty-active-card {
  border: 3px solid transparent !important;
  background:
    linear-gradient(#131f44, #131f44) padding-box,
    repeating-linear-gradient(135deg, #ef4444 0 10px, #ffffff 10px 20px) border-box !important;
  box-shadow: 0 0 26px rgba(239, 68, 68, 0.45) !important;
}
[data-theme="light"] .order-clean-card.warranty-active-card {
  background:
    linear-gradient(#ffffff, #ffffff) padding-box,
    repeating-linear-gradient(135deg, #ef4444 0 10px, #ffffff 10px 20px) border-box !important;
}

.order-clean-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
}

.order-clean-header-num {
  font-size: 1.6rem;
  font-weight: 900;
  color: #facc15;
  letter-spacing: 0.5px;
  line-height: 1.1;
  text-transform: uppercase;
}
[data-theme="light"] .order-clean-header-num {
  color: #b45309;
}

.order-clean-subheader {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 8px;
  padding-bottom: 2px;
}

.order-clean-brand {
  font-size: 1.35rem;
  font-weight: 900;
  color: #ffffff;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}
[data-theme="light"] .order-clean-brand {
  color: #0f172a;
}

.order-clean-client-info {
  font-size: 0.95rem;
  color: #cbd5e1;
  font-weight: 700;
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}
[data-theme="light"] .order-clean-client-info {
  color: #475569;
}
.order-clean-client-info .dot-sep {
  color: #64748b;
}

/* Bloques interiores: Servicios y Asignaciones */
.order-clean-block {
  background: rgba(15, 23, 42, 0.55);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 14px;
  padding: 14px;
  display: flex;
  flex-direction: column;
  gap: 10px;
  min-width: 0;
  max-width: 100%;
  overflow: hidden;
}
[data-theme="light"] .order-clean-block {
  background: #f8fafc;
  border-color: #e2e8f0;
}

.order-clean-block-title {
  font-size: 1.08rem;
  font-weight: 800;
  color: #facc15;
  letter-spacing: 0.2px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 8px;
  min-width: 0;
  max-width: 100%;
}
.order-clean-block-title .btn {
  flex-shrink: 0;
  white-space: nowrap;
}
[data-theme="light"] .order-clean-block-title {
  color: #b45309;
}
@media (max-width: 600px) {
  .order-clean-block {
    padding: 12px;
  }
  .order-clean-block-title {
    font-size: 0.96rem;
    gap: 6px;
  }
  .order-clean-block-title .btn {
    font-size: 11px !important;
    padding: 5px 10px !important;
  }
}

.order-clean-services-list {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.order-clean-service-row {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 10px;
  padding: 10px 12px;
  border-radius: 10px;
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid rgba(255, 255, 255, 0.06);
  border-left: 3.5px solid #0284c7;
}
[data-theme="light"] .order-clean-service-row {
  background: #ffffff;
  border-color: #e2e8f0;
}

.order-clean-service-row.done {
  border-left-color: #22c55e;
  background: rgba(34, 197, 94, 0.04);
}

.order-clean-service-row .service-title {
  font-size: 13.5px;
  font-weight: 800;
  color: #ffffff;
  line-height: 1.3;
}
[data-theme="light"] .order-clean-service-row .service-title {
  color: #0f172a;
}
.order-clean-service-row .extra-tag {
  color: #facc15;
  font-size: 11px;
  font-weight: 800;
  margin-left: 4px;
}

.order-clean-service-row .service-meta {
  font-size: 11.5px;
  color: #94a3b8;
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 5px;
  margin-top: 3px;
}
[data-theme="light"] .order-clean-service-row .service-meta {
  color: #64748b;
}

.order-clean-service-row .service-right {
  text-align: right;
  min-width: 75px;
}
.order-clean-service-row .price-val {
  font-family: 'JetBrains Mono', monospace;
  font-size: 14px;
  font-weight: 900;
  color: #ffffff;
}
[data-theme="light"] .order-clean-service-row .price-val {
  color: #0f172a;
}
.order-clean-service-row .comm-val {
  font-family: 'JetBrains Mono', monospace;
  font-size: 11px;
  font-weight: 800;
  color: #22c55e;
  margin-top: 2px;
}

/* Strip financiero dentro del bloque de Servicios */
.order-clean-finance-strip {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  text-align: center;
  background: rgba(11, 19, 43, 0.85);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 10px;
  padding: 10px 14px;
  margin-top: 4px;
}
[data-theme="light"] .order-clean-finance-strip {
  background: #ffffff;
  border-color: #cbd5e1;
}
.order-clean-finance-strip .finance-cell {
  display: flex;
  flex-direction: column;
  gap: 2px;
}
.order-clean-finance-strip .finance-cell .lbl {
  font-size: 10.5px;
  font-weight: 800;
  color: #94a3b8;
  letter-spacing: 0.5px;
  text-transform: uppercase;
}
.order-clean-finance-strip .finance-cell .val {
  font-family: 'JetBrains Mono', monospace;
  font-size: 16px;
  font-weight: 900;
}
.order-clean-finance-strip .finance-cell .val--total {
  color: #ffffff;
}
[data-theme="light"] .order-clean-finance-strip .finance-cell .val--total {
  color: #0f172a;
}
.order-clean-finance-strip .finance-cell .val--abonado {
  color: #22c55e;
}

/* Filas de Asignaciones / Comisiones agrupadas por Técnico */
.order-clean-assignees-list {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.order-clean-assignee-row {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 12px;
  padding-bottom: 8px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.06);
}
.order-clean-assignee-row:last-child {
  border-bottom: none;
  padding-bottom: 0;
}
[data-theme="light"] .order-clean-assignee-row {
  border-bottom-color: #e2e8f0;
}

.order-clean-assignee-row .assignee-name {
  font-size: 14.5px;
  font-weight: 800;
  color: #ffffff;
}
[data-theme="light"] .order-clean-assignee-row .assignee-name {
  color: #0f172a;
}

.order-clean-assignee-row .assignee-tasks {
  font-size: 12px;
  color: #94a3b8;
  margin-top: 2px;
  line-height: 1.35;
}
[data-theme="light"] .order-clean-assignee-row .assignee-tasks {
  color: #64748b;
}

.order-clean-assignee-row .assignee-comm {
  text-align: right;
  min-width: 85px;
}
.order-clean-assignee-row .comm-label {
  font-size: 11px;
  font-weight: 700;
  color: #94a3b8;
}
.order-clean-assignee-row .comm-val {
  font-family: 'JetBrains Mono', monospace;
  font-size: 15px;
  font-weight: 900;
  color: #ffffff;
  margin-top: 1px;
}
[data-theme="light"] .order-clean-assignee-row .comm-val {
  color: #0f172a;
}
.order-clean-assignee-row.external .comm-val {
  color: #38bdf8;
}

/* Pie de tarjeta: Pill de contadores rápidos y acciones */
.order-clean-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 10px;
  flex-wrap: wrap;
  margin-top: 4px;
}

.order-clean-pill-actions {
  display: inline-flex;
  align-items: center;
  gap: 12px;
  background: rgba(15, 23, 42, 0.85);
  border: 1px solid rgba(255, 255, 255, 0.1);
  padding: 8px 14px;
  border-radius: 12px;
}
[data-theme="light"] .order-clean-pill-actions {
  background: #f1f5f9;
  border-color: #cbd5e1;
}

.order-clean-pill-btn {
  background: transparent;
  border: none;
  color: #cbd5e1;
  font-size: 13px;
  font-weight: 700;
  display: inline-flex;
  align-items: center;
  gap: 6px;
  cursor: pointer;
  padding: 0;
  transition: color 0.15s ease;
}
[data-theme="light"] .order-clean-pill-btn {
  color: #475569;
}
.order-clean-pill-btn:hover {
  color: #ffffff;
}
[data-theme="light"] .order-clean-pill-btn:hover {
  color: #0f172a;
}
.order-clean-pill-btn--wa {
  color: #22c55e !important;
  font-size: 15px;
}
.order-clean-pill-btn--danger {
  color: #f87171 !important;
}
.order-clean-pill-btn--tech-notes {
  padding: 3px 8px;
  gap: 5px;
  font-size: 11px;
  font-weight: 900;
  border-radius: 8px;
  background: rgba(255, 255, 255, 0.06);
  color: #e2e8f0;
  border: 1px solid rgba(148, 163, 184, 0.35);
}
.order-clean-pill-btn--tech-notes.is-active {
  background: rgba(56, 189, 248, 0.18);
  color: #38bdf8;
  border-color: rgba(56, 189, 248, 0.55);
}
[data-theme="light"] .order-clean-pill-btn--tech-notes {
  background: #ffffff;
  color: #334155;
  border: 1px solid #94a3b8;
}
[data-theme="light"] .order-clean-pill-btn--tech-notes:hover {
  background: #e2e8f0;
  color: #0f172a;
  border-color: #64748b;
}
[data-theme="light"] .order-clean-pill-btn--tech-notes.is-active {
  background: rgba(2, 132, 199, 0.12);
  color: #0369a1;
  border-color: rgba(2, 132, 199, 0.55);
}

/* Cabecera Limpia de Tarjeta de Orden (Sin texto superpuesto) */
.clean-card-top-bar {
  padding: 12px 16px;
  background: linear-gradient(135deg, #182254 0%, #0f1638 100%);
  border-bottom: 2px solid var(--renacer-gold);
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
}

/* Badge de estado en la cabecera oscura de la orden (Alto Contraste Permanente tanto en Tema Claro como Oscuro) */
.clean-card-top-bar .state-badge {
  font-size: 11px !important;
  font-weight: 800 !important;
  text-transform: uppercase !important;
  letter-spacing: 0.6px !important;
  padding: 5px 12px !important;
  border-radius: 999px !important;
  display: inline-flex !important;
  align-items: center !important;
  gap: 6px !important;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.45) !important;
}

.clean-card-top-bar .state-badge--recep {
  background: #3730a3 !important;
  color: #ffffff !important;
  border: 1.5px solid #818cf8 !important;
}

.clean-card-top-bar .state-badge--diag {
  background: #4338ca !important;
  color: #ffffff !important;
  border: 1.5px solid #a5b4fc !important;
}

.clean-card-top-bar .state-badge--wait {
  background: #b45309 !important;
  color: #ffffff !important;
  border: 1.5px solid #fde047 !important;
}

.clean-card-top-bar .state-badge--exec {
  background: #0284c7 !important;
  color: #ffffff !important;
  border: 1.5px solid #38bdf8 !important;
}

.clean-card-top-bar .state-badge--term {
  background: #0d9488 !important;
  color: #ffffff !important;
  border: 1.5px solid #2dd4bf !important;
}

.clean-card-top-bar .state-badge--qc {
  background: #7e22ce !important;
  color: #ffffff !important;
  border: 1.5px solid #d8b4fe !important;
}

.clean-card-top-bar .state-badge--done {
  background: #15803d !important;
  color: #ffffff !important;
  border: 1.5px solid #4ade80 !important;
}

.clean-card-top-bar .state-badge--archive,
.clean-card-top-bar .state-badge--archived {
  background: #334155 !important;
  color: #ffffff !important;
  border: 1.5px solid #94a3b8 !important;
}

.clean-card-top-bar .state-badge--danger {
  background: #b91c1c !important;
  color: #ffffff !important;
  border: 1.5px solid #f87171 !important;
}

/* Bloques Especializados de Tarjeta de Orden (Diseño Imagen 6: Servicios vs Asignaciones) */
.order-section-block {
  background: rgba(15, 23, 42, 0.45);
  border: 1px solid var(--border-subtle);
  border-radius: 12px;
  padding: 12px;
  display: flex;
  flex-direction: column;
  gap: 8px;
}
[data-theme="light"] .order-section-block {
  background: rgba(241, 245, 249, 0.7);
  border-color: rgba(203, 213, 225, 0.8);
}

.order-section-title {
  font-size: 13.5px;
  font-weight: 900;
  color: var(--renacer-gold);
  letter-spacing: 0.3px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.order-service-entry {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 8px;
  padding: 8px 10px;
  border-radius: 9px;
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  border-left: 3.5px solid var(--renacer-navy);
}
.order-service-entry.done {
  border-left-color: #22c55e;
  background: rgba(34, 197, 94, 0.05);
}

.order-assignee-card {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 8px;
  padding: 8px 10px;
  border-radius: 9px;
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
}
.order-assignee-card--external {
  border-left: 3.5px solid #38bdf8;
  background: rgba(56, 189, 248, 0.04);
}

.badge-external {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  font-size: 9.5px;
  font-weight: 800;
  text-transform: uppercase;
  background: rgba(14, 165, 233, 0.16);
  color: #38bdf8;
  border: 1px solid rgba(56, 189, 248, 0.4);
  padding: 2px 6px;
  border-radius: 5px;
  vertical-align: middle;
}

/* Catálogo Doble Lista Paralela (Cliente vs Destajo & Outsourcing) */
.catalog-dual-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(420px, 1fr));
  gap: 18px;
}
@media (max-width: 900px) {
  .catalog-dual-container {
    grid-template-columns: 1fr;
  }
}
.catalog-column-card {
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  border-radius: 16px;
  padding: 16px;
  display: flex;
  flex-direction: column;
  gap: 12px;
  box-shadow: var(--shadow-sm);
}
.catalog-column-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding-bottom: 10px;
  border-bottom: 1.5px solid var(--border-subtle);
}
.catalog-item-card {
  padding: 10px 12px;
  border-radius: 10px;
  background: var(--bg-subtle);
  border: 1px solid var(--border-subtle);
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  transition: transform 0.1s ease;
}
.catalog-item-card:hover {
  transform: translateY(-1px);
  border-color: rgba(245, 223, 0, 0.4);
}

/* ==========================================================================
   OPTIMIZACIÓN MÓVIL (PARA JEFES DE TALLER Y TÉCNICOS EN TELÉFONOS)
   + ESTADOS BLOQUEADOS DE BOTONES (FASE 3 PUNTO 5)
   ========================================================================== */
.btn:disabled,
.btn[disabled] {
  opacity: 0.45 !important;
  cursor: not-allowed !important;
  pointer-events: none;
}

.worker-state-btn.active-state {
  border-color: var(--renacer-gold);
  box-shadow: 0 0 0 2px rgba(245, 223, 0, 0.25);
}

/* ==========================================================================
   ESTILOS DE BARRA DE CONTEXTO ADMINISTRADOR / JEFE
   ========================================================================== */
.admin-context-bar {
  background: linear-gradient(135deg, #182254 0%, #0f172a 100%);
  border: 1px solid rgba(245, 223, 0, 0.45);
  border-radius: 12px;
  padding: 10px 14px;
  margin-bottom: 12px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 8px;
  color: #fff;
  width: 100%;
  box-sizing: border-box;
}

.admin-context-info {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}

.admin-context-badge {
  background: var(--renacer-gold);
  color: #0f1638;
  font-weight: 900;
  font-size: 10.5px;
  padding: 3px 9px;
  border-radius: 99px;
  white-space: nowrap;
}

.admin-context-desc {
  font-size: 12px;
  color: #cbd5e1;
}

.admin-context-actions {
  display: flex;
  gap: 6px;
  flex-wrap: wrap;
}

/* ==========================================================================
   OPTIMIZACIONES MÓVILES COMPLETAS (CERO ZOOM, CERO OVERFLOW, CERO DESFASE)
   ========================================================================== */
@media (max-width: 860px) {
  html, body {
    width: 100% !important;
    max-width: 100vw !important;
    overflow-x: hidden !important;
    position: relative !important;
    -webkit-text-size-adjust: 100% !important;
    text-size-adjust: 100% !important;
  }

  .app-shell {
    width: 100% !important;
    max-width: 100vw !important;
    overflow-x: hidden !important;
    position: relative !important;
  }

  /* PREVENCIÓN ESTRICTA DE AUTO-ZOOM EN DISPOSITIVOS MÓVILES (iOS / Android) */
  input, select, textarea {
    font-size: 16px !important;
  }

  /* HEADER INDUSTRIAL MÓVIL (2 FILAS PERFECTAS, CERO DESBORDE) */
  .renacer-main-header {
    flex-direction: column !important;
    align-items: stretch !important;
    padding: 7px 10px !important;
    gap: 6px !important;
    width: 100% !important;
    max-width: 100vw !important;
    box-sizing: border-box !important;
    overflow: hidden !important;
  }

  .renacer-header-top {
    display: flex !important;
    align-items: center !important;
    justify-content: space-between !important;
    width: 100% !important;
    gap: 6px !important;
  }

  .renacer-header-brand {
    flex: 1 1 auto !important;
    min-width: 0 !important;
    gap: 8px !important;
    overflow: hidden !important;
  }

  .renacer-brand-logo {
    width: 34px !important;
    height: 34px !important;
    flex-shrink: 0 !important;
  }

  .renacer-brand-title {
    font-size: 13.5px !important;
    white-space: nowrap !important;
  }

  .renacer-brand-sub {
    display: none !important;
  }

  .renacer-header-user-zone {
    flex: 0 0 auto !important;
    display: flex !important;
    align-items: center !important;
    gap: 5px !important;
  }

  .user-role-pill {
    padding: 4px 7px !important;
    font-size: 11px !important;
    max-width: 120px !important;
  }

  .user-role-pill span#active-user-label {
    white-space: nowrap !important;
    overflow: hidden !important;
    text-overflow: ellipsis !important;
  }

  .control-btn-circle {
    width: 30px !important;
    height: 30px !important;
    font-size: 12px !important;
  }

  .renacer-header-actions-row {
    display: flex !important;
    align-items: center !important;
    gap: 6px !important;
    width: 100% !important;
  }

  .renacer-header-search {
    flex: 1 1 auto !important;
    min-width: 0 !important;
    position: relative !important;
  }

  .renacer-search-input {
    width: 100% !important;
    font-size: 16px !important;
    padding: 6px 10px 6px 30px !important;
    border-radius: 999px !important;
  }

  .renacer-header-search .search-icon {
    font-size: 11.5px !important;
    left: 10px !important;
  }

  .renacer-header-buttons {
    flex: 0 0 auto !important;
    display: flex !important;
    align-items: center !important;
    gap: 4px !important;
  }

  .header-action-btn {
    padding: 6px 9px !important;
    font-size: 11px !important;
    gap: 4px !important;
  }

  /* OCULTAR PESTAÑAS SUPERIORES EN MÓVIL (SE USA LA BARRA INFERIOR) */
  .renacer-tabs-bar {
    display: none !important;
  }

  /* WORKSPACE FLUIDO Y CONTENIDO MÓVIL */
  .main-workspace {
    padding: 10px 8px 84px !important;
    width: 100% !important;
    max-width: 100vw !important;
    overflow-x: hidden !important;
    box-sizing: border-box !important;
  }

  /* TARJETAS DE ÓRDENES A 1 COLUMNA TOTAL */
  .orders-grid {
    grid-template-columns: 1fr !important;
    gap: 14px !important;
  }

  .renacer-order-card {
    border-radius: 14px !important;
  }

  /* HEADER BRAND Y VERSÍCULO BÍBLICO JOB 8:7 SIN RECORTE */
  .renacer-header-brand {
    flex: 0 0 auto !important;
    min-width: 0 !important;
    gap: 6px !important;
    overflow: visible !important;
  }

  .renacer-brand-title {
    font-size: 14px !important;
    display: flex !important;
    align-items: center !important;
    gap: 6px !important;
    white-space: nowrap !important;
  }

  .job-pill {
    flex-shrink: 0 !important;
    display: inline-block !important;
    font-size: 9.5px !important;
    padding: 2px 6px !important;
  }

  /* TOPBAR RESPONSIVO Y LIMPIO EN MÓVIL */
  .renacer-main-topbar {
    padding: 8px 12px !important;
    gap: 8px !important;
    justify-content: space-between !important;
  }

  .topbar-mobile-brand {
  display: none;
}

.topbar-left-zone {
    gap: 6px !important;
    flex: 1 1 auto !important;
    min-width: 0 !important;
  }

  .topbar-mobile-brand {
    display: flex !important;
    align-items: center !important;
    gap: 6px !important;
    flex-shrink: 0 !important;
  }

  .topbar-mobile-logo {
    width: 32px !important;
    height: 32px !important;
    border-radius: 50% !important;
    object-fit: cover !important;
    border: 1.5px solid var(--renacer-gold) !important;
  }

  .topbar-mobile-title {
    display: none !important;
  }

  .topbar-date-range-filter {
    display: none !important;
  }

  .topbar-search-box {
    display: flex !important;
    flex: 1 1 auto !important;
    max-width: none !important;
    min-width: 0 !important;
  }

  .desktop-sidebar-toggle {
    display: none !important;
  }

  #btn-header-new-order {
    display: none !important;
  }

  .topbar-right-zone {
    gap: 5px !important;
    flex: 0 0 auto !important;
  }

  .topbar-desktop-only {
    display: none !important;
  }

  /* BARRA DE NAVEGACIÓN INFERIOR NATIVA ELEGANTE */
  .mobile-quick-actions-bar {
    display: none !important;
  }

  .mobile-bottom-nav {
    display: flex !important;
    position: fixed !important;
    bottom: 0 !important;
    left: 0 !important;
    right: 0 !important;
    z-index: 1000 !important;
    background: #10173e !important;
    border-top: 2px solid var(--renacer-gold) !important;
    box-shadow: 0 -4px 20px rgba(0, 0, 0, 0.4) !important;
    padding: 2px 4px calc(4px + env(safe-area-inset-bottom, 0px)) !important;
    width: 100% !important;
    max-width: 100vw !important;
    height: 58px !important;
    align-items: center !important;
    justify-content: space-around !important;
    box-sizing: border-box !important;
  }

  .bottom-nav-item {
    flex: 1 1 0 !important;
    min-width: 0 !important;
    display: flex !important;
    flex-direction: column !important;
    align-items: center !important;
    justify-content: center !important;
    padding: 4px 1px !important;
    gap: 2px !important;
    color: #94a3b8 !important;
    text-decoration: none !important;
    background: transparent !important;
    border: none !important;
    cursor: pointer !important;
    transition: all 0.15s ease !important;
  }

  .bottom-nav-item i {
    font-size: 16px !important;
  }

  .bottom-nav-item span {
    font-size: 9.5px !important;
    white-space: nowrap !important;
    overflow: hidden !important;
    text-overflow: ellipsis !important;
    max-width: 100% !important;
    font-weight: 700 !important;
  }

  .bottom-nav-item.active {
    color: var(--renacer-gold) !important;
  }

  /* BOTÓN CENTRAL DESTACADO + NUEVA ORDEN */
  .bottom-nav-item--center {
    position: relative !important;
    top: -12px !important;
    background: linear-gradient(135deg, #f5df00 0%, #eab308 100%) !important;
    color: #10173e !important;
    width: 48px !important;
    height: 48px !important;
    border-radius: 50% !important;
    flex: 0 0 48px !important;
    box-shadow: 0 4px 14px rgba(245, 223, 0, 0.45) !important;
    border: 3px solid #10173e !important;
    display: flex !important;
    align-items: center !important;
    justify-content: center !important;
    padding: 0 !important;
  }

  .bottom-nav-item--center i {
    font-size: 20px !important;
    color: #10173e !important;
    margin: 0 !important;
  }

  .bottom-nav-item--center span {
    display: none !important;
  }

  /* BARRA DE ADMINISTRADOR EN MÓVIL */
  .admin-context-bar {
    flex-direction: column !important;
    align-items: stretch !important;
    padding: 8px 10px !important;
  }

  .admin-context-actions {
    width: 100% !important;
    display: flex !important;
    gap: 4px !important;
    justify-content: space-between !important;
  }

  .admin-context-actions .btn {
    flex: 1 1 0 !important;
    min-width: 0 !important;
    padding: 5px 3px !important;
    font-size: 10.5px !important;
    text-align: center !important;
    justify-content: center !important;
  }

  /* TABLAS RESPONSIVAS CON DESPLAZAMIENTO HORIZONTAL INTERNO */
  .data-table-wrapper,
  .table-responsive,
  .ar-excel-table-wrap {
    width: 100% !important;
    max-width: 100% !important;
    overflow-x: auto !important;
    -webkit-overflow-scrolling: touch !important;
    display: block !important;
  }

  /* MODALES AJUSTADOS A PANTALLA MÓVIL Y SUPERIORES A LA BARRA INFERIOR */
  .modal-backdrop {
    position: fixed !important;
    inset: 0 !important;
    z-index: 99999 !important;
    padding: 0 !important;
    align-items: flex-end !important;
    background: rgba(10, 15, 36, 0.82) !important;
  }

  .modal-box,
  .modal-dialog {
    width: 100% !important;
    max-width: 100% !important;
    max-height: 94dvh !important;
    border-radius: 20px 20px 0 0 !important;
    margin: 0 !important;
    z-index: 100000 !important;
  }

  .modal-header {
    padding: 12px 14px !important;
  }

  .modal-header h3 {
    font-size: 14.5px !important;
  }

  .modal-body {
    padding: 12px !important;
    gap: 10px !important;
  }

  .modal-footer {
    padding: 12px 14px !important;
    flex-direction: column !important;
    gap: 8px !important;
    position: sticky !important;
    bottom: 0 !important;
    background: var(--bg-card) !important;
    box-shadow: 0 -4px 14px rgba(0, 0, 0, 0.45) !important;
    z-index: 100001 !important;
  }

  .modal-footer .btn {
    width: 100% !important;
    justify-content: center !important;
  }

  .kpi-value {
    font-size: 20px !important;
  }
}


/* ==========================================================================
   ACTUALIZACIÓN 2026: SIDEBAR TUULAPP / RENACER + LAYOUT INDUSTRIAL
   Inspirado en los bocetos oficiales de Jesús Andrade (WEB RENACER DISEÑO 1-4)
   ========================================================================== */

.renacer-workspace-layout {
  display: flex;
  height: 100vh;
  height: 100dvh;
  max-height: 100vh;
  max-height: 100dvh;
  width: 100%;
  max-width: 100vw;
  background-color: var(--bg-main);
  overflow-x: clip !important;
  overflow-y: hidden;
  box-sizing: border-box;
}

/* SIDEBAR LATERAL PERMANENTE (AZUL MOTOR CON BORDE ORO) */
.renacer-sidebar {
  width: 255px;
  min-width: 255px;
  background: linear-gradient(180deg, #10183f 0%, #0c1230 100%);
  border-right: 2.5px solid var(--renacer-gold);
  display: flex;
  flex-direction: column;
  position: sticky;
  top: 0;
  height: 100vh;
  height: 100dvh;
  max-height: 100dvh;
  min-height: 0;
  z-index: 120;
  padding: 16px 12px calc(16px + env(safe-area-inset-bottom, 0px));
  box-sizing: border-box;
  box-shadow: 4px 0 24px rgba(0, 0, 0, 0.4);
  transition: width 0.25s cubic-bezier(0.4, 0, 0.2, 1), min-width 0.25s cubic-bezier(0.4, 0, 0.2, 1);
}

.renacer-sidebar.renacer-sidebar--collapsed {
  width: 68px !important;
  min-width: 68px !important;
  padding: 14px 4px !important;
}

.renacer-sidebar.renacer-sidebar--collapsed .sidebar-brand-box {
  justify-content: center !important;
  padding: 4px 0 12px !important;
  gap: 0 !important;
  margin-bottom: 12px !important;
  width: 100% !important;
  overflow: hidden !important;
}

.renacer-sidebar.renacer-sidebar--collapsed .sidebar-logo-ring {
  width: 44px !important;
  height: 44px !important;
  margin: 0 auto !important;
  flex-shrink: 0 !important;
}

.renacer-sidebar.renacer-sidebar--collapsed .sidebar-brand-info {
  display: none !important;
  width: 0 !important;
  height: 0 !important;
  opacity: 0 !important;
  overflow: hidden !important;
  pointer-events: none !important;
}

.renacer-sidebar.renacer-sidebar--collapsed .sidebar-nav-btn-content span,
.renacer-sidebar.renacer-sidebar--collapsed .sidebar-badge-count,
.renacer-sidebar.renacer-sidebar--collapsed #cloud-sync-badge-label,
.renacer-sidebar.renacer-sidebar--collapsed .sidebar-text-hide {
  display: none !important;
}

.renacer-sidebar.renacer-sidebar--collapsed .sidebar-nav-btn {
  justify-content: center !important;
  padding: 12px 0 !important;
}

.renacer-sidebar.renacer-sidebar--collapsed .sidebar-nav-btn-content {
  justify-content: center !important;
}

.renacer-sidebar.renacer-sidebar--collapsed .sidebar-nav-btn-content i {
  font-size: 18px !important;
  margin: 0 !important;
}

.sidebar-brand-box {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 6px 8px 16px;
  border-bottom: 1.5px solid rgba(245, 223, 0, 0.25);
  margin-bottom: 16px;
  cursor: pointer;
  text-decoration: none;
}

.sidebar-logo-ring {
  width: 52px;
  height: 52px;
  border-radius: 50%;
  border: 2px solid var(--renacer-gold);
  padding: 2px;
  background: #182254;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  box-shadow: 0 0 14px rgba(245, 223, 0, 0.35);
  flex-shrink: 0;
}

.sidebar-logo {
  width: 100%;
  height: 100%;
  object-fit: cover;
  border-radius: 50%;
}

.sidebar-brand-info {
  display: flex;
  flex-direction: column;
}

.sidebar-brand-title {
  font-size: 17px;
  font-weight: 900;
  letter-spacing: 0.8px;
  color: #ffffff;
  line-height: 1.1;
}

.sidebar-brand-sub {
  font-size: 11px;
  font-weight: 800;
  color: var(--renacer-gold);
  letter-spacing: 1px;
  margin-top: 2px;
}

/* MENÚ VERTICAL DE NAVEGACIÓN */
.sidebar-nav-menu {
  display: flex;
  flex-direction: column;
  gap: 6px;
  flex: 1 1 auto;
  min-height: 0;
  overflow-y: auto;
  -webkit-overflow-scrolling: touch;
  padding-right: 2px;
}

.sidebar-nav-menu::-webkit-scrollbar {
  width: 3px;
}
.sidebar-nav-menu::-webkit-scrollbar-thumb {
  background: rgba(255, 255, 255, 0.15);
  border-radius: 4px;
}

.sidebar-nav-btn {
  display: flex;
  align-items: center;
  justify-content: space-between;
  width: 100%;
  padding: 10.5px 14px;
  border-radius: 12px;
  border: 1px solid transparent;
  background: transparent;
  color: #cbd5e1;
  font-size: 13.5px;
  font-weight: 700;
  cursor: pointer;
  transition: all 0.2s ease;
  text-align: left;
  text-decoration: none;
}

.sidebar-nav-btn:hover {
  background: rgba(255, 255, 255, 0.08);
  color: #ffffff;
  border-color: rgba(245, 223, 0, 0.2);
  transform: translateX(2px);
}

.sidebar-nav-btn.active {
  background: rgba(245, 223, 0, 0.14) !important;
  border: 1.5px solid var(--renacer-gold) !important;
  color: var(--renacer-gold) !important;
  font-weight: 900;
  box-shadow: 0 0 14px rgba(245, 223, 0, 0.2);
}

.sidebar-nav-btn-content {
  display: flex;
  align-items: center;
  gap: 11px;
}

.sidebar-nav-btn i {
  font-size: 15px;
  width: 20px;
  text-align: center;
}

.sidebar-badge-count {
  font-size: 11px;
  font-weight: 900;
  padding: 2px 8px;
  border-radius: 99px;
  background: rgba(245, 223, 0, 0.25);
  color: var(--renacer-gold);
}

/* PIE DE BARRA LATERAL CON SINCRONIZACIÓN */
.sidebar-bottom-status {
  padding-top: 14px;
  border-top: 1px solid rgba(255, 255, 255, 0.12);
}

.sidebar-sync-pill {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 9px 12px;
  border-radius: 10px;
  background: rgba(34, 197, 94, 0.15);
  border: 1px solid rgba(34, 197, 94, 0.45);
  color: #86efac;
  font-size: 12px;
  font-weight: 800;
  cursor: pointer;
  transition: all 0.2s;
}

.sidebar-sync-pill:hover {
  background: rgba(34, 197, 94, 0.25);
  transform: translateY(-1px);
}

/* VIEWPORT PRINCIPAL CON SCROLL VERTICAL FLUIDO (SOLUCIÓN DEFINITIVA DE CORTE EN ESCRITORIO Y IPHONE) */
.renacer-main-viewport {
  flex: 1 1 0%;
  display: flex;
  flex-direction: column;
  min-width: 0;
  min-height: 0;
  width: 100%;
  max-width: 100%;
  height: 100vh;
  height: 100dvh;
  max-height: 100vh;
  max-height: 100dvh;
  overflow-y: auto !important;
  overflow-x: clip !important;
  -webkit-overflow-scrolling: touch;
  scroll-behavior: smooth;
  background: var(--bg-main);
  box-sizing: border-box;
  padding-bottom: env(safe-area-inset-bottom, 0px);
}

/* TOPBAR INDUSTRIAL */
.renacer-main-topbar {
  position: sticky;
  top: 0;
  z-index: 100;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  padding: 8px 16px;
  background: linear-gradient(90deg, #10173e 0%, #15204d 100%);
  border-bottom: 2px solid var(--renacer-gold);
  box-shadow: 0 4px 18px rgba(0, 0, 0, 0.35);
  box-sizing: border-box;
  max-width: 100%;
  width: 100%;
  flex-wrap: nowrap;
}

.topbar-mobile-brand {
  display: none;
}

.topbar-left-zone {
  display: flex;
  align-items: center;
  gap: 10px;
  flex: 1 1 auto;
  min-width: 0;
  overflow: hidden;
}

.topbar-right-zone {
  display: flex;
  align-items: center;
  gap: 8px;
  flex: 0 0 auto;
}

.topbar-search-box {
  position: relative;
  flex: 1 1 200px;
  max-width: 320px;
  min-width: 120px;
}

.topbar-search-input {
  width: 100%;
  padding: 8px 14px 8px 34px;
  border-radius: 99px;
  border: 1px solid rgba(255, 255, 255, 0.2);
  background: rgba(255, 255, 255, 0.08);
  color: #fff;
  font-size: 12.5px;
  font-weight: 600;
  outline: none;
  transition: all 0.2s;
}

.topbar-search-input:focus {
  border-color: var(--renacer-gold);
  background: rgba(255, 255, 255, 0.14);
  box-shadow: 0 0 10px rgba(245, 223, 0, 0.25);
}

.topbar-search-box .search-icon {
  position: absolute;
  left: 12px;
  top: 50%;
  transform: translateY(-50%);
  color: #94a3b8;
  font-size: 13px;
}

.clear-search-btn {
  position: absolute;
  right: 10px;
  top: 50%;
  transform: translateY(-50%);
  background: transparent;
  border: none;
  color: #cbd5e1;
  font-size: 13px;
  cursor: pointer;
  padding: 4px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: color 0.15s;
}

.clear-search-btn:hover {
  color: #ef4444;
}

.topbar-date-range-filter {
  display: flex;
  align-items: center;
  gap: 6px;
  flex-shrink: 0;
  white-space: nowrap;
}

.date-pill {
  display: flex;
  align-items: center;
  gap: 5px;
  background: rgba(255, 255, 255, 0.08);
  border: 1px solid rgba(255, 255, 255, 0.18);
  padding: 4px 8px;
  border-radius: 8px;
  color: #cbd5e1;
  font-size: 11px;
  font-weight: 800;
  flex-shrink: 0;
  white-space: nowrap;
}

.date-pill input[type="date"] {
  background: transparent;
  border: none;
  color: #fff;
  font-size: 11px;
  font-family: inherit;
  font-weight: 700;
  outline: none;
  width: 90px;
  min-width: 0;
}

.btn-week-filter {
  background: rgba(245, 223, 0, 0.12);
  border: 1px solid rgba(245, 223, 0, 0.35);
  color: var(--renacer-gold);
  padding: 6px 12px;
  border-radius: 8px;
  font-size: 11.5px;
  font-weight: 800;
  cursor: pointer;
  white-space: nowrap;
  transition: all 0.2s;
}

.btn-week-filter:hover {
  background: var(--renacer-gold);
  color: #0f1638;
}

/* Dropdown Predictivo de Búsqueda Rápida de Servicios en Nueva Orden */
.budget-services-dropdown-list {
  position: absolute;
  top: calc(100% + 4px);
  left: 0;
  right: 0;
  background: var(--bg-card);
  border: 1.5px solid var(--renacer-gold);
  border-radius: 12px;
  max-height: 250px;
  overflow-y: auto;
  z-index: 1050;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.5);
}

.budget-service-item-pick {
  padding: 10px 14px;
  border-bottom: 1px solid var(--border-subtle);
  cursor: pointer;
  transition: background 0.15s ease;
}

.budget-service-item-pick:last-child {
  border-bottom: none;
}

.budget-service-item-pick:hover {
  background: rgba(245, 223, 0, 0.12);
}

.btn-topbar-action--gold {
  background: var(--renacer-gold);
  color: #0f1638;
  font-weight: 900;
  padding: 8px 16px;
  border-radius: 99px;
  border: none;
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 13px;
  cursor: pointer;
  box-shadow: 0 2px 10px rgba(245, 223, 0, 0.35);
  transition: all 0.2s;
  white-space: nowrap;
}

.btn-topbar-action--gold:hover {
  transform: translateY(-1px);
  box-shadow: 0 4px 14px rgba(245, 223, 0, 0.5);
}

.topbar-user-pill {
  display: flex;
  align-items: center;
  gap: 7px;
  padding: 6px 12px;
  border-radius: 99px;
  background: rgba(255, 255, 255, 0.08);
  border: 1px solid rgba(255, 255, 255, 0.18);
  color: #fff;
  font-size: 12.5px;
  font-weight: 800;
  cursor: pointer;
  white-space: nowrap;
}

.user-live-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #22c55e;
  box-shadow: 0 0 6px #22c55e;
}

.sidebar-mobile-toggle {
  display: none;
  background: transparent;
  border: none;
  color: #fff;
  font-size: 18px;
  cursor: pointer;
  padding: 6px;
}

/* BARRA DE FILTROS POR ESTADO ESTILO PÍLDORA (WEB RENACER DISEÑO 2) */
.renacer-filter-pill-bar {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 7px;
  margin-bottom: 16px;
  overflow-x: visible;
  padding-bottom: 2px;
}

.renacer-filter-pill-bar::-webkit-scrollbar {
  height: 4px;
}
.renacer-filter-pill-bar::-webkit-scrollbar-thumb {
  background: var(--border-color);
  border-radius: 4px;
}

.stage-pill-btn {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 8px 16px;
  border-radius: 99px;
  border: 1.5px solid var(--border-color);
  background: var(--bg-card);
  color: var(--text-secondary);
  font-size: 11.5px;
  font-weight: 800;
  text-transform: uppercase;
  cursor: pointer;
  white-space: nowrap;
  transition: all 0.2s;
}

.stage-pill-btn:hover {
  border-color: var(--renacer-navy);
  color: var(--renacer-navy);
}

.stage-pill-btn.active {
  background: #182254 !important;
  border-color: var(--renacer-gold) !important;
  color: var(--renacer-gold) !important;
  box-shadow: 0 2px 10px rgba(24, 34, 84, 0.35);
}

.stage-pill-btn .count-badge {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 20px;
  height: 20px;
  padding: 0 6px;
  border-radius: 99px;
  background: rgba(245, 223, 0, 0.2);
  color: var(--renacer-gold);
  font-size: 11px;
  font-weight: 900;
}

.stage-pill-reset {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  width: auto;
  height: 36px;
  padding: 6px 12px;
  border-radius: 999px;
  border: 1.5px solid var(--border-color);
  background: var(--bg-card);
  color: var(--text-muted);
  font-size: 12px;
  font-weight: 800;
  cursor: pointer;
  transition: all 0.2s;
  flex-shrink: 0;
  white-space: nowrap;
}

.stage-pill-reset:hover {
  background: rgba(239, 68, 68, 0.15);
  border-color: #ef4444;
  color: #ef4444;
}

.stage-pill-reset.active {
  background: rgba(245, 196, 0, 0.18);
  border-color: var(--renacer-gold, #f5c400);
  color: var(--gold-readable, #f5c400);
}
[data-theme="light"] .stage-pill-reset.active {
  background: #182254;
  border-color: #182254;
  color: #f5df00;
}

/* RESPONSIVE MÓVIL Y TABLET */
@media (max-width: 1080px) {
  .topbar-date-range-filter {
    display: none;
  }
}

@media (max-width: 900px) {
  .sidebar-mobile-toggle {
    display: block;
  }
  .renacer-sidebar {
    position: fixed;
    left: -275px;
    transition: left 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    top: 0;
    bottom: 0;
    height: 100vh;
    height: 100dvh;
    max-height: 100dvh;
    padding-top: calc(14px + env(safe-area-inset-top, 0px));
    padding-bottom: calc(18px + env(safe-area-inset-bottom, 0px));
    overflow-y: auto;
    -webkit-overflow-scrolling: touch;
  }
  .renacer-sidebar.mobile-open {
    left: 0;
  }
  .sidebar-session-panel,
  .sidebar-bottom-status {
    flex-shrink: 0;
  }
  .sidebar-session-actions {
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 6px;
    width: 100%;
  }
  .sidebar-mini-action {
    flex-direction: column;
    gap: 3px;
    padding: 8px 4px;
    font-size: 10px;
    line-height: 1.1;
    min-width: 0;
    overflow: hidden;
    -webkit-appearance: none;
    appearance: none;
  }
  .sidebar-mini-action i {
    font-size: 13px;
  }
}

/* BLINDAJE ESPECÍFICO PARA iOS / iPHONE SAFARI (0 impacto en Android y Escritorio) */
@supports (-webkit-touch-callout: none) {
  html,
  body {
    height: -webkit-fill-available;
  }
  .renacer-workspace-layout,
  .renacer-main-viewport {
    height: -webkit-fill-available;
    height: 100dvh;
    max-height: 100dvh;
  }
  .renacer-sidebar {
    height: -webkit-fill-available;
    height: 100dvh;
    max-height: 100dvh;
    padding-top: calc(14px + env(safe-area-inset-top, 0px));
    padding-bottom: calc(22px + env(safe-area-inset-bottom, 0px));
    overflow-y: auto;
    -webkit-overflow-scrolling: touch;
  }
  .renacer-sidebar .sidebar-brand-box,
  .renacer-sidebar .sidebar-session-panel,
  .renacer-sidebar .sidebar-bottom-status {
    flex-shrink: 0;
  }
  .sidebar-session-actions {
    grid-template-columns: repeat(3, minmax(0, 1fr)) !important;
    width: 100% !important;
  }
  .sidebar-mini-action {
    -webkit-appearance: none !important;
    appearance: none !important;
    min-width: 0 !important;
    flex-direction: column !important;
    gap: 3px !important;
    padding: 8px 3px !important;
    font-size: 10px !important;
    line-height: 1.15 !important;
    font-family: inherit !important;
  }
  .sidebar-session-user-btn,
  .sidebar-sync-pill,
  .sidebar-nav-btn {
    -webkit-appearance: none;
    appearance: none;
    font-family: inherit;
  }
  .modal-box,
  .renacer-modal-box {
    max-height: 88dvh !important;
    padding-bottom: env(safe-area-inset-bottom, 0px);
    -webkit-overflow-scrolling: touch;
  }
}

/* ============================================================================
   ESTILOS ADICIONALES: ACTUALIZACIÓN INTEGRAL RECTIFICADORA RENACER 2026
   ============================================================================ */

/* Botón de Huella Dactilar / Biométrico */
.btn--biometric {
  background: linear-gradient(135deg, rgba(245, 223, 0, 0.12) 0%, rgba(245, 223, 0, 0.04) 100%);
  border: 1.5px solid rgba(245, 223, 0, 0.45);
  color: var(--renacer-gold);
  font-weight: 800;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  cursor: pointer;
  transition: all 0.2s ease;
  padding: 11px 18px;
  border-radius: 12px;
}
.btn--biometric:hover {
  background: rgba(245, 223, 0, 0.2);
  border-color: var(--renacer-gold);
  transform: translateY(-1px);
}
.btn--biometric i {
  font-size: 16px;
}

/* Indicador de Notificaciones Push */
.push-status-dot {
  position: absolute;
  top: 4px;
  right: 4px;
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #22c55e;
  box-shadow: 0 0 8px #22c55e;
}

/* BARRA FLOTANTE DE ACCIONES RÁPIDAS MÓVILES (SR. ENRIQUE / JEFES) */
.mobile-quick-actions-bar {
  display: none !important;
}
.quick-action-pill {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 3px;
  padding: 8px 4px;
  border-radius: 10px;
  border: 1px solid rgba(255, 255, 255, 0.1);
  background: rgba(255, 255, 255, 0.05);
  color: #fff;
  font-size: 11px;
  font-weight: 800;
  cursor: pointer;
  transition: all 0.2s;
}
.quick-action-pill:active {
  transform: scale(0.96);
}
.quick-action-pill i {
  font-size: 14px;
}
.quick-action-pill--gold {
  background: rgba(245, 223, 0, 0.18);
  border-color: rgba(245, 223, 0, 0.5);
  color: #fde047;
}
.quick-action-pill--green {
  background: rgba(34, 197, 94, 0.18);
  border-color: rgba(34, 197, 94, 0.5);
  color: #4ade80;
}
.quick-action-pill--red {
  background: rgba(239, 68, 68, 0.18);
  border-color: rgba(239, 68, 68, 0.5);
  color: #f87171;
}
.quick-action-pill--blue {
  background: rgba(59, 130, 246, 0.18);
  border-color: rgba(59, 130, 246, 0.5);
  color: #60a5fa;
}

/* BANNER DE TASAS DE CAMBIO (BCV VS PARALELO / BINANCE P2P) */
.currency-rates-banner {
  background: linear-gradient(90deg, rgba(24, 34, 84, 0.85) 0%, rgba(15, 23, 42, 0.95) 100%);
  border: 1px solid rgba(245, 223, 0, 0.3);
  border-radius: 16px;
  padding: 12px 18px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 12px;
  box-shadow: 0 4px 18px rgba(0, 0, 0, 0.2);
}
.currency-rates-info {
  display: flex;
  align-items: center;
  gap: 16px;
  flex-wrap: wrap;
}
.currency-rate-box {
  display: flex;
  align-items: center;
  gap: 8px;
  background: rgba(255, 255, 255, 0.04);
  padding: 6px 12px;
  border-radius: 10px;
  border: 1px solid rgba(255, 255, 255, 0.08);
}
.currency-rate-label {
  font-size: 11px;
  font-weight: 800;
  color: #94a3b8;
  text-transform: uppercase;
}
.currency-rate-value {
  font-family: 'JetBrains Mono', monospace;
  font-size: 14.5px;
  font-weight: 900;
  color: #fde047;
}

/* CARDS DE KPIS FINANCIEROS Y ACTIVOS TOTALES */
.kpi-card--assets {
  background: linear-gradient(135deg, rgba(30, 58, 138, 0.4) 0%, rgba(15, 23, 42, 0.8) 100%);
  border: 1.5px solid rgba(59, 130, 246, 0.45);
}
.kpi-card--debt {
  background: linear-gradient(135deg, rgba(127, 29, 29, 0.3) 0%, rgba(15, 23, 42, 0.8) 100%);
  border: 1.5px solid rgba(239, 68, 68, 0.4);
}
.kpi-breakdown-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 11.5px;
  color: #cbd5e1;
  padding: 3px 0;
  border-bottom: 1px dashed rgba(255, 255, 255, 0.08);
}
.kpi-breakdown-row:last-child {
  border-bottom: none;
}
.kpi-sub-detail {
  font-size: 11.5px;
  color: #94a3b8;
  margin-top: 6px;
  line-height: 1.35;
}

/* BADGES DE GARANTÍA DE 1 AÑO */
.warranty-badge {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 4px 10px;
  border-radius: 99px;
  font-size: 11.5px;
  font-weight: 800;
  letter-spacing: 0.3px;
}
.warranty-badge--valid {
  background: rgba(34, 197, 94, 0.15);
  border: 1px solid rgba(34, 197, 94, 0.4);
  color: #4ade80;
}
.warranty-badge--expired {
  background: rgba(239, 68, 68, 0.15);
  border: 1px solid rgba(239, 68, 68, 0.4);
  color: #f87171;
}

/* CONMUTADOR DE VISTAS (TARJETAS VS LISTA COMPACTA) */
.view-mode-toggle-group {
  display: inline-flex;
  background: var(--bg-card);
  border: 1px solid var(--border-color);
  border-radius: 12px;
  padding: 3px;
  gap: 4px;
}
.view-mode-btn {
  padding: 6px 12px;
  border-radius: 9px;
  font-size: 12px;
  font-weight: 800;
  border: none;
  background: transparent;
  color: var(--text-muted);
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 6px;
  transition: all 0.2s;
}
.view-mode-btn.active {
  background: var(--renacer-navy);
  color: var(--renacer-gold);
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.25);
}

/* TABLA COMPACTA DE SEGUIMIENTO DE ÓRDENES (VISTA LISTA) */
.orders-compact-table {
  width: 100%;
  border-collapse: separate;
  border-spacing: 0;
  background: var(--bg-card);
  border: 1px solid var(--border-color);
  border-radius: 16px;
  overflow: hidden;
}
.orders-compact-table th {
  background: rgba(24, 34, 84, 0.6);
  padding: 12px 14px;
  font-size: 11.5px;
  font-weight: 900;
  text-transform: uppercase;
  color: #cbd5e1;
  border-bottom: 1.5px solid rgba(245, 223, 0, 0.25);
  text-align: left;
}
.orders-compact-table td {
  padding: 12px 14px;
  font-size: 12.5px;
  border-bottom: 1px solid var(--border-subtle);
  vertical-align: middle;
}
.orders-compact-table tr:hover td {
  background: rgba(245, 223, 0, 0.03);
}
[data-theme="light"] .orders-compact-table th {
  background: #182254;
  color: #ffffff;
  border-bottom: 2px solid #eab308;
}
[data-theme="light"] .orders-compact-table tr:hover td {
  background: #f8fafc;
}

/* WIDGET DE RECONCILIACIÓN Y REMUNERACIÓN DE SOCIOS / JEFES */
.partner-remun-card {
  background: var(--bg-card);
  border: 1.5px solid rgba(245, 223, 0, 0.25);
  border-radius: 16px;
  padding: 18px 20px;
  margin-bottom: 16px;
}
.partner-remun-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 10px;
  margin-bottom: 14px;
  padding-bottom: 10px;
  border-bottom: 1px solid var(--border-subtle);
}
.advance-badge {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 3px 8px;
  border-radius: 8px;
  background: rgba(239, 68, 68, 0.15);
  border: 1px solid rgba(239, 68, 68, 0.35);
  color: #f87171;
  font-size: 11px;
  font-weight: 800;
}

/* CONTENEDOR DE FOTO OBLIGATORIA DE LIQUIDACIÓN */
.photo-evidence-capture {
  background: rgba(255, 255, 255, 0.03);
  border: 2px dashed rgba(245, 223, 0, 0.35);
  border-radius: 14px;
  padding: 16px;
  text-align: center;
  margin-top: 10px;
}
.photo-evidence-capture.has-photo {
  border-style: solid;
  border-color: #22c55e;
  background: rgba(34, 197, 94, 0.05);
}
.photo-preview-box {
  max-width: 220px;
  max-height: 160px;
  margin: 10px auto 0;
  border-radius: 10px;
  overflow: hidden;
  border: 1px solid var(--border-color);
}
.photo-preview-box img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

/* ============================================================================
   OPTIMIZACIONES VISUALES Y FLUIDEZ (RESPONSIVE CLIENTES, CATÁLOGO Y ÓRDENES)
   ============================================================================ */

/* Contenedor de órdenes cuando hay 1 sola orden (evita 75% de espacio vacío a la derecha) */
.orders-grid--single {
  grid-template-columns: minmax(360px, 680px) !important;
}

@media (max-width: 768px) {
  .orders-grid--single {
    grid-template-columns: 1fr !important;
  }
}

/* Directorio de Clientes: Separación clara entre Desktop (Tabla) y Mobile (Tarjetas) */
.clients-desktop-view {
  display: block;
}
.clients-mobile-view {
  display: none;
}

@media (max-width: 820px) {
  .clients-desktop-view {
    display: none !important;
  }
  .clients-mobile-view {
    display: flex !important;
    flex-direction: column;
    gap: 12px;
  }
}

/* Tarjeta individual de cliente en móviles (100% fluida, sin cortes) */
.client-mobile-card {
  background: var(--bg-card);
  border: 1.5px solid var(--border-subtle);
  border-radius: 16px;
  padding: 14px 16px;
  display: flex;
  flex-direction: column;
  gap: 10px;
  box-shadow: var(--shadow-sm);
  transition: transform 0.15s ease, border-color 0.15s ease;
}
.client-mobile-card:hover {
  border-color: rgba(245, 223, 0, 0.4);
}
.client-mobile-card__header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 8px;
}
.client-mobile-card__title {
  font-size: 15px;
  font-weight: 900;
  color: var(--text-main);
  line-height: 1.25;
}
.client-mobile-card__doc {
  font-size: 12px;
  font-family: 'JetBrains Mono', monospace;
  color: var(--renacer-gold);
  font-weight: 700;
  margin-top: 2px;
}
.client-mobile-card__meta {
  display: flex;
  flex-direction: column;
  gap: 6px;
  font-size: 12px;
  color: var(--text-secondary);
}
.client-mobile-card__contact-row {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}
.client-mobile-card__balance-box {
  background: var(--bg-subtle);
  border-radius: 10px;
  padding: 8px 12px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-family: 'JetBrains Mono', monospace;
  font-size: 12px;
  border: 1px solid var(--border-subtle);
}
.client-mobile-card__actions {
  display: flex;
  gap: 8px;
  justify-content: flex-end;
  padding-top: 8px;
  border-top: 1px solid var(--border-subtle);
}

/* Catálogo de Servicios Full Width */
.catalog-full-card {
  background: var(--bg-card);
  border: 1.5px solid var(--border-subtle);
  border-radius: 16px;
  padding: 18px 20px;
  margin-bottom: 20px;
  box-shadow: var(--shadow-sm);
}

/* Compact Admin Bar */
.admin-context-bar {
  padding: 8px 14px;
  margin-bottom: 12px;
  border-radius: 12px;
  max-width: 100%;
  box-sizing: border-box;
}
@media (max-width: 640px) {
  .admin-context-bar {
    flex-direction: column;
    align-items: flex-start;
    gap: 8px;
  }
  .admin-context-actions {
    width: 100%;
    justify-content: flex-start;
  }
}

/* ============================================================================
   LIGHTBOX FOTOGRÁFICO FULL-SCREEN HD/4K (INSPECCIÓN VISUAL PROFESIONAL)
   ============================================================================ */
.photo-lightbox-backdrop {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  background: rgba(4, 7, 24, 0.96);
  backdrop-filter: blur(14px);
  z-index: 99999;
  display: flex;
  flex-direction: column;
  user-select: none;
  animation: fadeInLightbox 0.2s ease-out;
}

@keyframes fadeInLightbox {
  from { opacity: 0; }
  to { opacity: 1; }
}

.photo-lightbox-toolbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 10px 18px;
  background: rgba(16, 23, 62, 0.9);
  border-bottom: 1.5px solid rgba(245, 223, 0, 0.3);
  color: #fff;
  z-index: 10;
  gap: 10px;
  flex-wrap: wrap;
}

.photo-lightbox-title {
  font-size: 13.5px;
  font-weight: 800;
  color: #fff;
  display: flex;
  align-items: center;
  gap: 8px;
}

.photo-lightbox-controls {
  display: flex;
  align-items: center;
  gap: 6px;
  flex-wrap: wrap;
}

.lightbox-btn {
  background: rgba(255, 255, 255, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.2);
  color: #fff;
  padding: 5px 10px;
  border-radius: 8px;
  font-size: 12px;
  font-weight: 700;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  gap: 5px;
  transition: all 0.15s ease;
}

.lightbox-btn:hover {
  background: rgba(245, 223, 0, 0.2);
  border-color: var(--renacer-gold);
  color: var(--renacer-gold);
}

.lightbox-btn--close {
  background: rgba(239, 68, 68, 0.25);
  border-color: rgba(239, 68, 68, 0.5);
  color: #fca5a5;
}

.lightbox-btn--close:hover {
  background: #dc2626;
  color: #fff;
}

.photo-lightbox-viewport {
  flex: 1;
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  cursor: grab;
}

.photo-lightbox-viewport:active {
  cursor: grabbing;
}

.photo-lightbox-img {
  max-width: 90vw;
  max-height: 82vh;
  object-fit: contain;
  transition: transform 0.2s cubic-bezier(0.2, 0, 0.2, 1);
  border-radius: 8px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.8);
  transform-origin: center center;
}

/* Reproductor Multimedia de Videos (v54.3) */
.video-thumb-wrap {
  position: relative;
  display: block;
  overflow: hidden;
  background: #0b1120;
  cursor: pointer;
}
.video-thumb-wrap img,
.video-thumb-wrap video {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  opacity: 0.9;
  pointer-events: none;
}
.video-play-overlay {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(180deg, rgba(15, 23, 42, 0.15) 0%, rgba(15, 23, 42, 0.55) 100%);
  pointer-events: none;
}
.video-play-circle {
  width: 44px;
  height: 44px;
  border-radius: 50%;
  background: rgba(24, 34, 84, 0.88);
  border: 2px solid #f5df00;
  color: #f5df00;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 16px;
  padding-left: 3px;
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.55);
  transition: transform 0.18s ease;
}
.video-thumb-wrap:hover .video-play-circle {
  transform: scale(1.1);
}
.video-thumb-wrap--sm .video-play-circle {
  width: 28px;
  height: 28px;
  font-size: 11px;
  padding-left: 2px;
  border-width: 1.5px;
}
.video-thumb-wrap--xs .video-play-circle {
  width: 20px;
  height: 20px;
  font-size: 8.5px;
  padding-left: 1px;
  border-width: 1px;
}
.video-badge-pill {
  position: absolute;
  top: 6px;
  left: 6px;
  z-index: 3;
  background: rgba(220, 38, 38, 0.92);
  color: #ffffff;
  font-size: 9.5px;
  font-weight: 900;
  letter-spacing: 0.4px;
  padding: 2px 6px;
  border-radius: 5px;
  display: inline-flex;
  align-items: center;
  gap: 3px;
  pointer-events: none;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.45);
}
.video-thumb-wrap--sm .video-badge-pill {
  font-size: 8px;
  padding: 1px 4px;
  top: 4px;
  left: 4px;
}
.video-thumb-wrap--xs .video-badge-pill {
  display: none;
}
.photo-lightbox-video-wrap {
  width: min(92vw, 960px);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
}
.photo-lightbox-video-frame {
  width: 100%;
  height: min(74vh, 540px);
  border: 2px solid rgba(245, 223, 0, 0.45);
  border-radius: 12px;
  background: #000000;
  box-shadow: 0 12px 42px rgba(0, 0, 0, 0.85);
}
.photo-lightbox-video {
  max-width: 92vw;
  max-height: 76vh;
  border-radius: 12px;
  border: 2px solid rgba(245, 223, 0, 0.45);
  background: #000000;
  box-shadow: 0 12px 42px rgba(0, 0, 0, 0.85);
}
.video-drive-note {
  font-size: 11.5px;
  color: #cbd5e1;
  background: rgba(15, 23, 42, 0.78);
  border: 1px solid rgba(148, 163, 184, 0.28);
  padding: 6px 12px;
  border-radius: 999px;
  text-align: center;
  display: inline-flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
  justify-content: center;
}

.lightbox-nav-arrow {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  width: 44px;
  height: 44px;
  border-radius: 50%;
  background: rgba(16, 23, 62, 0.75);
  border: 1.5px solid var(--renacer-gold);
  color: var(--renacer-gold);
  font-size: 18px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  z-index: 10;
  transition: all 0.2s ease;
}

.lightbox-nav-arrow:hover {
  background: var(--renacer-gold);
  color: #0f1638;
  transform: translateY(-50%) scale(1.1);
}

.lightbox-nav-arrow--prev {
  left: 18px;
}

.lightbox-nav-arrow--next {
  right: 18px;
}

/* Adaptación del Topbar para evitar Scroll Horizontal en Laptops (1024px - 1366px) */
@media (max-width: 1366px) {
  .topbar-search-box {
    max-width: 200px;
    min-width: 130px;
  }
  .date-pill input[type="date"] {
    width: 95px !important;
    min-width: 88px !important;
  }
  .date-pill {
    padding: 3px 6px !important;
    font-size: 10.5px !important;
  }
  .btn-week-filter {
    padding: 5px 8px !important;
    font-size: 10.5px !important;
  }
  .btn-topbar-action--gold {
    padding: 6px 12px !important;
    font-size: 12px !important;
  }
}

@media (max-width: 1250px) {
  .topbar-date-range-filter {
    display: none !important;
  }
}

/* ==========================================================================
   OPTIMIZACIÓN RESPONSIVA MÓVIL TOTAL (< 768px)
   Elimina solapamientos en cabecera y colisión con barra inferior
   ========================================================================== */
@media (max-width: 768px) {
  html, body {
    overflow-x: hidden !important;
    width: 100vw !important;
    max-width: 100vw !important;
  }

  .renacer-workspace-layout {
    overflow-x: hidden !important;
    width: 100vw !important;
    max-width: 100vw !important;
  }

  .renacer-main-viewport {
    overflow-x: hidden !important;
    width: 100% !important;
    max-width: 100% !important;
    min-width: 0 !important;
  }

  .renacer-main-topbar {
    padding: 6px 10px !important;
    gap: 6px !important;
    justify-content: space-between !important;
    flex-wrap: nowrap !important;
    height: 54px !important;
    box-sizing: border-box !important;
  }

  .topbar-left-zone {
    display: flex !important;
    align-items: center !important;
    gap: 6px !important;
    flex: 1 1 auto !important;
    min-width: 0 !important;
    overflow: visible !important;
  }

  .sidebar-mobile-toggle {
    display: flex !important;
    align-items: center !important;
    justify-content: center !important;
    width: 34px !important;
    height: 34px !important;
    flex-shrink: 0 !important;
    border-radius: 8px !important;
    background: rgba(255, 255, 255, 0.08) !important;
    border: 1px solid rgba(245, 223, 0, 0.3) !important;
    color: var(--renacer-gold) !important;
    font-size: 15px !important;
    cursor: pointer !important;
  }

  .topbar-mobile-brand {
    display: flex !important;
    align-items: center !important;
    gap: 0 !important;
    flex-shrink: 0 !important;
  }

  .topbar-mobile-logo {
    width: 32px !important;
    height: 32px !important;
    border-radius: 50% !important;
    border: 1.5px solid var(--renacer-gold) !important;
    object-fit: cover !important;
  }

  .topbar-mobile-title {
    display: none !important;
  }

  /* Barra de búsqueda SIEMPRE visible en vista móvil (v43 - Jesús Andrade) */
  .topbar-search-box {
    display: flex !important;
    align-items: center !important;
    flex: 1 1 auto !important;
    max-width: none !important;
    min-width: 0 !important;
  }

  .topbar-search-input {
    padding: 6px 28px 6px 30px !important;
    font-size: 12.5px !important;
    height: 34px !important;
  }

  .topbar-search-box .search-icon {
    left: 10px !important;
    font-size: 12px !important;
  }

  .topbar-date-range-filter {
    display: none !important;
  }

  .desktop-sidebar-toggle {
    display: none !important;
  }

  #btn-header-new-order {
    display: none !important;
  }

  /* La campana de Bitácoras permanece visible en móvil; info de sesión va dentro del menú lateral arriba de Sheets Conectado */
  #btn-push-notifications {
    display: flex !important;
  }

  .topbar-desktop-only {
    display: none !important;
  }

  .topbar-right-zone {
    display: flex !important;
    align-items: center !important;
    gap: 5px !important;
    flex: 0 0 auto !important;
  }

  .control-btn-circle {
    width: 34px !important;
    height: 34px !important;
    font-size: 13px !important;
  }

  /* Barra de Navegación Inferior Limpia Sin Docks Superpuestos */
  .mobile-quick-actions-bar {
    display: none !important;
  }

  .mobile-bottom-nav {
    display: flex !important;
    position: fixed !important;
    bottom: 0 !important;
    left: 0 !important;
    right: 0 !important;
    z-index: 9999 !important;
    height: 58px !important;
    background: #10173e !important;
    border-top: 2px solid var(--renacer-gold) !important;
    box-shadow: 0 -4px 20px rgba(0, 0, 0, 0.4) !important;
    padding: 2px 4px calc(2px + env(safe-area-inset-bottom, 0px)) !important;
    align-items: center !important;
    justify-content: space-around !important;
    box-sizing: border-box !important;
  }

  .main-workspace {
    padding: 10px 8px 78px !important;
    width: 100% !important;
    max-width: 100vw !important;
    overflow-x: hidden !important;
    box-sizing: border-box !important;
  }

  .data-table-wrapper {
    width: 100% !important;
    max-width: 100% !important;
    overflow-x: auto !important;
    -webkit-overflow-scrolling: touch !important;
  }
}

/* ============================================================================
   PANEL DEL TÉCNICO: 1 MASTER CARD POR TAPA / TROQUEL (FEEDBACK JESÚS ANDRADE)
   Checklist base, transparente y unificado por pieza física
   ============================================================================ */
.worker-tapa-card {
  background: var(--bg-card);
  border: 1.5px solid var(--border-subtle);
  border-radius: 16px;
  margin-bottom: 20px;
  overflow: hidden;
  box-shadow: var(--shadow-sm);
  transition: all 0.2s ease;
}

.worker-tapa-card:hover {
  border-color: rgba(245, 223, 0, 0.4);
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.15);
}

.worker-tapa-card--done {
  border-color: rgba(34, 197, 94, 0.5) !important;
  background: linear-gradient(180deg, var(--bg-card) 0%, rgba(34, 197, 94, 0.04) 100%);
}

.worker-tapa-card--rejected {
  border: 2px solid #dc2626 !important;
}

.worker-tapa-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 14px;
  padding: 16px 20px;
  background: var(--bg-card-header, rgba(255, 255, 255, 0.03));
  border-bottom: 1.5px solid var(--border-subtle);
}

.worker-tapa-brand {
  display: flex;
  align-items: center;
  gap: 12px;
  flex-wrap: wrap;
}

.worker-tapa-title {
  font-size: 16px;
  font-weight: 900;
  color: var(--text-main);
}

.worker-tapa-meta {
  font-size: 12px;
  color: var(--text-muted);
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
  margin-top: 3px;
}

.worker-tapa-comm-box {
  text-align: right;
  display: flex;
  flex-direction: column;
  align-items: flex-end;
}

.worker-comm-caption {
  font-size: 10px;
  font-weight: 800;
  color: var(--text-muted);
  letter-spacing: 0.5px;
}

.worker-comm-total {
  font-family: 'JetBrains Mono', monospace;
  font-size: 22px;
  font-weight: 900;
  color: #16a34a;
}

.worker-comm-status-pill {
  font-size: 11px;
  font-weight: 800;
  color: #d97706;
  background: rgba(245, 196, 0, 0.12);
  padding: 2px 8px;
  border-radius: 99px;
  border: 1px solid rgba(245, 196, 0, 0.35);
  margin-top: 2px;
}

.worker-comm-status-pill.comm-status--full {
  background: rgba(34, 197, 94, 0.12);
  color: #16a34a;
  border-color: rgba(34, 197, 94, 0.4);
}

.worker-tapa-qc-alert {
  margin: 12px 18px 0;
  background: rgba(220, 38, 38, 0.12);
  border: 1.5px solid #dc2626;
  color: #dc2626;
  padding: 10px 14px;
  border-radius: 10px;
  font-size: 12.5px;
  font-weight: 800;
  display: flex;
  align-items: center;
  gap: 10px;
}

.worker-tapa-photos-strip {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 10px;
  padding: 12px 18px;
  background: var(--bg-subtle, rgba(0, 0, 0, 0.02));
  border-bottom: 1px solid var(--border-subtle);
}

.worker-photo-pill {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 8px 12px;
  border-radius: 12px;
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  cursor: pointer;
  transition: all 0.2s;
}

.worker-photo-pill:hover {
  transform: translateY(-1px);
  border-color: var(--renacer-gold);
}

.worker-photo-pill--spares {
  background: rgba(245, 196, 0, 0.05);
  border-color: rgba(245, 196, 0, 0.3);
}

.worker-photo-thumb {
  width: 58px;
  height: 48px;
  border-radius: 8px;
  object-fit: cover;
  flex-shrink: 0;
  border: 1px solid var(--border-subtle);
}

.worker-photo-thumb-empty {
  width: 58px;
  height: 48px;
  border-radius: 8px;
  background: rgba(0, 0, 0, 0.06);
  display: grid;
  place-items: center;
  color: var(--text-muted);
  flex-shrink: 0;
}

.worker-photo-info {
  display: flex;
  flex-direction: column;
  font-size: 12px;
  min-width: 0;
}

.worker-photo-info strong {
  color: var(--text-main);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.worker-photo-info span {
  font-size: 11px;
  color: var(--text-muted);
}

.worker-tapa-progress-bar-wrap {
  padding: 12px 18px 6px;
}

.worker-progress-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 6px;
}

.worker-progress-track {
  height: 6px;
  background: var(--bg-subtle, rgba(255, 255, 255, 0.1));
  border-radius: 99px;
  overflow: hidden;
}

.worker-progress-fill {
  height: 100%;
  transition: width 0.3s ease;
  border-radius: 99px;
}

/* LISTICA BASE (CHECKLIST INTEGRADO) */
.worker-subtasks-checklist {
  padding: 10px 18px;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.worker-checklist-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 12px;
  padding: 12px 14px;
  border-radius: 12px;
  border: 1.5px solid var(--border-subtle);
  background: var(--bg-card);
  transition: all 0.2s;
}

.worker-checklist-row:hover {
  background: var(--bg-hover, rgba(255, 255, 255, 0.03));
}

.checklist-row--active {
  border-color: rgba(2, 132, 199, 0.6) !important;
  background: rgba(2, 132, 199, 0.06) !important;
  box-shadow: 0 2px 12px rgba(2, 132, 199, 0.15);
}

.checklist-row--paused {
  border-color: rgba(245, 158, 11, 0.5) !important;
  background: rgba(245, 158, 11, 0.06) !important;
}

.checklist-row--done {
  border-color: rgba(34, 197, 94, 0.4) !important;
  background: rgba(34, 197, 94, 0.04) !important;
}

.checklist-row-left {
  display: flex;
  align-items: center;
  gap: 12px;
  flex: 1;
  min-width: 240px;
}

.checklist-index-badge {
  width: 28px;
  height: 28px;
  border-radius: 8px;
  background: var(--bg-subtle, rgba(255, 255, 255, 0.1));
  color: var(--text-muted);
  font-weight: 900;
  font-size: 12px;
  display: grid;
  place-items: center;
  flex-shrink: 0;
  font-family: 'JetBrains Mono', monospace;
}

.checklist-index-badge.badge--active {
  background: #0284c7;
  color: #fff;
}

.checklist-index-badge.badge--done {
  background: #16a34a;
  color: #fff;
}

.checklist-desc-wrap {
  display: flex;
  flex-direction: column;
  gap: 4px;
  min-width: 0;
}

.checklist-subtask-name {
  font-size: 14.5px;
  font-weight: 800;
  color: var(--text-main);
}

.checklist-subtask-meta {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
  font-size: 11.5px;
}

.checklist-comm-tag {
  font-family: 'JetBrains Mono', monospace;
  font-weight: 900;
  color: #16a34a;
  background: rgba(34, 197, 94, 0.12);
  padding: 1px 6px;
  border-radius: 6px;
  border: 1px solid rgba(34, 197, 94, 0.3);
}

.checklist-substate-pill {
  font-weight: 800;
  padding: 1px 7px;
  border-radius: 6px;
  font-size: 11px;
}

.substate--pendiente {
  background: rgba(245, 196, 0, 0.12);
  color: #d97706;
  border: 1px solid rgba(245, 196, 0, 0.35);
}

.substate--empezado {
  background: rgba(2, 132, 199, 0.15);
  color: #0284c7;
  border: 1px solid rgba(2, 132, 199, 0.4);
}

.substate--pausado {
  background: rgba(239, 68, 68, 0.12);
  color: #dc2626;
  border: 1px solid rgba(239, 68, 68, 0.35);
}

.substate--terminado {
  background: rgba(34, 197, 94, 0.12);
  color: #15803d;
  border: 1px solid rgba(34, 197, 94, 0.35);
}

.checklist-stopwatch {
  font-family: 'JetBrains Mono', monospace;
  font-weight: 800;
  color: var(--text-muted);
}

.checklist-stopwatch.stopwatch--live {
  color: #0284c7;
  font-weight: 900;
}

.checklist-row-actions {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-shrink: 0;
}

.checklist-btn-action {
  padding: 7px 14px !important;
  font-size: 12.5px !important;
  font-weight: 800 !important;
  border-radius: 8px !important;
}

.checklist-finished-pill {
  display: flex;
  align-items: center;
  gap: 8px;
  background: rgba(34, 197, 94, 0.12);
  border: 1px solid rgba(34, 197, 94, 0.35);
  padding: 4px 10px;
  border-radius: 8px;
}

.checklist-finish-photo {
  width: 44px;
  height: 34px;
  border-radius: 6px;
  object-fit: cover;
  border: 1.5px solid #16a34a;
  cursor: pointer;
  transition: transform 0.15s;
}

.checklist-finish-photo:hover {
  transform: scale(1.08);
}

.worker-tapa-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 12px;
  padding: 12px 18px;
  background: var(--bg-subtle, rgba(0, 0, 0, 0.02));
  border-top: 1px solid var(--border-subtle);
  font-size: 12px;
}

.worker-other-tasks {
  color: var(--text-muted);
  display: flex;
  align-items: center;
  gap: 8px;
  flex: 1;
  min-width: 220px;
}

.worker-other-tasks i {
  color: var(--renacer-gold);
}

.worker-footer-btns {
  display: flex;
  align-items: center;
  gap: 8px;
}




/* ==========================================================================
   ACTUALIZACIONES 2026: DISEÑO 2 JESÚS ANDRADE, ASISTENCIA QR Y PLANILLA EXCEL
   ========================================================================== */

/* Botón Modificar en cabecera de orden */
.btn-edit-order {
  background: linear-gradient(135deg, #f5c400 0%, #eab308 100%) !important;
  color: #0f1638 !important;
  font-weight: 900 !important;
  border: 1px solid #d97706 !important;
  transition: all 0.2s ease;
}

.btn-edit-order:hover {
  transform: translateY(-1px);
  box-shadow: 0 4px 10px rgba(245, 196, 0, 0.4);
}

/* Kiosco de Asistencia con QR Dinámico */
.attendance-kiosk-wrapper {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 20px;
  text-align: center;
}

.attendance-qr-card {
  background: #ffffff;
  padding: 20px;
  border-radius: 20px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.25);
  display: inline-block;
  margin: 16px 0;
  border: 4px solid var(--renacer-gold, #f5c400);
}

.attendance-qr-card #kiosk-qr-canvas canvas,
.attendance-qr-card #kiosk-qr-canvas img {
  display: block;
  margin: 0 auto;
  border-radius: 8px;
}

.qr-countdown-badge {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  background: rgba(2, 132, 199, 0.12);
  color: #0284c7;
  padding: 8px 16px;
  border-radius: 999px;
  font-family: 'JetBrains Mono', monospace;
  font-weight: 800;
  font-size: 14px;
  border: 1.5px solid rgba(2, 132, 199, 0.3);
}

.qr-countdown-badge.warning {
  background: rgba(239, 68, 68, 0.12);
  color: #ef4444;
  border-color: rgba(239, 68, 68, 0.3);
}

/* Escáner de Técnico con Cámara */
.attendance-scanner-box {
  width: 100%;
  max-width: 440px;
  margin: 0 auto;
  border-radius: 16px;
  overflow: hidden;
  border: 3px solid var(--renacer-gold, #f5c400);
  background: #000;
}

/* Estilos de Impresión de la Hoja de Servicio (Planilla / Formato Tabla) */
@media print {
  body * {
    visibility: hidden;
  }
  #print-service-sheet-root, #print-service-sheet-root * {
    visibility: visible;
  }
  #print-service-sheet-root {
    position: absolute;
    left: 0;
    top: 0;
    width: 100%;
    margin: 0;
    padding: 20px;
    background: #ffffff !important;
    color: #000000 !important;
  }
  .no-print {
    display: none !important;
  }
}
/* Tarjetas de Trabajador en el Kiosco de Asistencia (Acceso por Perfil sin Teléfono) */
.kiosk-worker-card-btn {
  background: var(--bg-subtle, rgba(255, 255, 255, 0.05));
  border: 1.5px solid var(--border-color, rgba(255, 255, 255, 0.1));
  border-radius: 12px;
  padding: 10px 14px;
  text-align: left;
  cursor: pointer;
  transition: all 0.2s ease;
  width: 100%;
}

.kiosk-worker-card-btn:hover {
  border-color: var(--renacer-gold, #f5c400);
  background: rgba(245, 196, 0, 0.08);
  transform: translateY(-1px);
}

@media (max-width: 768px) {
  .kiosk-grid-responsive {
    grid-template-columns: 1fr !important;
  }
}

/* SweetAlert2 por encima de cualquier modal o backdrop */
.swal2-container {
  z-index: 200000 !important;
}

/* ==================== V31: BADGES DE TROQUEL CLICABLES E INTERACTIVOS ==================== */
.btn-troquel-clickable {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  background: rgba(245, 196, 0, 0.14);
  color: #fde047 !important;
  border: 1px solid rgba(245, 196, 0, 0.45);
  padding: 3px 9px;
  border-radius: 8px;
  font-family: 'JetBrains Mono', monospace;
  font-size: 11.5px;
  font-weight: 800;
  cursor: pointer;
  transition: all 0.2s cubic-bezier(0.16, 1, 0.3, 1);
  text-decoration: none;
  vertical-align: middle;
}

.btn-troquel-clickable:hover {
  background: var(--renacer-gold, #f5c400);
  color: #0c122c !important;
  border-color: var(--renacer-gold, #f5c400);
  transform: translateY(-1.5px);
  box-shadow: 0 4px 12px rgba(245, 196, 0, 0.4);
}

.btn-troquel-clickable:active {
  transform: scale(0.97);
}

[data-theme="light"] .btn-troquel-clickable {
  background: #fef3c7;
  color: #78350f !important;
  border: 1.5px solid #d97706;
}
[data-theme="light"] .btn-troquel-clickable:hover {
  background: #f5c400;
  color: #0c122c !important;
  border-color: #b45309;
}
[data-theme="light"] .clean-card-top-bar .btn-troquel-clickable {
  background: rgba(245, 196, 0, 0.16);
  color: #fde047 !important;
  border: 1px solid rgba(245, 196, 0, 0.55);
}
[data-theme="light"] .clean-card-top-bar .btn-troquel-clickable:hover {
  background: #f5c400;
  color: #0c122c !important;
  border-color: #f5c400;
}

/* Resaltado interactivo de tarjeta al saltar desde Kanban / Ficha / Troquel (v56.0) */
.renacer-order-card,
.order-clean-card {
  scroll-margin-top: 90px;
  scroll-margin-bottom: 112px;
}

.highlight-pulse {
  position: relative;
  z-index: 6;
  animation: renacerOrderPulse 1.9s cubic-bezier(0.22, 1, 0.36, 1) 1;
  border-color: var(--renacer-gold, #f5df00) !important;
  outline: 2.5px solid rgba(245, 223, 0, 0.92);
  outline-offset: 2px;
}

tr.highlight-pulse {
  background: rgba(245, 223, 0, 0.16) !important;
}

@keyframes renacerOrderPulse {
  0% {
    transform: scale(0.992);
    box-shadow: 0 0 0 0 rgba(245, 223, 0, 0.88), 0 0 0 0 rgba(245, 158, 11, 0.55);
  }
  22% {
    transform: scale(1.016);
    box-shadow: 0 0 0 8px rgba(245, 223, 0, 0.36), 0 14px 36px rgba(245, 196, 0, 0.55);
  }
  52% {
    transform: scale(1.005);
    box-shadow: 0 0 0 14px rgba(245, 223, 0, 0.08), 0 10px 28px rgba(245, 196, 0, 0.38);
  }
  74% {
    transform: scale(1.01);
    box-shadow: 0 0 0 6px rgba(245, 223, 0, 0.28), 0 12px 30px rgba(245, 196, 0, 0.42);
  }
  100% {
    transform: scale(1);
    box-shadow: 0 0 0 0 rgba(245, 223, 0, 0), 0 4px 16px rgba(245, 196, 0, 0.12);
  }
}

/* ==================== V31: CUENTAS POR COBRAR - PESTAÑAS Y TARJETAS EJECUTIVAS ==================== */
.ar-tabs-nav {
  display: flex;
  gap: 8px;
  margin-bottom: 18px;
  background: rgba(15, 23, 42, 0.6);
  padding: 6px;
  border-radius: 14px;
  border: 1px solid var(--border-color, rgba(255, 255, 255, 0.1));
  flex-wrap: wrap;
}

.ar-tab-btn {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 9px 18px;
  border-radius: 10px;
  border: none;
  background: transparent;
  color: var(--text-muted, #94a3b8);
  font-weight: 800;
  font-size: 13px;
  cursor: pointer;
  transition: all 0.2s ease;
}

.ar-tab-btn:hover {
  color: #fff;
  background: rgba(255, 255, 255, 0.05);
}

.ar-tab-btn.active {
  background: var(--renacer-gold, #f5c400);
  color: #0b112c !important;
  box-shadow: 0 4px 14px rgba(245, 196, 0, 0.35);
}

.ar-client-card {
  background: var(--bg-card, #131d47);
  border: 1px solid var(--border-color, rgba(255, 255, 255, 0.1));
  border-radius: 18px;
  margin-bottom: 20px;
  overflow: hidden;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.2);
}

.ar-client-header {
  padding: 16px 20px;
  background: rgba(255, 255, 255, 0.03);
  border-bottom: 1px solid var(--border-subtle, rgba(255, 255, 255, 0.06));
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 12px;
}

.ar-order-strip {
  padding: 14px 20px;
  border-bottom: 1px solid var(--border-subtle, rgba(255, 255, 255, 0.04));
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 14px;
  transition: background 0.15s ease;
}

.ar-order-strip:last-child {
  border-bottom: none;
}

.ar-order-strip:hover {
  background: rgba(255, 255, 255, 0.02);
}

/* ==================== PERSONALIZADOR DE TEXTOS CON PESTAÑAS Y LIVE PREVIEW (JESÚS ANDRADE) ==================== */
.cust-tabs-nav {
  display: flex !important;
  flex-wrap: wrap !important;
  gap: 8px !important;
  overflow: visible !important;
  padding: 4px 0 12px 0 !important;
  margin-bottom: 14px !important;
  border-bottom: 1.5px solid rgba(245, 223, 0, 0.25) !important;
}

.cust-tab-btn {
  display: inline-flex !important;
  align-items: center !important;
  gap: 6px !important;
  padding: 8px 13px !important;
  border-radius: 10px !important;
  border: 1.5px solid rgba(255, 255, 255, 0.18) !important;
  background: rgba(30, 41, 59, 0.95) !important;
  color: #f8fafc !important;
  font-size: 12px !important;
  font-weight: 800 !important;
  cursor: pointer !important;
  white-space: nowrap !important;
  transition: all 0.2s ease !important;
}

.cust-tab-btn:hover {
  background: rgba(245, 223, 0, 0.15) !important;
  border-color: var(--renacer-gold, #f5df00) !important;
  color: #ffffff !important;
}

.cust-tab-btn.active {
  background: var(--renacer-gold, #f5df00) !important;
  color: #0f1638 !important;
  border-color: var(--renacer-gold, #f5df00) !important;
  font-weight: 900 !important;
  box-shadow: 0 4px 14px rgba(245, 223, 0, 0.35) !important;
}

/* ==================== MODO EDICIÓN DIRECTA EN PANTALLA (IN-PLACE TEXT EDITING) ==================== */
.renacer-editable-text {
  outline: 2px dashed var(--renacer-gold, #f5df00) !important;
  outline-offset: 4px !important;
  border-radius: 6px !important;
  cursor: text !important;
  background: rgba(245, 223, 0, 0.12) !important;
  box-shadow: 0 0 14px rgba(245, 223, 0, 0.25) !important;
  transition: all 0.2s ease !important;
  position: relative !important;
}

.renacer-editable-text:hover,
.renacer-editable-text:focus {
  outline: 2.5px solid var(--renacer-gold, #f5df00) !important;
  background: rgba(245, 223, 0, 0.22) !important;
  box-shadow: 0 0 20px rgba(245, 223, 0, 0.45) !important;
}

.renacer-editable-text::after {
  content: "✎ Clic para editar";
  position: absolute;
  top: -12px;
  right: 4px;
  background: var(--renacer-gold, #f5df00);
  color: #0f1638;
  font-size: 9px;
  font-weight: 900;
  padding: 1px 6px;
  border-radius: 4px;
  pointer-events: none;
  box-shadow: 0 2px 6px rgba(0,0,0,0.5);
  letter-spacing: 0.3px;
  text-transform: uppercase;
  z-index: 100;
  line-height: 1.2;
}

/* BARRA FLOTANTE FIJA SUPERIOR/INFERIOR DEL MODO EDICIÓN */
.renacer-live-edit-bar {
  position: fixed;
  bottom: 20px;
  left: 50%;
  transform: translateX(-50%);
  z-index: 250000;
  background: #0b1329;
  border: 2px solid var(--renacer-gold, #f5df00);
  border-radius: 16px;
  padding: 12px 22px;
  box-shadow: 0 16px 48px rgba(0, 0, 0, 0.85);
  display: flex;
  align-items: center;
  gap: 16px;
  flex-wrap: wrap;
  animation: renacerDockSlideUp 0.25s ease-out;
  max-width: 95vw;
}

.cust-preview-box {
  background: rgba(15, 23, 42, 0.75);
  border: 1.5px dashed rgba(245, 223, 0, 0.45);
  border-radius: 12px;
  padding: 14px;
  margin-top: 14px;
}

.cust-preview-badge {
  font-size: 10.5px;
  font-weight: 900;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  color: var(--renacer-gold, #f5df00);
  display: flex;
  align-items: center;
  gap: 5px;
  margin-bottom: 8px;
}

/* WIDGET FLOTANTE / DOCK PARA INSPECCIONAR PESTAÑAS LIBREMENTE */
.text-customizer-dock {
  position: fixed;
  bottom: 18px;
  right: 20px;
  z-index: 150000;
  background: #0f172a;
  border: 2px solid var(--renacer-gold, #f5df00);
  border-radius: 14px;
  padding: 10px 16px;
  box-shadow: 0 12px 36px rgba(0, 0, 0, 0.6);
  display: flex;
  align-items: center;
  gap: 12px;
  animation: renacerDockSlideUp 0.25s ease-out;
}

@keyframes renacerDockSlideUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.text-customizer-dock .dock-info {
  display: flex;
  flex-direction: column;
}

.text-customizer-dock .dock-title {
  font-size: 10.5px;
  font-weight: 900;
  color: var(--renacer-gold, #f5df00);
  text-transform: uppercase;
}

.text-customizer-dock .dock-subtitle {
  font-size: 12.5px;
  font-weight: 800;
  color: #fff;
}

/* ==================== V38: PÍLDORA FLOTANTE DE RESPALDO EN NUBE, MODOS WHATSAPP Y GERENCIA ==================== */
.cloud-sync-floating-pill {
  position: fixed;
  bottom: 16px;
  right: 16px;
  z-index: 99990;
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 8px 14px;
  border-radius: 999px;
  font-size: 12px;
  font-weight: 800;
  background: rgba(15, 23, 42, 0.94);
  color: #f8fafc;
  border: 1.5px solid rgba(34, 197, 94, 0.65);
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.45);
  cursor: pointer;
  backdrop-filter: blur(8px);
  transition: transform 0.2s ease, opacity 0.2s ease;
}

.cloud-sync-floating-pill:hover {
  transform: translateY(-2px);
}

.cloud-sync-floating-pill--syncing {
  border-color: rgba(245, 196, 0, 0.85);
  color: #fde047;
}

.cloud-sync-floating-pill--pending,
.cloud-sync-floating-pill--error {
  border-color: rgba(239, 68, 68, 0.9);
  background: rgba(127, 29, 29, 0.95);
  color: #fecaca;
}

@media (max-width: 768px) {
  .cloud-sync-floating-pill {
    bottom: 72px;
    right: 10px;
    left: 10px;
    justify-content: center;
    font-size: 11.5px;
    padding: 7px 12px;
  }
}

.wa-mode-tabs {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
  margin-bottom: 12px;
}

.wa-mode-tab {
  flex: 1;
  min-width: 170px;
  padding: 9px 12px;
  border-radius: 10px;
  border: 1.5px solid var(--border-color);
  background: var(--bg-input);
  color: var(--text-main);
  font-size: 12px;
  font-weight: 800;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  transition: all 0.18s ease;
}

.wa-mode-tab.active {
  border-color: var(--renacer-gold);
  background: rgba(245, 223, 0, 0.14);
  color: var(--renacer-gold);
  box-shadow: 0 0 0 1px rgba(245, 223, 0, 0.25);
}

.partner-card--inactive {
  opacity: 0.78;
  border-style: dashed !important;
  border-color: rgba(148, 163, 184, 0.45) !important;
}

.backup-item-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  padding: 10px 12px;
  border-radius: 10px;
  border: 1px solid var(--border-color);
  background: var(--bg-input);
  margin-bottom: 8px;
  flex-wrap: wrap;
}

.inactive-partners-collapse {
  margin-top: 14px;
  border: 1px dashed rgba(148, 163, 184, 0.4);
  border-radius: 14px;
  background: rgba(15, 23, 42, 0.25);
  padding: 10px 14px;
}

.inactive-partners-collapse > summary {
  cursor: pointer;
  list-style: none;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  font-size: 12.5px;
  font-weight: 800;
  color: #cbd5e1;
  user-select: none;
}

.inactive-partners-collapse > summary::-webkit-details-marker {
  display: none;
}

.inactive-partners-collapse[open] > summary {
  margin-bottom: 12px;
  padding-bottom: 8px;
  border-bottom: 1px dashed rgba(148, 163, 184, 0.25);
}

.unit-mode-pill {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  font-size: 9.5px;
  font-weight: 800;
  padding: 2px 7px;
  border-radius: 99px;
  background: rgba(56, 189, 248, 0.14);
  color: #38bdf8;
  border: 1px solid rgba(56, 189, 248, 0.35);
}

.bank-manage-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  padding: 10px 12px;
  border-radius: 12px;
  border: 1px solid var(--border-color);
  background: var(--bg-input);
  margin-bottom: 8px;
  flex-wrap: wrap;
}

/* ==================== V42: ESTADOS INTERNOS EN TARJETAS, EXTERNOS DIRECTOS Y PARTIDA DOBLE ==================== */
.assignee-status-pill {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  font-size: 10px;
  font-weight: 900;
  padding: 2px 8px;
  border-radius: 99px;
  letter-spacing: 0.25px;
  text-transform: uppercase;
  white-space: nowrap;
}

.assignee-status-pill--done {
  background: rgba(34, 197, 94, 0.18);
  color: #22c55e;
  border: 1px solid rgba(34, 197, 94, 0.45);
}

.assignee-status-pill--exec {
  background: rgba(56, 189, 248, 0.18);
  color: #38bdf8;
  border: 1px solid rgba(56, 189, 248, 0.45);
}

.assignee-status-pill--wait,
.assignee-status-pill--pend {
  background: rgba(245, 158, 11, 0.18);
  color: #f59e0b;
  border: 1px solid rgba(245, 158, 11, 0.45);
}

.assignee-task-chip {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 2px 7px;
  border-radius: 6px;
  background: rgba(148, 163, 184, 0.1);
  border: 1px solid rgba(148, 163, 184, 0.22);
  font-size: 11px;
  line-height: 1.3;
}

.assignee-task-chip.is-done {
  border-color: rgba(34, 197, 94, 0.35);
  background: rgba(34, 197, 94, 0.08);
}

.assignee-task-chip.is-exec {
  border-color: rgba(56, 189, 248, 0.38);
  background: rgba(56, 189, 248, 0.08);
}

.assignee-task-chip.is-spare {
  border-color: rgba(56, 189, 248, 0.4);
  background: rgba(56, 189, 248, 0.1);
  color: #7dd3fc;
  font-weight: 700;
}

.ext-direct-pill {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  font-size: 10px;
  font-weight: 800;
  padding: 2px 8px;
  border-radius: 99px;
  background: rgba(56, 189, 248, 0.14);
  color: #38bdf8;
  border: 1px solid rgba(56, 189, 248, 0.42);
}

.ext-direct-pill--spare {
  background: rgba(14, 165, 233, 0.2);
  color: #7dd3fc;
  border-color: rgba(56, 189, 248, 0.65);
}

.matrix-row--ext-spare {
  background: rgba(56, 189, 248, 0.05) !important;
}

.multi-pay-widget-wrap {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.multi-pay-line-card {
  background: var(--bg-input);
  border: 1.5px solid var(--border-color);
  border-radius: 12px;
  padding: 12px 14px;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.multi-pay-line-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  flex-wrap: wrap;
  padding-bottom: 6px;
  border-bottom: 1px dashed var(--border-subtle);
}

.mp-part-badge {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  font-size: 11px;
  font-weight: 900;
  padding: 3px 9px;
  border-radius: 99px;
  background: rgba(245, 223, 0, 0.15);
  color: var(--renacer-gold);
  border: 1px solid rgba(245, 223, 0, 0.42);
}

.mp-photo-strip {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  flex-wrap: wrap;
  background: var(--bg-card);
  border: 1px dashed var(--border-color);
  border-radius: 10px;
  padding: 9px 11px;
}

.mp-summary-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  flex-wrap: wrap;
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  border-radius: 10px;
  padding: 9px 12px;
}

.mp-balance-pill {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  font-size: 11.5px;
  font-weight: 900;
  padding: 4px 10px;
  border-radius: 99px;
}

.mp-balance-pill--ok {
  background: rgba(34, 197, 94, 0.16);
  color: #22c55e;
  border: 1px solid rgba(34, 197, 94, 0.45);
}

.mp-balance-pill--warn {
  background: rgba(245, 158, 11, 0.18);
  color: #f59e0b;
  border: 1px solid rgba(245, 158, 11, 0.5);
}

.mp-balance-pill--err {
  background: rgba(239, 68, 68, 0.18);
  color: #ef4444;
  border: 1px solid rgba(239, 68, 68, 0.5);
}

html[data-theme="light"] .assignee-task-chip.is-spare,
html[data-theme="light"] .ext-direct-pill--spare {
  color: #0369a1;
}

html[data-theme="light"] .mp-part-badge {
  color: #92400e;
  background: rgba(245, 158, 11, 0.14);
}

/* Botonera unificada por Troquel en pie de tarjeta del técnico (v42) */
.worker-footer-controls-zone {
  display: flex;
  align-items: center;
  justify-content: flex-end;
  gap: 10px;
  flex-wrap: wrap;
}

.worker-troquel-controls-group,
.worker-troquel-done-bar {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
  padding: 5px 10px;
  border-radius: 12px;
  background: rgba(245, 223, 0, 0.08);
  border: 1.5px solid rgba(245, 223, 0, 0.35);
}

.worker-troquel-done-bar {
  background: rgba(34, 197, 94, 0.08);
  border-color: rgba(34, 197, 94, 0.4);
}

@media (max-width: 720px) {
  .worker-footer-controls-zone {
    width: 100%;
    justify-content: flex-start;
  }
  .worker-troquel-controls-group {
    width: 100%;
    justify-content: space-between;
  }
}

/* ============================================================================
   ACTUALIZACIÓN v43: PANEL DE SESIÓN EN SIDEBAR, CAMPANA Y BADGES DE BITÁCORA,
   Y PANEL COMPACTO DE TÉCNICOS CON PARPADEO AMARILLO + PENDIENTES/ENTREGADOS
   ============================================================================ */

/* Panel de Sesión dentro del Sidebar (justo arriba de Sheets Conectado) */
.sidebar-session-panel {
  margin-top: 8px;
  padding: 10px 0 8px;
  border-top: 1px solid rgba(255, 255, 255, 0.12);
  display: flex;
  flex-direction: column;
  gap: 7px;
}

.sidebar-session-user-btn {
  width: 100%;
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 8px 10px;
  border-radius: 10px;
  background: rgba(255, 255, 255, 0.07);
  border: 1px solid rgba(255, 255, 255, 0.14);
  color: #fff;
  cursor: pointer;
  text-align: left;
  transition: all 0.2s ease;
}

.sidebar-session-user-btn:hover {
  background: rgba(245, 223, 0, 0.14);
  border-color: rgba(245, 223, 0, 0.45);
}

.sidebar-session-avatar {
  font-size: 18px;
  color: var(--renacer-gold);
  flex-shrink: 0;
}

.sidebar-session-user-info {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
  line-height: 1.2;
}

.sidebar-session-user-info strong {
  font-size: 12.5px;
  font-weight: 800;
  color: #fff;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.sidebar-session-user-info small {
  font-size: 10.5px;
  color: #94a3b8;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.sidebar-session-actions {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 5px;
}

.sidebar-mini-action {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 4px;
  padding: 6px 4px;
  border-radius: 8px;
  background: rgba(255, 255, 255, 0.06);
  border: 1px solid rgba(255, 255, 255, 0.14);
  color: #e2e8f0;
  font-size: 10.5px;
  font-weight: 700;
  cursor: pointer;
  transition: all 0.18s ease;
}

.sidebar-mini-action:hover {
  background: rgba(255, 255, 255, 0.14);
  border-color: rgba(245, 223, 0, 0.45);
  color: var(--renacer-gold);
}

.sidebar-mini-action--danger {
  background: rgba(239, 68, 68, 0.16);
  border-color: rgba(239, 68, 68, 0.4);
  color: #fca5a5;
}

.sidebar-mini-action--danger:hover {
  background: rgba(239, 68, 68, 0.3);
  border-color: #ef4444;
  color: #fff;
}

.renacer-sidebar.renacer-sidebar--collapsed .sidebar-session-actions {
  grid-template-columns: 1fr;
}

.renacer-sidebar.renacer-sidebar--collapsed .sidebar-session-user-btn {
  justify-content: center;
  padding: 8px 4px;
}

.sidebar-mobile-backdrop {
  display: none;
  position: fixed;
  inset: 0;
  background: rgba(2, 6, 23, 0.6);
  backdrop-filter: blur(2px);
  z-index: 950;
}

.sidebar-mobile-backdrop.active {
  display: block;
}

@media (max-width: 900px) {
  .renacer-sidebar {
    z-index: 1000 !important;
  }
}

/* Campana de Notificaciones de Bitácoras y Dropdown Desplegable */
.renacer-main-topbar {
  overflow: visible !important;
}

.bitacora-bell-wrapper {
  position: relative;
  display: inline-flex;
  align-items: center;
}

.bitacora-bell-btn {
  position: relative !important;
  overflow: visible !important;
}

.bitacora-bell-btn.has-unread-bitacora {
  border-color: rgba(245, 223, 0, 0.75) !important;
  color: var(--renacer-gold) !important;
  box-shadow: 0 0 12px rgba(245, 223, 0, 0.32);
}

.bitacora-bell-badge {
  position: absolute;
  top: -5px;
  right: -5px;
  min-width: 18px;
  height: 18px;
  padding: 0 4px;
  border-radius: 999px;
  background: #f5df00;
  color: #0f1638;
  font-size: 10px;
  font-weight: 900;
  font-family: 'JetBrains Mono', monospace;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border: 2px solid #10173e;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.45);
  line-height: 1;
  pointer-events: none;
}

.bitacora-bell-badge.hidden {
  display: none !important;
}

.bitacora-notif-dropdown {
  position: absolute;
  top: calc(100% + 10px);
  right: 0;
  width: 360px;
  max-width: calc(100vw - 20px);
  background: #0f1738;
  border: 1.5px solid rgba(245, 223, 0, 0.55);
  border-radius: 16px;
  box-shadow: 0 18px 45px rgba(0, 0, 0, 0.55);
  z-index: 2500;
  overflow: hidden;
  color: #f8fafc;
}

html[data-theme="light"] .bitacora-notif-dropdown {
  background: #ffffff;
  color: #0f172a;
  border-color: #182254;
  box-shadow: 0 16px 40px rgba(15, 23, 42, 0.22);
}

.bitacora-notif-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  padding: 12px 14px;
  background: linear-gradient(90deg, #10173e 0%, #1a2863 100%);
  border-bottom: 1.5px solid rgba(245, 223, 0, 0.4);
  color: #fff;
}

.bitacora-notif-header strong {
  display: block;
  font-size: 13px;
  font-weight: 900;
}

.bitacora-notif-header span {
  display: block;
  font-size: 11px;
  color: #cbd5e1;
}

.bitacora-notif-list {
  max-height: 360px;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
}

.bitacora-notif-section-lbl {
  font-size: 10px;
  font-weight: 900;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  color: #94a3b8;
  padding: 8px 14px 4px;
  border-top: 1px solid rgba(148, 163, 184, 0.18);
}

.bitacora-notif-item {
  padding: 10px 14px;
  border-bottom: 1px solid rgba(148, 163, 184, 0.16);
  cursor: pointer;
  transition: background 0.15s ease;
  background: rgba(245, 223, 0, 0.05);
}

.bitacora-notif-item:hover {
  background: rgba(245, 223, 0, 0.13);
}

.bitacora-notif-item--read {
  background: transparent;
  opacity: 0.85;
}

.bitacora-notif-item-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 6px;
  margin-bottom: 4px;
}

.bitacora-notif-troquel {
  font-family: 'JetBrains Mono', monospace;
  font-weight: 900;
  font-size: 12px;
  color: var(--renacer-gold);
  background: rgba(245, 223, 0, 0.14);
  border: 1px solid rgba(245, 223, 0, 0.35);
  padding: 1px 6px;
  border-radius: 6px;
  flex-shrink: 0;
}

html[data-theme="light"] .bitacora-notif-troquel {
  color: #182254;
  background: rgba(245, 223, 0, 0.28);
  border-color: #eab308;
}

.bitacora-notif-vehicle {
  font-size: 11.5px;
  font-weight: 700;
  color: inherit;
  opacity: 0.85;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.bitacora-notif-count-pill {
  font-size: 10px;
  font-weight: 900;
  padding: 2px 7px;
  border-radius: 99px;
  background: #f5df00;
  color: #0f1638;
  flex-shrink: 0;
}

.bitacora-notif-preview {
  font-size: 12px;
  line-height: 1.35;
  color: inherit;
  opacity: 0.92;
  margin-bottom: 6px;
  word-break: break-word;
}

.bitacora-notif-item-bottom {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
}

.bitacora-notif-time {
  font-size: 10.5px;
  color: #94a3b8;
}

.bitacora-notif-reply-btn {
  padding: 3px 10px !important;
  font-size: 11px !important;
  font-weight: 900 !important;
  border-radius: 99px !important;
}

.bitacora-notif-empty {
  padding: 24px 16px;
  text-align: center;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
}

.bitacora-notif-empty i {
  font-size: 26px;
  color: #22c55e;
  margin-bottom: 4px;
}

.bitacora-notif-empty strong {
  font-size: 13.5px;
  font-weight: 900;
}

.bitacora-notif-empty span {
  font-size: 11.5px;
  color: #94a3b8;
}

.bitacora-notif-footer {
  padding: 9px 14px;
  border-top: 1px solid rgba(148, 163, 184, 0.18);
  background: rgba(0, 0, 0, 0.14);
  text-align: center;
}

html[data-theme="light"] .bitacora-notif-footer {
  background: #f8fafc;
}

/* Contador tipo WhatsApp en cada botón de Bitácora (Vista General Gerencia y Técnico) */
.bitacora-btn-has-badge {
  position: relative !important;
  overflow: visible !important;
}

.order-clean-pill-actions {
  overflow: visible !important;
}

.bitacora-unread-badge {
  position: absolute;
  top: -7px;
  right: -6px;
  min-width: 17px;
  height: 17px;
  padding: 0 4px;
  border-radius: 999px;
  background: #f5df00;
  color: #0f1638;
  font-family: 'JetBrains Mono', monospace;
  font-size: 10px;
  font-weight: 900;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border: 1.5px solid #0f1638;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.45);
  line-height: 1;
  z-index: 5;
  pointer-events: none;
}

.bitacora-unread-badge--card {
  top: -8px;
  right: -7px;
}

.bitacora-unread-badge--sm {
  top: -6px;
  right: -5px;
  min-width: 16px;
  height: 16px;
  font-size: 9.5px;
}

@media (max-width: 768px) {
  .bitacora-notif-dropdown {
    position: fixed;
    top: 58px;
    left: 10px;
    right: 10px;
    width: auto;
    max-width: none;
  }
}

/* ============================================================================
   PANEL DE TRABAJO DEL TÉCNICO — OPTIMIZACIÓN VISUAL COMPACTA v43
   - Caben 2 a 3 fichas en vista inicial
   - Parpadeo amarillo llamativo si aún no le dan a INICIAR
   - Separación clara: Pendientes en Mesa vs Finalizados / Entregados
   ============================================================================ */
.worker-top-compact-bar {
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  border-radius: 13px;
  padding: 10px 14px;
  margin-bottom: 10px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 10px;
}

.worker-kpi-mini {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 5px 11px;
  border-radius: 10px;
}

.worker-kpi-mini span {
  font-size: 9.5px;
  font-weight: 900;
  color: var(--text-muted);
  letter-spacing: 0.4px;
}

.worker-kpi-mini strong {
  font-family: 'JetBrains Mono', monospace;
  font-size: 15px;
  font-weight: 900;
}

.worker-kpi-mini--done {
  background: rgba(22, 163, 74, 0.12);
  border: 1px solid rgba(34, 197, 94, 0.35);
}

.worker-kpi-mini--done strong {
  color: #16a34a;
}

.worker-kpi-mini--pend {
  background: rgba(245, 196, 0, 0.12);
  border: 1px solid rgba(245, 196, 0, 0.4);
}

.worker-kpi-mini--pend strong {
  color: #eab308;
}

.worker-section-tabs {
  display: flex;
  gap: 8px;
  margin-bottom: 10px;
  flex-wrap: wrap;
}

.worker-section-tab-btn {
  flex: 1 1 180px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 9px 14px;
  border-radius: 11px;
  border: 1.5px solid var(--border-color);
  background: var(--bg-card);
  color: var(--text-secondary);
  font-size: 12.5px;
  font-weight: 800;
  cursor: pointer;
  transition: all 0.2s ease;
}

.worker-section-tab-btn.active {
  background: #182254;
  border-color: var(--renacer-gold);
  color: var(--renacer-gold);
  box-shadow: 0 3px 12px rgba(24, 34, 84, 0.35);
}

.worker-tab-count {
  min-width: 22px;
  height: 20px;
  padding: 0 7px;
  border-radius: 99px;
  background: rgba(255, 255, 255, 0.12);
  color: inherit;
  font-size: 11px;
  font-weight: 900;
  font-family: 'JetBrains Mono', monospace;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}

.worker-tab-count.is-alert {
  background: #f5df00;
  color: #0f1638;
}

.worker-tab-count.is-done {
  background: rgba(34, 197, 94, 0.22);
  color: #22c55e;
}

.worker-section-heading {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  margin: 4px 2px 8px;
  font-size: 12px;
  font-weight: 900;
  text-transform: uppercase;
  letter-spacing: 0.4px;
}

.worker-section-heading--pending {
  color: #f59e0b;
}

.worker-section-heading--done {
  color: #22c55e;
}

/* Fichas compactas para que quepan 2 a 3 en pantalla inicial */
.worker-tapa-card--compact {
  margin-bottom: 10px !important;
  border-radius: 13px !important;
}

.worker-tapa-header--compact {
  padding: 8px 12px !important;
  gap: 8px !important;
}

.worker-tapa-brand--compact {
  gap: 8px !important;
  flex: 1;
  min-width: 0;
}

.worker-tapa-title--compact {
  font-size: 13.5px !important;
  line-height: 1.2 !important;
}

.worker-tapa-meta--compact {
  font-size: 11px !important;
  margin-top: 2px !important;
  gap: 6px !important;
}

.worker-inline-photo-chip {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 1px 7px;
  border-radius: 99px;
  background: rgba(56, 189, 248, 0.12);
  border: 1px solid rgba(56, 189, 248, 0.32);
  color: #38bdf8;
  font-size: 10.5px;
  font-weight: 800;
  cursor: pointer;
}

html[data-theme="light"] .worker-inline-photo-chip {
  color: #0369a1;
  background: rgba(2, 132, 199, 0.1);
}

.worker-tapa-right-compact {
  display: flex;
  align-items: center;
  gap: 6px;
  flex-wrap: wrap;
}

.worker-subtasks-checklist--compact {
  padding: 6px 10px !important;
  gap: 4px !important;
}

.worker-checklist-row--compact {
  padding: 5px 9px !important;
  border-radius: 8px !important;
  gap: 8px !important;
  flex-wrap: nowrap !important;
}

.checklist-row-left-compact {
  display: flex;
  align-items: center;
  gap: 8px;
  flex: 1;
  min-width: 0;
}

.checklist-index-badge--compact {
  width: 22px !important;
  height: 22px !important;
  font-size: 10.5px !important;
  border-radius: 6px !important;
}

.checklist-subtask-name-compact {
  font-size: 12.5px;
  font-weight: 800;
  color: var(--text-main);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.checklist-subtask-meta-compact {
  display: flex;
  align-items: center;
  gap: 6px;
  flex-shrink: 0;
}

.worker-tapa-footer--compact {
  padding: 7px 12px !important;
  gap: 8px !important;
  font-size: 11px !important;
}

.worker-other-tasks--compact {
  font-size: 11px !important;
  min-width: 140px !important;
}

.worker-troquel-controls-group--compact,
.worker-troquel-done-bar--compact {
  padding: 3px 7px !important;
  gap: 6px !important;
  border-radius: 9px !important;
}

.checklist-btn-action-compact {
  padding: 5px 10px !important;
  font-size: 11.5px !important;
  font-weight: 900 !important;
  border-radius: 7px !important;
}

/* PARPADEO EN AMARILLO PARA TAREAS RECIÉN ASIGNADAS / SIN INICIAR (v43) */
@keyframes workerYellowCardBlink {
  0%, 100% {
    border-color: #f5df00;
    box-shadow: 0 0 0 2px rgba(245, 223, 0, 0.35), 0 0 18px rgba(245, 223, 0, 0.28);
  }
  50% {
    border-color: rgba(245, 223, 0, 0.25);
    box-shadow: 0 0 0 0 rgba(245, 223, 0, 0), 0 2px 8px rgba(0, 0, 0, 0.14);
  }
}

@keyframes workerYellowPillBlink {
  0%, 100% {
    opacity: 1;
    transform: scale(1);
    box-shadow: 0 0 10px rgba(245, 223, 0, 0.65);
  }
  50% {
    opacity: 0.55;
    transform: scale(0.97);
    box-shadow: 0 0 2px rgba(245, 223, 0, 0.15);
  }
}

.worker-tapa-card--unstarted {
  border: 2px solid #f5df00 !important;
  background: linear-gradient(180deg, rgba(245, 223, 0, 0.08) 0%, var(--bg-card) 55%) !important;
  animation: workerYellowCardBlink 1.35s ease-in-out infinite !important;
}

.worker-unstarted-pill {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 2px 8px;
  border-radius: 99px;
  background: #f5df00;
  color: #0f1638;
  font-size: 10px;
  font-weight: 900;
  letter-spacing: 0.4px;
  animation: workerYellowPillBlink 1.35s ease-in-out infinite;
}

.worker-troquel-controls-group--unstarted {
  background: rgba(245, 223, 0, 0.18) !important;
  border-color: #f5df00 !important;
}

.worker-start-blink-btn {
  animation: workerYellowPillBlink 1.35s ease-in-out infinite;
}

/* Cajón desplegable de Finalizados / Entregados al final */
.worker-done-drawer-wrap {
  margin-top: 14px;
  padding-top: 10px;
  border-top: 1.5px dashed var(--border-color);
}

.worker-done-drawer-toggle {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 10px 14px;
  border-radius: 12px;
  background: rgba(34, 197, 94, 0.08);
  border: 1px solid rgba(34, 197, 94, 0.35);
  color: var(--text-main);
  font-size: 13px;
  cursor: pointer;
  transition: all 0.2s ease;
}

.worker-done-drawer-toggle:hover {
  background: rgba(34, 197, 94, 0.16);
}

@media (max-width: 600px) {
  .worker-checklist-row--compact {
    flex-wrap: wrap !important;
  }
  .checklist-subtask-name-compact {
    white-space: normal;
  }
}

/* ============================================================================
   ESTILOS v45 (24/11/2026) — TRANSFERENCIAS, CATEGORÍAS BUSCABLES, RENTABILIDAD Y FOTOS WA
   ============================================================================ */
.btn--transfer-sky {
  background: linear-gradient(135deg, #38bdf8 0%, #0ea5e9 100%) !important;
  color: #ffffff !important;
  border: 1px solid rgba(56, 189, 248, 0.7) !important;
  font-weight: 900 !important;
  box-shadow: 0 4px 12px rgba(14, 165, 233, 0.28);
}
.btn--transfer-sky:hover {
  background: linear-gradient(135deg, #0ea5e9 0%, #0284c7 100%) !important;
  color: #ffffff !important;
  transform: translateY(-1px);
  box-shadow: 0 6px 16px rgba(14, 165, 233, 0.38);
}

.state-badge--transfer {
  background: rgba(14, 165, 233, 0.16) !important;
  color: #38bdf8 !important;
  border: 1px solid rgba(56, 189, 248, 0.45) !important;
}

/* Combobox buscable de categorías financieras */
.fin-cat-combobox {
  position: relative;
  width: 100%;
}
.fin-cat-combobox-input-wrap {
  position: relative;
  display: flex;
  align-items: center;
}
.fin-cat-combobox-input-wrap input {
  width: 100%;
  padding-right: 34px !important;
}
.fin-cat-combobox-clear {
  position: absolute;
  right: 8px;
  top: 50%;
  transform: translateY(-50%);
  background: transparent;
  border: none;
  color: var(--text-muted);
  cursor: pointer;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  font-size: 12px;
}
.fin-cat-combobox-clear:hover {
  background: rgba(255, 255, 255, 0.08);
  color: var(--text-main);
}
.fin-cat-combobox-dropdown {
  position: absolute;
  left: 0;
  right: 0;
  top: calc(100% + 4px);
  z-index: 2000;
  background: var(--bg-card, #111936);
  border: 1.5px solid rgba(245, 223, 0, 0.45);
  border-radius: 10px;
  box-shadow: 0 12px 28px rgba(0, 0, 0, 0.45);
  max-height: 210px;
  overflow-y: auto;
  display: none;
}
.fin-cat-combobox-dropdown.open {
  display: block;
}
.fin-cat-option {
  padding: 9px 12px;
  font-size: 12.5px;
  font-weight: 700;
  color: var(--text-main);
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
}
.fin-cat-option:last-child {
  border-bottom: none;
}
.fin-cat-option:hover,
.fin-cat-option.active {
  background: rgba(245, 223, 0, 0.14);
  color: var(--renacer-gold);
}
.fin-cat-option--create {
  background: rgba(14, 165, 233, 0.12);
  color: #38bdf8;
  font-weight: 800;
}
.fin-cat-option--create:hover {
  background: rgba(14, 165, 233, 0.24);
  color: #7dd3fc;
}

/* Tarjeta de Fotos Iniciales en Modal WhatsApp */
.wa-reception-photos-card {
  background: rgba(14, 165, 233, 0.07);
  border: 1.5px solid rgba(56, 189, 248, 0.35);
  border-radius: 12px;
  padding: 10px 12px;
  margin-bottom: 12px;
}
.wa-reception-photos-strip {
  display: flex;
  gap: 10px;
  overflow-x: auto;
  padding: 6px 2px 4px;
}
.wa-reception-photo-item {
  flex: 0 0 auto;
  width: 102px;
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  border-radius: 10px;
  padding: 5px;
  display: flex;
  flex-direction: column;
  gap: 4px;
  align-items: center;
}
.wa-reception-photo-item img {
  width: 90px;
  height: 68px;
  object-fit: cover;
  border-radius: 7px;
  cursor: zoom-in;
  border: 1px solid var(--border-color);
}
.wa-reception-photo-label {
  font-size: 10px;
  font-weight: 800;
  color: var(--text-muted);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  max-width: 100%;
}

/* Tarjeta de Rentabilidad / Cruce Servicio vs Destajo */
.order-profit-card {
  background: linear-gradient(135deg, rgba(22, 163, 74, 0.08) 0%, rgba(14, 165, 233, 0.06) 100%);
  border: 1.5px solid rgba(34, 197, 94, 0.38);
  border-radius: 12px;
  padding: 12px 14px;
  margin-bottom: 14px;
}
.order-profit-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(125px, 1fr));
  gap: 8px;
  margin-top: 8px;
}
.order-profit-cell {
  background: rgba(15, 23, 42, 0.45);
  border: 1px solid var(--border-subtle);
  border-radius: 9px;
  padding: 8px 10px;
  text-align: center;
}
.order-profit-bar {
  height: 8px;
  border-radius: 99px;
  background: rgba(255, 255, 255, 0.08);
  overflow: hidden;
  display: flex;
  margin-top: 10px;
}

/* Slots de fotos en modal Transferencia */
.trf-photo-slot {
  background: var(--bg-input);
  border: 1.5px dashed var(--border-color);
  border-radius: 11px;
  padding: 10px;
  display: flex;
  flex-direction: column;
  gap: 8px;
}
.trf-photo-slot.has-photo {
  border-style: solid;
  border-color: rgba(56, 189, 248, 0.6);
  background: rgba(14, 165, 233, 0.06);
}

/* Matriz de Categorías Editables */
.cat-matrix-row {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 7px 10px;
  border-radius: 9px;
  background: var(--bg-input);
  border: 1px solid var(--border-subtle);
}
.cat-matrix-row input {
  flex: 1;
  background: transparent;
  border: 1px solid transparent;
  color: var(--text-main);
  font-size: 13px;
  font-weight: 700;
  padding: 5px 8px;
  border-radius: 6px;
}
.cat-matrix-row input:focus {
  background: var(--bg-card);
  border-color: var(--renacer-gold);
  outline: none;
}

/* ============================================================================
   v47: COMBOBOX TALLERES ALIADOS + BOTÓN ESCANEAR ASISTENCIA Y CANDADO DIARIO
   ============================================================================ */
.allied-fast-search-row {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}
.allied-fast-combobox {
  width: 260px;
  max-width: 100%;
}

.worker-attendance-top-bar {
  background: linear-gradient(135deg, rgba(15, 22, 56, 0.96), rgba(24, 37, 88, 0.96));
  border: 1.5px solid rgba(245, 223, 0, 0.55);
  border-radius: 14px;
  padding: 11px 14px;
  margin-bottom: 10px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 10px;
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.2);
}
.worker-attendance-top-bar--checked {
  background: var(--bg-card);
  border-color: rgba(34, 197, 94, 0.45);
  box-shadow: none;
}
[data-theme="light"] .worker-attendance-top-bar:not(.worker-attendance-top-bar--checked) {
  background: linear-gradient(135deg, #fffbeb, #fef3c7);
  border-color: #d97706;
  color: #0f1638;
}
.worker-attendance-top-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  font-weight: 900 !important;
  font-size: 13px !important;
  padding: 9px 16px !important;
  border-radius: 10px !important;
  white-space: nowrap;
}
.worker-attendance-gate-card {
  background: var(--bg-card);
  border: 2px dashed rgba(245, 223, 0, 0.55);
  border-radius: 16px;
  padding: 28px 20px;
  text-align: center;
  margin-top: 8px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
}
.worker-attendance-gate-icon {
  width: 62px;
  height: 62px;
  border-radius: 18px;
  background: rgba(245, 223, 0, 0.14);
  border: 1.5px solid rgba(245, 223, 0, 0.5);
  color: var(--renacer-gold);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 28px;
}
@media (max-width: 640px) {
  .allied-fast-combobox {
    width: 100%;
  }
  .worker-attendance-top-bar {
    flex-direction: column;
    align-items: stretch;
  }
  .worker-attendance-top-btn {
    width: 100%;
  }
  .worker-top-compact-bar {
    padding: 10px 12px;
  }
}

/* ============================================================================
   v49: CONTRASTE TOTAL MODO CLARO / OSCURO + SIN SCROLL HORIZONTAL MÓVIL
        + LIBRO DIARIO COMPACTO + GOOGLE MAPS + INFORMES + ASISTENCIA SICS
   ============================================================================ */

/* 1. Contraste universal de textos amarillos/dorados en Modo Claro */
.btn-gold-outline {
  border-color: var(--gold-readable-bdr) !important;
  color: var(--gold-readable) !important;
}
[data-theme="light"] .btn-gold-outline {
  background: rgba(217, 119, 6, 0.08) !important;
}
[data-theme="light"] .main-workspace [style*="color:#fde047"],
[data-theme="light"] .main-workspace [style*="color: #fde047"],
[data-theme="light"] .main-workspace [style*="color:#fef08a"],
[data-theme="light"] .main-workspace [style*="color: #fef08a"],
[data-theme="light"] .main-workspace [style*="color:var(--renacer-gold)"],
[data-theme="light"] .main-workspace [style*="color: var(--renacer-gold)"] {
  color: #92400e !important;
}
[data-theme="light"] .main-workspace [style*="color:#86efac"],
[data-theme="light"] .main-workspace [style*="color: #86efac"] {
  color: #15803d !important;
}
[data-theme="light"] .main-workspace [style*="color:#fca5a5"],
[data-theme="light"] .main-workspace [style*="color: #fca5a5"] {
  color: #b91c1c !important;
}
[data-theme="light"] .main-workspace [style*="color:#38bdf8"],
[data-theme="light"] .main-workspace [style*="color: #38bdf8"],
[data-theme="light"] .main-workspace [style*="color:#7dd3fc"],
[data-theme="light"] .main-workspace [style*="color: #7dd3fc"] {
  color: #0369a1 !important;
}
/* Bloque Control de Tipo de Cambio en Vivo -> Blanco limpio en Modo Claro (pedido de Jesús) */
[data-theme="light"] .currency-rates-banner {
  background: #ffffff !important;
  border: 1px solid #e2e8f0 !important;
  box-shadow: 0 2px 10px rgba(15, 23, 42, 0.06) !important;
}
[data-theme="light"] .currency-rates-banner [style*="color:#fff"],
[data-theme="light"] .currency-rates-banner [style*="color: #fff"] {
  color: #0f172a !important;
}
[data-theme="light"] .currency-rates-banner [style*="color:#94a3b8"],
[data-theme="light"] .currency-rates-banner [style*="color:#cbd5e1"] {
  color: #475569 !important;
}
[data-theme="light"] .currency-rates-banner .currency-rate-box {
  background: #f8fafc !important;
  border: 1px solid #cbd5e1 !important;
}
[data-theme="light"] .currency-rates-banner .currency-rate-label {
  color: #475569 !important;
}
[data-theme="light"] .currency-rates-banner .currency-rate-value {
  color: #92400e !important;
}
[data-theme="light"] .currency-rates-banner .btn--ghost {
  color: #92400e !important;
  border-color: rgba(217, 119, 6, 0.48) !important;
  background: rgba(217, 119, 6, 0.08) !important;
}
[data-theme="light"] .currency-rates-banner .btn--ghost:hover {
  background: rgba(217, 119, 6, 0.16) !important;
}
[data-theme="light"] .stage-pill-btn .count-badge {
  background: rgba(24, 34, 84, 0.1) !important;
  color: #182254 !important;
}
[data-theme="light"] .stage-pill-btn.active,
[data-theme="light"] .stage-pill-btn.active * {
  color: #f5df00 !important;
}
[data-theme="light"] .stage-pill-btn.active .count-badge {
  background: rgba(245, 223, 0, 0.24) !important;
  color: #f5df00 !important;
}
[data-theme="light"] .btn--gold,
[data-theme="light"] .btn--gold * {
  color: #0f1638 !important;
}
[data-theme="light"] .btn--primary,
[data-theme="light"] .btn--primary *,
[data-theme="light"] .btn--success,
[data-theme="light"] .btn--success *,
[data-theme="light"] .btn--danger,
[data-theme="light"] .btn--danger *,
[data-theme="light"] .btn--transfer-sky,
[data-theme="light"] .btn--transfer-sky * {
  color: #ffffff !important;
}

/* 2. Contraste de teléfonos y direcciones Google Maps en Modo Oscuro y Claro */
.client-phone-link {
  color: #182254;
  font-weight: 800;
  text-decoration: none;
  font-family: 'JetBrains Mono', monospace;
  display: inline-flex;
  align-items: center;
  gap: 5px;
}
[data-theme="dark"] .client-phone-link {
  color: #f1f5f9 !important;
}
.client-phone-link:hover {
  text-decoration: underline;
  color: #0284c7;
}
[data-theme="dark"] .client-phone-link:hover {
  color: #7dd3fc !important;
}

.maps-addr-link {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  color: #0369a1;
  font-weight: 700;
  text-decoration: none;
  word-break: break-word;
}
[data-theme="dark"] .maps-addr-link {
  color: #38bdf8;
}
.maps-addr-link:hover {
  text-decoration: underline;
}

/* 3. Etapas de Seguimiento de Órdenes: CERO scroll horizontal en móvil */
@media (max-width: 768px) {
  .renacer-filter-pill-bar {
    display: grid !important;
    grid-template-columns: repeat(2, minmax(0, 1fr)) !important;
    gap: 6px !important;
    overflow-x: visible !important;
    padding-bottom: 0 !important;
    margin-bottom: 14px !important;
  }
  .renacer-filter-pill-bar .stage-pill-btn {
    width: 100% !important;
    justify-content: space-between !important;
    padding: 8px 10px !important;
    font-size: 10.5px !important;
    gap: 4px !important;
    border-radius: 12px !important;
    white-space: normal !important;
    line-height: 1.15 !important;
    min-width: 0 !important;
  }
  .renacer-filter-pill-bar .stage-pill-btn .count-badge {
    flex-shrink: 0;
    min-width: 18px;
    height: 18px;
    font-size: 10px;
  }
  .renacer-filter-pill-bar .stage-pill-reset {
    width: 100% !important;
    height: auto !important;
    padding: 8px 10px !important;
    border-radius: 12px !important;
    font-size: 11px !important;
    gap: 6px;
  }
}

/* 4. Libro Diario: Desktop Tabla / Móvil Tarjetas Compactas (CERO scroll horizontal) */
.ledger-desktop-view {
  display: block;
}
.ledger-mobile-view {
  display: none;
}
@media (max-width: 768px) {
  .ledger-desktop-view {
    display: none !important;
  }
  .ledger-mobile-view {
    display: flex !important;
    flex-direction: column;
    gap: 8px;
  }
}
.ledger-mobile-card {
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  border-radius: 13px;
  padding: 11px 12px;
  display: flex;
  flex-direction: column;
  gap: 8px;
  box-shadow: var(--shadow-sm);
}
.ledger-mobile-card__top {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 10px;
}
.ledger-mobile-card__concept {
  font-size: 13.5px;
  font-weight: 800;
  color: var(--text-main);
  line-height: 1.25;
  word-break: break-word;
}
.ledger-mobile-card__cat {
  font-size: 11px;
  font-weight: 700;
  color: var(--text-muted);
  margin-top: 3px;
}
.ledger-mobile-card__bottom {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 8px;
  padding-top: 7px;
  border-top: 1px dashed var(--border-subtle);
}

/* 5. Centro de Informes Ejecutivos (v49) */
.reports-tabs-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  gap: 8px;
  margin-bottom: 16px;
}
.report-tab-btn {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 10px 12px;
  border-radius: 12px;
  border: 1.5px solid var(--border-subtle);
  background: var(--bg-card);
  color: var(--text-main);
  font-size: 12px;
  font-weight: 800;
  cursor: pointer;
  text-align: left;
  transition: all 0.18s ease;
}
.report-tab-btn:hover {
  border-color: var(--renacer-navy);
}
.report-tab-btn.active {
  background: #182254;
  border-color: var(--renacer-gold);
  color: #f5df00 !important;
  box-shadow: 0 4px 14px rgba(24, 34, 84, 0.3);
}
.report-tab-btn.active * {
  color: #f5df00 !important;
}
.report-cost-bar-track {
  width: 100%;
  height: 8px;
  border-radius: 99px;
  background: var(--border-subtle);
  overflow: hidden;
  margin-top: 4px;
}
.report-cost-bar-fill {
  height: 100%;
  border-radius: 99px;
  background: linear-gradient(90deg, #182254, #0284c7);
}

/* 6. Matriz de Asistencia Semanal Estilo SICS (v49) */
.sics-att-table th,
.sics-att-table td {
  text-align: center;
  vertical-align: middle;
  padding: 8px 6px !important;
}
.sics-att-table th:first-child,
.sics-att-table td:first-child {
  text-align: left;
  min-width: 155px;
}
.sics-cell-btn {
  display: inline-flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-width: 56px;
  padding: 5px 6px;
  border-radius: 9px;
  border: 1.5px solid var(--border-subtle);
  background: var(--bg-input);
  cursor: pointer;
  font-weight: 900;
  font-size: 12px;
  transition: transform 0.12s ease, box-shadow 0.12s ease;
}
.sics-cell-btn:hover {
  transform: translateY(-1px);
  box-shadow: 0 3px 8px rgba(0, 0, 0, 0.15);
}
.sics-cell-btn small {
  font-size: 9.5px;
  font-weight: 700;
  opacity: 0.9;
  margin-top: 1px;
}
.sics-cell--P {
  background: rgba(22, 163, 74, 0.16);
  border-color: rgba(22, 163, 74, 0.55);
  color: #15803d;
}
[data-theme="dark"] .sics-cell--P { color: #4ade80; }
.sics-cell--T {
  background: rgba(217, 119, 6, 0.16);
  border-color: rgba(217, 119, 6, 0.55);
  color: #b45309;
}
[data-theme="dark"] .sics-cell--T { color: #fbbf24; }
.sics-cell--F {
  background: rgba(220, 38, 38, 0.16);
  border-color: rgba(220, 38, 38, 0.55);
  color: #b91c1c;
}
[data-theme="dark"] .sics-cell--F { color: #f87171; }
.sics-cell--J {
  background: rgba(2, 132, 199, 0.16);
  border-color: rgba(2, 132, 199, 0.55);
  color: #0369a1;
}
[data-theme="dark"] .sics-cell--J { color: #38bdf8; }
.sics-cell--D {
  background: rgba(168, 85, 247, 0.16);
  border-color: rgba(168, 85, 247, 0.55);
  color: #7e22ce;
}
[data-theme="dark"] .sics-cell--D { color: #c084fc; }
.sics-cell--L {
  background: rgba(100, 116, 139, 0.14);
  border-color: rgba(100, 116, 139, 0.4);
  color: var(--text-muted);
}

/* 7. Chips de Vínculo Lista A -> Lista B */
.lista-ab-chip {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  font-size: 10.5px;
  font-weight: 800;
  padding: 2px 7px;
  border-radius: 6px;
  background: rgba(22, 163, 74, 0.13);
  color: #15803d;
  border: 1px solid rgba(22, 163, 74, 0.35);
}
[data-theme="dark"] .lista-ab-chip {
  color: #4ade80;
}
.lista-ab-chip--pending {
  background: rgba(217, 119, 6, 0.12);
  color: #b45309;
  border-color: rgba(217, 119, 6, 0.4);
}
[data-theme="dark"] .lista-ab-chip--pending {
  color: #fbbf24;
}
.lista-ab-chip--neutral {
  background: rgba(100, 116, 139, 0.14);
  color: var(--text-muted);
  border-color: rgba(100, 116, 139, 0.35);
}

/* 8. Calculadora Integrada Bs. -> USD (Finanzas: Gasto / Ingreso / Edición — v49.2) */
.bs-calc-panel {
  margin-top: 10px;
  padding: 12px 14px;
  border-radius: 12px;
  background: rgba(245, 223, 0, 0.08);
  border: 1.5px solid rgba(245, 223, 0, 0.45);
  display: flex;
  flex-direction: column;
  gap: 10px;
}
[data-theme="light"] .bs-calc-panel {
  background: #fffbeb;
  border-color: #eab308;
}
.bs-calc-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 6px;
}
.bs-calc-title {
  font-size: 12px;
  font-weight: 900;
  color: var(--gold-readable, #facc15);
  display: flex;
  align-items: center;
  gap: 6px;
}
.bs-calc-chips {
  display: flex;
  gap: 6px;
  flex-wrap: wrap;
}
.bs-calc-rate-chip {
  border: 1px solid var(--border-color);
  background: var(--bg-card);
  color: var(--text-main);
  border-radius: 99px;
  padding: 3px 9px;
  font-size: 11px;
  font-weight: 800;
  cursor: pointer;
  transition: all 0.15s ease;
}
.bs-calc-rate-chip:hover {
  border-color: var(--renacer-gold);
  background: rgba(245, 223, 0, 0.16);
}
.bs-calc-result-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 8px;
  padding: 8px 11px;
  border-radius: 10px;
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
}
.bs-calc-result-val {
  font-family: 'JetBrains Mono', monospace;
  font-size: 18px;
  font-weight: 900;
  color: #16a34a;
}
[data-theme="dark"] .bs-calc-result-val {
  color: #4ade80;
}
.bs-calc-toggle-btn {
  padding: 2px 8px !important;
  font-size: 11px !important;
  font-weight: 800 !important;
  border-radius: 99px !important;
}
.migration-preset-btn {
  border: 1.5px solid rgba(2, 132, 199, 0.55) !important;
  color: #0284c7 !important;
  background: rgba(2, 132, 199, 0.08) !important;
  font-weight: 800 !important;
  padding: 4px 10px !important;
  font-size: 11px !important;
  border-radius: 99px !important;
}
[data-theme="dark"] .migration-preset-btn {
  color: #38bdf8 !important;
  border-color: rgba(56, 189, 248, 0.55) !important;
  background: rgba(56, 189, 248, 0.12) !important;
}

/* v50: Botón destacado MI MESA DE TRABAJO para Enrique Andrade (Administración) */
.sidebar-nav-btn--featured {
  background: linear-gradient(135deg, #f5df00 0%, #eab308 100%) !important;
  border: 2px solid #fef08a !important;
  color: #182254 !important;
  font-weight: 900 !important;
  font-size: 13.5px !important;
  letter-spacing: 0.02em;
  box-shadow: 0 4px 16px rgba(245, 223, 0, 0.38) !important;
  margin-bottom: 6px;
}
.sidebar-nav-btn--featured:hover {
  background: linear-gradient(135deg, #fef08a 0%, #f5df00 100%) !important;
  color: #0f172a !important;
  transform: translateX(3px);
  box-shadow: 0 6px 20px rgba(245, 223, 0, 0.5) !important;
}
.sidebar-nav-btn--featured.active {
  background: linear-gradient(135deg, #f5df00 0%, #facc15 100%) !important;
  border: 2px solid #ffffff !important;
  color: #182254 !important;
  box-shadow: 0 0 0 3px rgba(245, 223, 0, 0.35), 0 6px 20px rgba(245, 223, 0, 0.45) !important;
}
.sidebar-nav-btn--featured .sidebar-badge-count {
  background: #182254 !important;
  color: #f5df00 !important;
  font-weight: 900;
}
.bottom-nav-item--featured {
  color: #f5df00 !important;
  font-weight: 900 !important;
}
.bottom-nav-item--featured.active {
  background: rgba(245, 223, 0, 0.2) !important;
  border-radius: 12px;
  color: #fef08a !important;
}

/* v50: Pill de anclaje por asignación parcial en 4. Servicio */
.partial-assign-anchor-pill {
  margin-top: 6px;
  padding: 6px 10px;
  border-radius: 9px;
  background: rgba(245, 158, 11, 0.14);
  border: 1px dashed rgba(217, 119, 6, 0.55);
  color: #b45309;
  font-size: 11px;
  font-weight: 800;
  display: flex;
  align-items: center;
  gap: 6px;
}
[data-theme="dark"] .partial-assign-anchor-pill {
  color: #fbbf24;
  border-color: rgba(251, 191, 36, 0.55);
  background: rgba(245, 158, 11, 0.16);
}

/* v50: Bloque de cuadre automático de vuelto */
.payment-change-box {
  margin-top: 12px;
  padding: 12px 14px;
  border-radius: 12px;
  background: rgba(2, 132, 199, 0.06);
  border: 1.5px solid rgba(2, 132, 199, 0.35);
}
[data-theme="dark"] .payment-change-box {
  background: rgba(56, 189, 248, 0.08);
  border-color: rgba(56, 189, 248, 0.35);
}

/* v52: Rentabilidad por Ítems y Grupos / Metas */
.profit-subview-bar {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 8px;
  margin-bottom: 12px;
}
.profit-stage-filter-bar {
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  border-radius: 14px;
  padding: 10px 14px;
  margin-bottom: 12px;
  display: flex;
  flex-direction: column;
  gap: 8px;
}
.profit-stage-chips-row {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  align-items: center;
}
.profit-stage-chip {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 5px 10px;
  border-radius: 99px;
  border: 1.5px solid var(--border-color);
  background: var(--bg-input);
  color: var(--text-muted);
  font-size: 11.5px;
  font-weight: 800;
  cursor: pointer;
  transition: all 0.15s ease;
}
.profit-stage-chip:hover {
  border-color: var(--renacer-gold);
  color: var(--text-main);
}
.profit-stage-chip.is-selected {
  background: rgba(245, 223, 0, 0.16);
  border-color: var(--renacer-gold);
  color: var(--gold-readable);
}
.profit-selector-card {
  background: var(--bg-card);
  border: 1.5px solid var(--gold-readable-bdr);
  border-radius: 14px;
  padding: 13px 15px;
  margin-bottom: 12px;
}
.profit-groups-row {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  margin-top: 10px;
}
.profit-group-chip {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 5px 10px;
  border-radius: 99px;
  border: 1px solid var(--border-color);
  background: var(--bg-input);
  color: var(--text-main);
  font-size: 11.5px;
  font-weight: 800;
  cursor: pointer;
  transition: all 0.15s ease;
}
.profit-group-chip:hover {
  border-color: var(--renacer-gold);
  background: rgba(245, 223, 0, 0.12);
}
.profit-group-chip--saved {
  border-color: rgba(2, 132, 199, 0.45);
  background: rgba(2, 132, 199, 0.1);
}
.profit-group-chip.is-active {
  background: #182254;
  border-color: var(--renacer-gold);
  color: #f5df00 !important;
}
.profit-group-chip.is-active * {
  color: #f5df00 !important;
}
.profit-group-del {
  background: rgba(220, 38, 38, 0.18);
  color: #dc2626 !important;
  border: none;
  border-radius: 50%;
  width: 18px;
  height: 18px;
  font-size: 13px;
  line-height: 1;
  font-weight: 900;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0;
  margin-left: 2px;
}
.profit-group-chip.is-active .profit-group-del {
  background: rgba(239, 68, 68, 0.35);
  color: #fecaca !important;
}
.profit-picker-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(230px, 1fr));
  gap: 7px;
  max-height: 235px;
  overflow-y: auto;
  padding-right: 4px;
}
.profit-picker-item {
  display: flex;
  align-items: flex-start;
  gap: 8px;
  padding: 8px 10px;
  border-radius: 10px;
  border: 1.5px solid var(--border-subtle);
  background: var(--bg-input);
  cursor: pointer;
  transition: all 0.14s ease;
  user-select: none;
}
.profit-picker-item:hover {
  border-color: var(--renacer-gold);
}
.profit-picker-item.is-checked {
  border-color: #16a34a;
  background: rgba(22, 163, 74, 0.1);
}
.profit-meta-progress-track {
  width: 100%;
  height: 8px;
  border-radius: 99px;
  background: var(--border-subtle);
  overflow: hidden;
}
.profit-meta-progress-fill {
  height: 100%;
  border-radius: 99px;
  transition: width 0.25s ease;
}
@media print {
  .no-print-in-report {
    display: none !important;
  }
}

/* v52.1: Fecha visible en tarjeta de Orden (Entrada / Salida) + Filtro de Fecha en Producción */
.order-clean-title-row {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 8px;
  width: 100%;
}
.order-clean-title-row .order-clean-brand {
  min-width: 0;
  flex: 1 1 auto;
}
.order-card-dates-box {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 4px;
  flex-shrink: 0;
}
.order-date-pill {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 3px 9px;
  border-radius: 8px;
  font-family: 'JetBrains Mono', monospace;
  font-size: 11px;
  font-weight: 800;
  white-space: nowrap;
  letter-spacing: 0.01em;
}
.order-date-pill--in {
  background: rgba(248, 250, 252, 0.12);
  border: 1px solid rgba(203, 213, 225, 0.35);
  color: #f8fafc;
}
[data-theme="light"] .order-date-pill--in {
  background: #f1f5f9;
  border-color: #cbd5e1;
  color: #182254;
}
.order-date-pill--out {
  background: rgba(22, 163, 74, 0.18);
  border: 1px solid rgba(34, 197, 94, 0.45);
  color: #4ade80;
}
[data-theme="light"] .order-date-pill--out {
  background: #dcfce7;
  border-color: #86efac;
  color: #15803d;
}
.pipeline-date-filter-bar {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  border-radius: 14px;
  padding: 10px 14px;
  margin-bottom: 14px;
}
.pipeline-date-filter-bar.is-filtered {
  border-color: var(--renacer-gold);
  box-shadow: 0 0 0 1px rgba(245, 223, 0, 0.2);
}
.pipeline-date-mode-group {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 6px;
}
.pipeline-date-label {
  font-size: 11.5px;
  font-weight: 900;
  color: var(--text-muted);
  text-transform: uppercase;
  margin-right: 2px;
}
.pipeline-date-mode-btn {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 5px 11px;
  border-radius: 99px;
  border: 1.5px solid var(--border-color);
  background: var(--bg-input);
  color: var(--text-main);
  font-size: 11.5px;
  font-weight: 800;
  cursor: pointer;
  transition: all 0.15s ease;
}
.pipeline-date-mode-btn:hover {
  border-color: var(--renacer-gold);
}
.pipeline-date-mode-btn.active {
  background: #182254;
  border-color: var(--renacer-gold);
  color: #f5df00 !important;
}
.pipeline-date-inputs-group {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 8px;
}
.pipeline-date-field {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  font-size: 11px;
  font-weight: 800;
  color: var(--text-muted);
}
.pipeline-date-field input[type="date"] {
  padding: 5px 8px;
  border-radius: 8px;
  border: 1px solid var(--border-color);
  background: var(--bg-input);
  color: var(--text-main);
  font-size: 11.5px;
  font-weight: 700;
}
.pipeline-date-presets {
  display: inline-flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 5px;
}
.pipeline-date-active-banner {
  flex: 1 0 100%;
  display: flex;
  align-items: center;
  gap: 7px;
  padding: 7px 11px;
  border-radius: 9px;
  background: rgba(245, 223, 0, 0.1);
  border: 1px dashed rgba(245, 223, 0, 0.45);
  color: var(--text-main);
  font-size: 11.5px;
}
[data-theme="light"] .pipeline-date-active-banner {
  background: #fefce8;
  border-color: #eab308;
  color: #182254;
}

/* ==================== v52.9: TASA MANUAL PRINCIPAL + BCV APILADO + GARANTÍA ACTIVA RAYADA ==================== */
.currency-rate-box--stacked {
  flex-direction: column !important;
  align-items: flex-start !important;
  gap: 2px !important;
  padding: 5px 11px !important;
}
.currency-rate-stack-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  width: 100%;
  line-height: 1.2;
}
.currency-rate-value--sm {
  font-size: 12.5px !important;
}
.currency-rate-box--manual {
  background: rgba(245, 223, 0, 0.14) !important;
  border: 1.5px solid rgba(245, 223, 0, 0.7) !important;
  box-shadow: 0 0 12px rgba(245, 223, 0, 0.16);
}
[data-theme="light"] .currency-rates-banner .currency-rate-box--manual {
  background: #fef9c3 !important;
  border: 1.5px solid #ca8a04 !important;
}
[data-theme="light"] .currency-rates-banner .currency-rate-box--manual .currency-rate-label {
  color: #854d0e !important;
}
[data-theme="light"] .currency-rates-banner .currency-rate-box--manual .currency-rate-value {
  color: #182254 !important;
}

.warranty-active-pill {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 4px 10px;
  border-radius: 999px;
  font-size: 11px;
  font-weight: 900;
  color: #ffffff;
  border: 2px solid transparent;
  background:
    linear-gradient(135deg, #dc2626, #991b1b) padding-box,
    repeating-linear-gradient(135deg, #ef4444 0 6px, #ffffff 6px 12px) border-box;
  box-shadow: 0 3px 12px rgba(239, 68, 68, 0.5);
  text-transform: uppercase;
  letter-spacing: 0.3px;
}

.warranty-card-alert-box {
  background: rgba(220, 38, 38, 0.15);
  border: 1px solid rgba(239, 68, 68, 0.45);
  border-left: 4px solid #ef4444;
  color: #fecaca;
  padding: 10px 12px;
  border-radius: 10px;
}
[data-theme="light"] .warranty-card-alert-box {
  background: #fef2f2;
  border: 1px solid #fca5a5;
  border-left: 4px solid #dc2626;
  color: #991b1b;
}
.warranty-summary-kpi-tile {
  background: rgba(15, 23, 42, 0.55);
  border: 1px solid rgba(239, 68, 68, 0.25);
  border-radius: 9px;
  padding: 7px 9px;
  color: #f8fafc;
}
[data-theme="light"] .warranty-summary-kpi-tile {
  background: #ffffff;
  border: 1px solid #fecaca;
  color: #0f172a;
}
.warranty-kpi-val--green { color: #4ade80; }
.warranty-kpi-val--amber { color: #fbbf24; }
.warranty-kpi-val--red   { color: #f87171; }
.warranty-kpi-val--blue  { color: #38bdf8; }
[data-theme="light"] .warranty-kpi-val--green { color: #15803d; }
[data-theme="light"] .warranty-kpi-val--amber { color: #b45309; }
[data-theme="light"] .warranty-kpi-val--red   { color: #dc2626; }
[data-theme="light"] .warranty-kpi-val--blue  { color: #0369a1; }

.pipeline-warranty-alert-btn {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 5px 12px;
  border-radius: 999px;
  font-size: 11.5px;
  font-weight: 900;
  cursor: pointer;
  transition: transform 0.15s ease, box-shadow 0.15s ease;
  margin-left: 6px;
}
.pipeline-warranty-alert-btn.is-idle {
  border: 1.5px dashed var(--border-color);
  background: var(--bg-input);
  color: var(--text-muted);
}
.pipeline-warranty-alert-btn.is-idle .warranty-alert-count {
  background: rgba(148, 163, 184, 0.25);
  color: var(--text-muted);
  border-radius: 999px;
  padding: 1px 7px;
  font-size: 11px;
  font-weight: 900;
}
.pipeline-warranty-alert-btn.is-hot {
  border: 2.5px solid transparent;
  background:
    linear-gradient(135deg, #dc2626, #991b1b) padding-box,
    repeating-linear-gradient(135deg, #ef4444 0 7px, #ffffff 7px 14px) border-box;
  color: #ffffff !important;
  box-shadow: 0 0 16px rgba(239, 68, 68, 0.55);
}
.pipeline-warranty-alert-btn.is-hot:hover {
  transform: translateY(-1px);
  box-shadow: 0 0 22px rgba(239, 68, 68, 0.78);
}
.pipeline-warranty-alert-btn.is-hot .warranty-alert-count {
  background: #ffffff;
  color: #b91c1c;
  border-radius: 999px;
  padding: 1px 7px;
  font-size: 11.5px;
  font-weight: 900;
}
.pipeline-warranty-alert-btn.is-active {
  outline: 2.5px solid var(--renacer-gold);
  outline-offset: 2px;
}

.pipeline-warranty-active-strip {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 10px;
  padding: 10px 14px;
  margin-bottom: 14px;
  border-radius: 12px;
  border: 2.5px solid transparent;
  background:
    linear-gradient(90deg, #b91c1c, #991b1b) padding-box,
    repeating-linear-gradient(135deg, #ef4444 0 10px, #ffffff 10px 20px) border-box;
  color: #ffffff;
  font-size: 12px;
  box-shadow: 0 4px 18px rgba(239, 68, 68, 0.35);
}
.pipeline-warranty-clear-btn {
  background: #ffffff !important;
  color: #991b1b !important;
  border: 1.5px solid #fecaca !important;
  font-weight: 900 !important;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.2);
}
.pipeline-warranty-clear-btn:hover {
  background: #fef2f2 !important;
  color: #7f1d1d !important;
}

.sidebar-backup-json-btn {
  width: 100%;
  margin-top: 6px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 7px;
  padding: 7px 10px;
  border-radius: 10px;
  border: 1px dashed rgba(245, 223, 0, 0.45);
  background: rgba(245, 223, 0, 0.08);
  color: #fde047;
  font-size: 11.5px;
  font-weight: 800;
  cursor: pointer;
  transition: background 0.15s ease;
}
.sidebar-backup-json-btn:hover {
  background: rgba(245, 223, 0, 0.18);
}

/* ==================== v53.0: SUMATORIA POR PAGAR AL PERSONAL (PERSONAL Y COMISIONES) ==================== */
.payroll-payables-strip {
  width: 100%;
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 8px;
  padding-top: 10px;
  margin-top: 4px;
  border-top: 1px dashed var(--border-subtle);
}
.payroll-payable-pill {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 7px 12px;
  border-radius: 10px;
  border: 1.5px solid var(--border-color);
  background: var(--bg-input);
  color: var(--text-main);
  font-size: 12px;
  cursor: pointer;
  transition: transform 0.14s ease, border-color 0.14s ease;
}
.payroll-payable-pill:hover {
  transform: translateY(-1px);
  border-color: var(--renacer-gold);
}
.payroll-pill-lbl {
  font-weight: 800;
  color: var(--text-secondary);
  display: inline-flex;
  align-items: center;
  gap: 5px;
}
.payroll-pill-val {
  font-family: 'JetBrains Mono', monospace;
  font-size: 14px;
  font-weight: 900;
}
.payroll-payable-pill--admin {
  border-color: rgba(56, 189, 248, 0.45);
  background: rgba(56, 189, 248, 0.1);
}
.payroll-payable-pill--admin .payroll-pill-val { color: #38bdf8; }
[data-theme="light"] .payroll-payable-pill--admin { background: #eff6ff; border-color: #93c5fd; }
[data-theme="light"] .payroll-payable-pill--admin .payroll-pill-val { color: #0369a1; }

.payroll-payable-pill--tech {
  border-color: rgba(34, 197, 94, 0.45);
  background: rgba(34, 197, 94, 0.1);
}
.payroll-payable-pill--tech .payroll-pill-val { color: #4ade80; }
[data-theme="light"] .payroll-payable-pill--tech { background: #f0fdf4; border-color: #86efac; }
[data-theme="light"] .payroll-payable-pill--tech .payroll-pill-val { color: #15803d; }

.payroll-payable-pill--ext {
  border-color: rgba(168, 85, 247, 0.45);
  background: rgba(168, 85, 247, 0.1);
}
.payroll-payable-pill--ext .payroll-pill-val { color: #c084fc; }
[data-theme="light"] .payroll-payable-pill--ext { background: #faf5ff; border-color: #d8b4fe; }
[data-theme="light"] .payroll-payable-pill--ext .payroll-pill-val { color: #7e22ce; }

.payroll-payable-pill--total {
  margin-left: auto;
  cursor: default;
  border: 2px solid #ef4444;
  background: linear-gradient(135deg, rgba(220, 38, 38, 0.2), rgba(153, 27, 27, 0.28));
  box-shadow: 0 3px 12px rgba(239, 68, 68, 0.22);
}
.payroll-payable-pill--total .payroll-pill-lbl { color: #fecaca; }
.payroll-payable-pill--total .payroll-pill-val { color: #fde047; font-size: 15.5px; }
[data-theme="light"] .payroll-payable-pill--total {
  background: #fef2f2;
  border-color: #dc2626;
}
[data-theme="light"] .payroll-payable-pill--total .payroll-pill-lbl { color: #991b1b; }
[data-theme="light"] .payroll-payable-pill--total .payroll-pill-val { color: #b91c1c; }

/* v53.2: Selector rápido de Hora (Asistencia Manual SICS) con flechitas ▲/▼ y reloj nativo */
.sics-time-preview-pill {
  font-family: "JetBrains Mono", monospace;
  font-size: 11px;
  font-weight: 800;
  color: var(--gold-readable);
  background: rgba(245, 223, 0, 0.14);
  border: 1px solid rgba(245, 223, 0, 0.35);
  padding: 1px 7px;
  border-radius: 99px;
}
[data-theme="light"] .sics-time-preview-pill {
  color: #182254;
  background: #fef9c3;
  border-color: #eab308;
}
.sics-time-picker-row {
  display: flex;
  align-items: stretch;
  gap: 6px;
}
.sics-time-input {
  flex: 1;
  min-width: 0;
  font-family: "JetBrains Mono", monospace;
  font-weight: 800;
  font-size: 15px;
  text-align: center;
  color-scheme: light;
}
[data-theme="dark"] .sics-time-input {
  color-scheme: dark;
}
.sics-time-step-btn {
  width: 40px;
  flex-shrink: 0;
  border-radius: 10px;
  border: 1.5px solid var(--border-color);
  background: var(--bg-input);
  color: var(--text-main);
  font-size: 14px;
  font-weight: 900;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all 0.14s ease;
  -webkit-tap-highlight-color: transparent;
}
.sics-time-step-btn:hover,
.sics-time-step-btn:active {
  border-color: var(--renacer-gold);
  background: rgba(245, 223, 0, 0.18);
  color: var(--gold-readable);
}
[data-theme="light"] .sics-time-step-btn:hover,
[data-theme="light"] .sics-time-step-btn:active {
  background: #fef9c3;
  color: #182254;
}
.sics-time-quick-row {
  display: flex;
  flex-wrap: wrap;
  gap: 5px;
  margin-top: 6px;
}
.sics-time-chip {
  padding: 4px 8px;
  border-radius: 99px;
  border: 1px solid var(--border-color);
  background: var(--bg-subtle);
  color: var(--text-secondary);
  font-size: 11px;
  font-weight: 800;
  cursor: pointer;
  transition: all 0.14s ease;
  -webkit-tap-highlight-color: transparent;
}
.sics-time-chip:hover,
.sics-time-chip:active {
  border-color: var(--renacer-gold);
  background: rgba(245, 223, 0, 0.18);
  color: var(--text-main);
}
.sics-time-chip--now {
  border-color: rgba(56, 189, 248, 0.45);
  color: #38bdf8;
}
[data-theme="light"] .sics-time-chip--now {
  color: #0369a1;
  background: #eff6ff;
  border-color: #93c5fd;
}
.sics-time-chip--clear {
  margin-left: auto;
  color: #f87171;
  border-color: rgba(239, 68, 68, 0.4);
  padding: 4px 9px;
}
[data-theme="light"] .sics-time-chip--clear {
  color: #dc2626;
  background: #fef2f2;
}

/* ==================== v53.4: VISTA MÓVIL-FIRST "MIS DÍAS ACTIVOS" PARA TRABAJADORES ==================== */
.worker-att-shell {
  display: flex;
  flex-direction: column;
  gap: 14px;
  width: 100%;
  max-width: 820px;
  margin: 0 auto;
  box-sizing: border-box;
}
.worker-att-hero {
  background: var(--bg-card);
  border: 1.5px solid var(--border-subtle);
  border-radius: 18px;
  padding: 15px 16px;
  display: flex;
  flex-direction: column;
  gap: 12px;
  box-shadow: var(--shadow-sm);
}
.worker-att-hero__head {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 10px;
  flex-wrap: wrap;
}
.worker-att-avatar {
  width: 42px;
  height: 42px;
  border-radius: 13px;
  background: linear-gradient(135deg, rgba(245, 223, 0, 0.25), rgba(56, 189, 248, 0.2));
  border: 1.5px solid rgba(245, 223, 0, 0.5);
  color: var(--renacer-gold);
  font-weight: 900;
  font-size: 15px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}
[data-theme="light"] .worker-att-avatar {
  background: #eff6ff;
  border-color: #182254;
  color: #182254;
}
.worker-att-eyebrow {
  font-size: 10px;
  font-weight: 900;
  color: var(--gold-readable, var(--renacer-gold));
  letter-spacing: 0.45px;
  text-transform: uppercase;
}
.worker-att-name {
  margin: 1px 0 0;
  font-size: 17px;
  font-weight: 900;
  color: var(--text-main);
  line-height: 1.2;
}
.worker-att-sub {
  font-size: 11.5px;
  color: var(--text-muted);
  margin-top: 2px;
}
.worker-att-status-pill {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  font-size: 11px;
  font-weight: 900;
  padding: 5px 10px;
  border-radius: 99px;
  white-space: nowrap;
}
.worker-att-status--in {
  background: rgba(34, 197, 94, 0.16);
  color: #22c55e;
  border: 1px solid rgba(34, 197, 94, 0.45);
}
.worker-att-status--lunch {
  background: rgba(245, 158, 11, 0.16);
  color: #f59e0b;
  border: 1px solid rgba(245, 158, 11, 0.45);
}
.worker-att-status--out {
  background: rgba(100, 116, 139, 0.2);
  color: #cbd5e1;
  border: 1px solid rgba(148, 163, 184, 0.4);
}
.worker-att-status--none {
  background: rgba(148, 163, 184, 0.14);
  color: var(--text-muted);
  border: 1px solid var(--border-subtle);
}
[data-theme="light"] .worker-att-status--in { color: #15803d; }
[data-theme="light"] .worker-att-status--lunch { color: #b45309; }
[data-theme="light"] .worker-att-status--out { color: #334155; }

.worker-att-times-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 8px;
}
.worker-att-time-slot {
  background: var(--bg-input);
  border: 1px solid var(--border-subtle);
  border-radius: 11px;
  padding: 8px 9px;
  display: flex;
  flex-direction: column;
  gap: 3px;
  min-width: 0;
}
.worker-att-time-label {
  font-size: 10px;
  font-weight: 800;
  color: var(--text-muted);
  text-transform: uppercase;
  letter-spacing: 0.25px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.worker-att-time-val {
  font-family: 'JetBrains Mono', monospace;
  font-size: 12.5px;
  font-weight: 900;
  color: var(--text-main);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.worker-att-qr-cta {
  width: 100%;
  justify-content: center;
  padding: 12px 16px;
  font-size: 13.5px;
  font-weight: 900;
  border-radius: 12px;
}

.worker-att-week-card {
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  border-radius: 16px;
  padding: 13px 14px;
  display: flex;
  flex-direction: column;
  gap: 10px;
}
.worker-att-section-title {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 6px;
  font-size: 12.5px;
  font-weight: 900;
  color: var(--text-main);
}
.worker-att-legend-mini {
  font-size: 10px;
  font-weight: 700;
  color: var(--text-muted);
}
.worker-att-kpi-row {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 8px;
}
.worker-att-kpi-pill {
  background: var(--bg-input);
  border: 1px solid var(--border-subtle);
  border-radius: 11px;
  padding: 8px 6px;
  text-align: center;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1px;
}
.worker-att-kpi-num {
  font-family: 'JetBrains Mono', monospace;
  font-size: 18px;
  font-weight: 900;
  line-height: 1.1;
}
.worker-att-kpi-lbl {
  font-size: 10px;
  font-weight: 800;
  color: var(--text-muted);
}
.worker-att-week-strip {
  display: grid;
  grid-template-columns: repeat(7, minmax(0, 1fr));
  gap: 5px;
}
.worker-att-week-cell {
  background: var(--bg-input);
  border: 1px solid var(--border-subtle);
  border-radius: 10px;
  padding: 6px 2px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 3px;
  min-width: 0;
}
.worker-att-week-cell.is-today {
  border-color: var(--renacer-gold);
  box-shadow: 0 0 0 1px rgba(245, 223, 0, 0.35);
}
.worker-att-week-dow {
  font-size: 9.5px;
  font-weight: 800;
  color: var(--text-muted);
  text-transform: uppercase;
}
.worker-att-week-num {
  font-family: 'JetBrains Mono', monospace;
  font-size: 11px;
  font-weight: 900;
  color: var(--text-main);
}
.worker-att-daypill {
  width: 24px;
  height: 22px;
  border-radius: 7px;
  font-size: 11px;
  font-weight: 900;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}
.worker-att-daypill--P { background: rgba(34, 197, 94, 0.2); color: #22c55e; }
.worker-att-daypill--T { background: rgba(245, 158, 11, 0.22); color: #f59e0b; }
.worker-att-daypill--F { background: rgba(239, 68, 68, 0.2); color: #ef4444; }
.worker-att-daypill--J { background: rgba(2, 132, 199, 0.2); color: #38bdf8; }
.worker-att-daypill--D { background: rgba(168, 85, 247, 0.2); color: #c084fc; }
.worker-att-daypill--L { background: rgba(148, 163, 184, 0.2); color: #94a3b8; }
.worker-att-daypill--empty { background: transparent; color: var(--text-muted); opacity: 0.5; }
[data-theme="light"] .worker-att-daypill--P { color: #15803d; }
[data-theme="light"] .worker-att-daypill--T { color: #b45309; }
[data-theme="light"] .worker-att-daypill--F { color: #b91c1c; }
[data-theme="light"] .worker-att-daypill--J { color: #0369a1; }
[data-theme="light"] .worker-att-daypill--D { color: #7e22ce; }
.worker-att-week-time {
  font-family: 'JetBrains Mono', monospace;
  font-size: 9px;
  color: var(--text-muted);
  min-height: 11px;
}

.worker-att-history-head {
  font-size: 12px;
  font-weight: 900;
  color: var(--text-muted);
  text-transform: uppercase;
  letter-spacing: 0.4px;
  padding: 2px 2px 0;
}
.worker-att-history-list {
  display: grid;
  grid-template-columns: 1fr;
  gap: 10px;
}
@media (min-width: 769px) {
  .worker-att-history-list {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}
.worker-att-day-card {
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  border-radius: 14px;
  padding: 12px 13px;
  display: flex;
  flex-direction: column;
  gap: 10px;
  box-shadow: var(--shadow-sm);
}
.worker-att-day-card.is-today {
  border-color: rgba(245, 223, 0, 0.55);
}
.worker-att-day-card__top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 8px;
}
.worker-att-day-card__date {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 13px;
  font-weight: 900;
  color: var(--text-main);
}
.worker-att-today-chip {
  font-size: 9.5px;
  font-weight: 900;
  padding: 2px 6px;
  border-radius: 99px;
  background: rgba(245, 223, 0, 0.2);
  color: var(--gold-readable, var(--renacer-gold));
  border: 1px solid rgba(245, 223, 0, 0.45);
}
.worker-att-status-badge {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  font-size: 11px;
  font-weight: 800;
  padding: 3px 9px;
  border-radius: 99px;
  white-space: nowrap;
}
.att-badge--P { background: rgba(34, 197, 94, 0.16); color: #22c55e; }
.att-badge--T { background: rgba(245, 158, 11, 0.18); color: #f59e0b; }
.att-badge--F { background: rgba(239, 68, 68, 0.16); color: #ef4444; }
.att-badge--J { background: rgba(2, 132, 199, 0.16); color: #38bdf8; }
.att-badge--D { background: rgba(168, 85, 247, 0.18); color: #c084fc; }
.att-badge--L { background: rgba(148, 163, 184, 0.18); color: #94a3b8; }
[data-theme="light"] .att-badge--P { color: #15803d; }
[data-theme="light"] .att-badge--T { color: #b45309; }
[data-theme="light"] .att-badge--F { color: #b91c1c; }
[data-theme="light"] .att-badge--J { color: #0369a1; }
[data-theme="light"] .att-badge--D { color: #7e22ce; }

.worker-att-day-card__foot {
  border-top: 1px solid var(--border-subtle);
  padding-top: 8px;
  display: flex;
  flex-direction: column;
  gap: 5px;
}
.worker-att-troquel-row {
  display: flex;
  flex-wrap: wrap;
  gap: 5px;
}
.worker-att-troquel-chip {
  font-size: 10.5px;
  font-weight: 800;
  padding: 2px 7px;
  border-radius: 7px;
  background: rgba(56, 189, 248, 0.12);
  color: #38bdf8;
  border: 1px solid rgba(56, 189, 248, 0.35);
}
[data-theme="light"] .worker-att-troquel-chip {
  color: #0369a1;
  background: #eff6ff;
  border-color: #93c5fd;
}
.worker-att-note {
  font-size: 11px;
  color: var(--text-muted);
  line-height: 1.35;
}
.worker-att-empty {
  background: var(--bg-card);
  border: 1.5px dashed var(--border-subtle);
  border-radius: 14px;
  padding: 26px 16px;
  text-align: center;
  color: var(--text-muted);
}

/* ============================================================================
   v53.5: NAVEGACIÓN SEMANA PASADA EN ASISTENCIA TRABAJADOR
   ============================================================================ */
.worker-att-week-nav {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  flex-wrap: wrap;
}
.worker-att-wk-nav-btn {
  border: 1px solid var(--border-subtle);
  background: var(--bg-input);
  color: var(--text-main);
  font-size: 11px;
  font-weight: 800;
  padding: 4px 9px;
  border-radius: 8px;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  gap: 4px;
  transition: all 0.15s ease;
}
.worker-att-wk-nav-btn:hover:not(:disabled) {
  border-color: var(--renacer-gold);
  color: var(--renacer-gold);
}
.worker-att-wk-nav-btn.is-today-jump {
  background: rgba(245, 223, 0, 0.16);
  border-color: rgba(245, 223, 0, 0.5);
  color: var(--renacer-gold);
}
.worker-att-wk-nav-btn:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}
[data-theme="light"] .worker-att-wk-nav-btn.is-today-jump {
  background: #fef9c3;
  border-color: #ca8a04;
  color: #854d0e;
}

/* ============================================================================
   v53.5: SELECTOR DE MONEDA EN MODAL DE WHATSAPP (Bs. / BCV € / BCV $ / Divisas)
   ============================================================================ */
.wa-currency-bar {
  background: var(--bg-input);
  border: 1px solid var(--border-subtle);
  border-radius: 12px;
  padding: 10px 12px;
  margin-bottom: 12px;
  display: flex;
  flex-direction: column;
  gap: 8px;
}
.wa-currency-bar__head {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 6px;
  font-size: 11.5px;
  font-weight: 800;
  color: var(--text-main);
}
.wa-currency-rate-hint {
  font-size: 11px;
  font-family: 'JetBrains Mono', monospace;
  color: var(--text-muted);
  font-weight: 700;
}
.wa-currency-pills {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}
.wa-currency-pill {
  border: 1.5px solid var(--border-subtle);
  background: var(--bg-card);
  color: var(--text-secondary);
  font-size: 11.5px;
  font-weight: 800;
  padding: 6px 10px;
  border-radius: 9px;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  gap: 5px;
  transition: all 0.15s ease;
}
.wa-currency-pill:hover {
  border-color: var(--renacer-gold);
  color: var(--text-main);
}
.wa-currency-pill.active {
  background: rgba(245, 223, 0, 0.16);
  border-color: var(--renacer-gold);
  color: var(--renacer-gold);
  box-shadow: 0 0 0 1px rgba(245, 223, 0, 0.25);
}
[data-theme="light"] .wa-currency-bar {
  background: #f8fafc;
  border-color: #cbd5e1;
}
[data-theme="light"] .wa-currency-pill {
  background: #ffffff;
  color: #334155;
  border-color: #cbd5e1;
}
[data-theme="light"] .wa-currency-pill.active {
  background: #182254;
  border-color: #182254;
  color: #fde047;
}

/* ============================================================================
   v53.6: EDITOR EDITABLE DE PLANTILLAS DE WHATSAPP (ESTILO BAUHAUS + VISTA PREVIA)
   ============================================================================ */
.wa-mode-header-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  flex-wrap: wrap;
  margin-bottom: 10px;
}
.wa-mode-header-row .wa-mode-tabs {
  margin-bottom: 0;
  flex: 1;
}
.wa-edit-tpl-btn {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 6px 11px;
  border-radius: 10px;
  border: 1.5px solid rgba(34, 197, 94, 0.45);
  background: rgba(34, 197, 94, 0.12);
  color: #4ade80;
  font-size: 11.5px;
  font-weight: 800;
  cursor: pointer;
  white-space: nowrap;
  transition: all 0.15s ease;
}
.wa-edit-tpl-btn:hover {
  background: rgba(34, 197, 94, 0.22);
  border-color: #22c55e;
  color: #bbf7d0;
}
[data-theme="light"] .wa-edit-tpl-btn {
  background: #ecfdf5;
  border-color: #86efac;
  color: #15803d;
}
[data-theme="light"] .wa-edit-tpl-btn:hover {
  background: #dcfce7;
  border-color: #22c55e;
  color: #166534;
}
.wa-tpl-guide-box {
  background: rgba(34, 197, 94, 0.08);
  border: 1px solid rgba(34, 197, 94, 0.35);
  border-radius: 12px;
  padding: 10px 13px;
  margin-bottom: 12px;
  font-size: 12px;
  line-height: 1.48;
  color: var(--text-main);
}
.wa-tpl-guide-box code {
  background: rgba(245, 223, 0, 0.16);
  color: var(--renacer-gold);
  padding: 1px 5px;
  border-radius: 5px;
  font-family: 'JetBrains Mono', monospace;
  font-size: 11px;
  font-weight: 800;
}
[data-theme="light"] .wa-tpl-guide-box {
  background: #f0fdf4;
  border-color: #86efac;
  color: #1e293b;
}
[data-theme="light"] .wa-tpl-guide-box code {
  background: #fef9c3;
  color: #182254;
}
.wa-tpl-vars-bar {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  align-items: center;
  padding: 8px 10px;
  background: var(--bg-input);
  border: 1px solid var(--border-subtle);
  border-radius: 10px;
  margin-bottom: 10px;
}
.wa-tpl-vars-label {
  font-size: 11px;
  font-weight: 800;
  color: var(--text-muted);
  margin-right: 4px;
}
.wa-tpl-var-chip {
  border: 1px solid var(--border-color);
  background: var(--bg-card);
  color: var(--renacer-gold);
  font-family: 'JetBrains Mono', monospace;
  font-size: 11px;
  font-weight: 800;
  padding: 3px 8px;
  border-radius: 7px;
  cursor: pointer;
  transition: all 0.14s ease;
}
.wa-tpl-var-chip:hover {
  border-color: var(--renacer-gold);
  background: rgba(245, 223, 0, 0.14);
  transform: translateY(-1px);
}
[data-theme="light"] .wa-tpl-vars-bar {
  background: #f8fafc;
  border-color: #cbd5e1;
}
[data-theme="light"] .wa-tpl-var-chip {
  background: #ffffff;
  color: #182254;
  border-color: #cbd5e1;
}
[data-theme="light"] .wa-tpl-var-chip:hover {
  background: #182254;
  color: #fde047;
  border-color: #182254;
}
.wa-tpl-textarea {
  width: 100%;
  min-height: 185px;
  padding: 12px;
  border-radius: 12px;
  border: 1.5px solid var(--border-color);
  background: var(--bg-input);
  color: var(--text-main);
  font-family: 'JetBrains Mono', monospace;
  font-size: 12px;
  line-height: 1.5;
  resize: vertical;
}
.wa-tpl-textarea:focus {
  outline: none;
  border-color: #22c55e;
  box-shadow: 0 0 0 2px rgba(34, 197, 94, 0.2);
}
.wa-tpl-preview-card {
  margin-top: 12px;
  border-radius: 12px;
  border: 1px solid rgba(34, 197, 94, 0.35);
  background: rgba(16, 185, 129, 0.06);
  overflow: hidden;
}
.wa-tpl-preview-card__head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  flex-wrap: wrap;
  padding: 7px 12px;
  background: rgba(16, 185, 129, 0.12);
  border-bottom: 1px solid rgba(34, 197, 94, 0.22);
  font-size: 11.5px;
  font-weight: 800;
  color: #4ade80;
}
.wa-tpl-preview-card__body {
  padding: 11px 13px;
  margin: 0;
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  font-size: 12.2px;
  line-height: 1.48;
  white-space: pre-wrap;
  word-break: break-word;
  color: var(--text-main);
  max-height: 210px;
  overflow-y: auto;
}
[data-theme="light"] .wa-tpl-preview-card {
  background: #f0fdf4;
  border-color: #86efac;
}
[data-theme="light"] .wa-tpl-preview-card__head {
  background: #dcfce7;
  color: #166534;
  border-bottom-color: #bbf7d0;
}
[data-theme="light"] .wa-tpl-preview-card__body {
  color: #0f172a;
}

/* ============================================================================
   v53.5: TABLERO KANBAN EN VIVO — EXCLUSIVO DE INICIO
   ============================================================================ */
.home-kanban-shell {
  background: var(--bg-card);
  border: 1px solid var(--border-color);
  border-radius: 18px;
  padding: 16px 18px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}
.home-kanban-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  flex-wrap: wrap;
  gap: 10px;
}
.home-kanban-eyebrow {
  font-size: 10.5px;
  font-weight: 900;
  letter-spacing: 0.65px;
  color: var(--renacer-gold);
  text-transform: uppercase;
  display: flex;
  align-items: center;
  gap: 6px;
}
[data-theme="light"] .home-kanban-eyebrow {
  color: #1d4ed8;
}
.home-kanban-title {
  font-size: 18px;
  font-weight: 900;
  margin: 2px 0 0 0;
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 8px;
  color: var(--text-main);
}
.home-kanban-total-pill {
  font-size: 11px;
  font-weight: 800;
  padding: 2px 9px;
  border-radius: 99px;
  background: rgba(56, 189, 248, 0.16);
  color: #38bdf8;
  border: 1px solid rgba(56, 189, 248, 0.35);
}
[data-theme="light"] .home-kanban-total-pill {
  background: #eff6ff;
  color: #1d4ed8;
  border-color: #bfdbfe;
}
.home-kanban-subtitle {
  font-size: 11.5px;
  color: var(--text-muted);
  margin-top: 2px;
}
.home-kanban-header-actions {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}
.home-kanban-toolbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 10px;
}
.home-kanban-search-wrap {
  position: relative;
  flex: 1 1 240px;
  max-width: 420px;
}
.home-kanban-search-wrap i {
  position: absolute;
  left: 11px;
  top: 50%;
  transform: translateY(-50%);
  color: var(--text-muted);
  font-size: 12px;
  pointer-events: none;
}
.home-kanban-search-input {
  width: 100%;
  padding: 8px 12px 8px 32px;
  border-radius: 10px;
  border: 1.5px solid var(--border-subtle);
  background: var(--bg-input);
  color: var(--text-main);
  font-size: 12.5px;
  font-weight: 600;
  outline: none;
  transition: border-color 0.15s ease;
}
.home-kanban-search-input:focus {
  border-color: var(--renacer-gold);
}
.home-kanban-filters {
  display: flex;
  align-items: center;
  gap: 6px;
  flex-wrap: wrap;
}
.home-kanban-filter-pill {
  border: 1px solid var(--border-subtle);
  background: var(--bg-input);
  color: var(--text-secondary);
  font-size: 11.5px;
  font-weight: 800;
  padding: 6px 10px;
  border-radius: 99px;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  gap: 5px;
  transition: all 0.15s ease;
}
.home-kanban-filter-pill:hover {
  border-color: var(--renacer-gold);
  color: var(--text-main);
}
.home-kanban-filter-pill.active {
  background: var(--renacer-gold);
  border-color: var(--renacer-gold);
  color: #0f172a;
}
[data-theme="light"] .home-kanban-filter-pill.active {
  background: #182254;
  border-color: #182254;
  color: #fde047;
}
.home-kanban-stage-jumps {
  display: flex;
  align-items: center;
  gap: 6px;
  overflow-x: auto;
  padding-bottom: 2px;
  scrollbar-width: thin;
}
.home-kanban-jump-pill {
  flex: 0 0 auto;
  border: 1px solid var(--border-subtle);
  background: var(--bg-input);
  color: var(--text-secondary);
  font-size: 11px;
  font-weight: 800;
  padding: 5px 10px;
  border-radius: 99px;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  gap: 6px;
}
.home-kanban-jump-dot {
  width: 8px;
  height: 8px;
  border-radius: 99px;
  background: var(--col-accent, #38bdf8);
}
.home-kanban-jump-pill strong {
  font-family: 'JetBrains Mono', monospace;
  color: var(--text-main);
}
.home-kanban-columns {
  display: grid;
  grid-template-columns: repeat(6, minmax(0, 1fr));
  gap: 8px;
  overflow-x: visible;
  padding-bottom: 4px;
  align-items: start;
}
.home-kanban-col {
  background: rgba(15, 23, 42, 0.36);
  border: 1px solid var(--border-subtle);
  border-top: 3.5px solid var(--col-accent, #38bdf8);
  border-radius: 13px;
  padding: 8px 6px;
  min-width: 0;
  min-height: 180px;
  display: flex;
  flex-direction: column;
  gap: 7px;
  scroll-snap-align: start;
}
[data-theme="light"] .home-kanban-col {
  background: #f8fafc;
  border-color: #e2e8f0;
  border-top: 3.5px solid var(--col-accent, #0284c7);
}
.home-kanban-col__head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 4px;
  padding: 2px 2px 6px 2px;
  border-bottom: 1px dashed var(--border-subtle);
}
.home-kanban-col__title {
  font-size: 11.5px;
  font-weight: 900;
  color: var(--text-main);
  display: flex;
  align-items: center;
  gap: 5px;
  min-width: 0;
}
.home-kanban-col__title span {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.home-kanban-col__count {
  min-width: 20px;
  height: 20px;
  padding: 0 5px;
  border-radius: 99px;
  background: rgba(148, 163, 184, 0.18);
  color: var(--text-main);
  font-family: 'JetBrains Mono', monospace;
  font-size: 10.5px;
  font-weight: 900;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}
[data-theme="light"] .home-kanban-col__count {
  background: #e2e8f0;
  color: #0f172a;
}
.home-kanban-col__body {
  display: flex;
  flex-direction: column;
  gap: 8px;
  max-height: none;
  overflow-y: visible;
  padding-right: 0;
}
.home-kanban-empty {
  text-align: center;
  padding: 28px 8px;
  font-size: 11.5px;
  color: var(--text-muted);
  font-weight: 600;
  opacity: 0.78;
}
.home-kanban-card {
  background: var(--bg-card);
  border: 1.5px solid var(--border-subtle);
  border-radius: 12px;
  padding: 10px;
  display: flex;
  flex-direction: column;
  gap: 7px;
  box-shadow: 0 3px 10px rgba(0, 0, 0, 0.16);
  transition: transform 0.15s ease, box-shadow 0.15s ease, border-color 0.15s ease;
}
.home-kanban-card:hover {
  transform: translateY(-1px);
  box-shadow: 0 6px 16px rgba(0, 0, 0, 0.24);
  border-color: var(--col-accent, var(--renacer-gold));
}
[data-theme="light"] .home-kanban-card {
  background: #ffffff;
  border-color: #e2e8f0;
  box-shadow: 0 2px 8px rgba(15, 23, 42, 0.06);
}
[data-theme="light"] .home-kanban-card:hover {
  box-shadow: 0 6px 14px rgba(15, 23, 42, 0.11);
}
.home-kanban-card.is-priority {
  border-color: rgba(34, 197, 94, 0.75);
  box-shadow: 0 0 0 1px rgba(34, 197, 94, 0.28);
}
.home-kanban-card.is-qc-returned {
  border-color: rgba(239, 68, 68, 0.85);
  box-shadow: 0 0 0 1px rgba(239, 68, 68, 0.3);
}
.home-kanban-card.is-warranty {
  border: 2px solid #dc2626;
  box-shadow: 0 0 0 2px rgba(220, 38, 38, 0.22);
}
.home-kanban-card__top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 5px;
  flex-wrap: wrap;
}
.home-kanban-troquel {
  border: 1px solid rgba(245, 223, 0, 0.45);
  background: rgba(245, 223, 0, 0.12);
  color: var(--renacer-gold);
  font-family: 'JetBrains Mono', monospace;
  font-size: 11.5px;
  font-weight: 900;
  padding: 2px 7px;
  border-radius: 7px;
  cursor: pointer;
}
[data-theme="light"] .home-kanban-troquel {
  background: #eef2ff;
  border-color: #c7d2fe;
  color: #182254;
}
.home-kanban-badges {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  flex-wrap: wrap;
  justify-content: flex-end;
}
.home-kanban-pill {
  font-size: 9.5px;
  font-weight: 900;
  padding: 2px 6px;
  border-radius: 99px;
  display: inline-flex;
  align-items: center;
  gap: 3px;
  line-height: 1.2;
}
.home-kanban-pill--age {
  background: rgba(148, 163, 184, 0.16);
  color: var(--text-muted);
}
.home-kanban-pill--urgent {
  background: rgba(239, 68, 68, 0.18);
  color: #f87171;
  border: 1px solid rgba(239, 68, 68, 0.45);
}
[data-theme="light"] .home-kanban-pill--urgent {
  background: #fef2f2;
  color: #dc2626;
  border-color: #fecaca;
}
.home-kanban-pill--prio {
  background: rgba(34, 197, 94, 0.18);
  color: #22c55e;
}
.home-kanban-pill--qc {
  background: rgba(239, 68, 68, 0.2);
  color: #ef4444;
}
.home-kanban-pill--warranty {
  background: #dc2626;
  color: #ffffff;
}
.home-kanban-card__title {
  cursor: pointer;
  display: flex;
  flex-direction: column;
  gap: 1px;
}
.home-kanban-card__title strong {
  font-size: 13px;
  font-weight: 900;
  color: var(--text-main);
  line-height: 1.25;
}
.home-kanban-card__sub {
  font-size: 11px;
  color: var(--text-muted);
  font-weight: 600;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.home-kanban-card__meta {
  display: flex;
  flex-direction: column;
  gap: 3px;
  font-size: 11px;
  color: var(--text-secondary);
}
.home-kanban-meta-row {
  display: flex;
  align-items: center;
  gap: 6px;
  min-width: 0;
}
.home-kanban-meta-row i {
  width: 12px;
  text-align: center;
  font-size: 10px;
  color: var(--text-muted);
  flex-shrink: 0;
}
.home-kanban-meta-row span {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.home-kanban-meta-row.is-warn {
  color: #f59e0b;
  font-weight: 700;
}
.home-kanban-card__finance {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 6px;
  padding-top: 6px;
  border-top: 1px dashed var(--border-subtle);
}
.home-kanban-price-stack {
  display: flex;
  flex-direction: column;
  line-height: 1.15;
}
.home-kanban-price {
  font-family: 'JetBrains Mono', monospace;
  font-size: 13px;
  font-weight: 900;
  color: var(--text-main);
}
.home-kanban-debt {
  font-family: 'JetBrains Mono', monospace;
  font-size: 10px;
  font-weight: 800;
  color: #f87171;
}
[data-theme="light"] .home-kanban-debt {
  color: #dc2626;
}
.home-kanban-paid {
  font-size: 10px;
  font-weight: 800;
  color: #22c55e;
}
.home-kanban-price-muted {
  font-size: 11px;
  color: var(--text-muted);
  font-weight: 700;
}
.home-kanban-timer {
  font-family: 'JetBrains Mono', monospace;
  font-size: 10.5px;
  font-weight: 800;
  padding: 2px 7px;
  border-radius: 7px;
  background: rgba(56, 189, 248, 0.14);
  color: #38bdf8;
  white-space: nowrap;
}
[data-theme="light"] .home-kanban-timer {
  background: #e0f2fe;
  color: #0369a1;
}
.home-kanban-card__actions {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 5px;
  padding-top: 4px;
}
.home-kanban-icon-group {
  display: inline-flex;
  align-items: center;
  gap: 4px;
}
.home-kanban-icon-btn {
  position: relative;
  width: 26px;
  height: 26px;
  border-radius: 7px;
  border: 1px solid var(--border-subtle);
  background: var(--bg-input);
  color: var(--text-secondary);
  font-size: 11px;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  transition: all 0.15s ease;
}
.home-kanban-icon-btn:hover {
  border-color: var(--renacer-gold);
  color: var(--text-main);
}
.home-kanban-icon-btn.is-wa {
  color: #22c55e;
}
.home-kanban-icon-btn.is-pay {
  color: #f59e0b;
}
.home-kanban-icon-cnt {
  position: absolute;
  top: -4px;
  right: -4px;
  min-width: 13px;
  height: 13px;
  padding: 0 3px;
  border-radius: 99px;
  background: #0284c7;
  color: #fff;
  font-size: 8.5px;
  font-weight: 900;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}
.home-kanban-cta {
  border: none;
  border-radius: 8px;
  padding: 5px 9px;
  font-size: 11px;
  font-weight: 900;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  gap: 4px;
  white-space: nowrap;
  transition: opacity 0.15s ease, transform 0.12s ease;
}
.home-kanban-cta:hover {
  opacity: 0.92;
  transform: translateY(-0.5px);
}
.home-kanban-cta--next {
  background: #0284c7;
  color: #ffffff;
}
.home-kanban-cta--gold {
  background: var(--renacer-gold);
  color: #0f172a;
}
.home-kanban-cta--qc {
  background: #10b981;
  color: #ffffff;
}
.home-kanban-cta--approve {
  background: #16a34a;
  color: #ffffff;
}
.home-kanban-cta--deliver {
  background: #be185d;
  color: #ffffff;
}
.home-kanban-footer-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 8px;
  padding-top: 6px;
  border-top: 1px dashed var(--border-subtle);
  font-size: 11.5px;
  color: var(--text-muted);
}

@media (min-width: 1024px) {
  .home-kanban-stage-jumps {
    display: none !important;
  }
}

@media (max-width: 1023px) {
  .home-kanban-shell {
    padding: 12px;
  }
  .home-kanban-columns {
    grid-template-columns: repeat(6, minmax(235px, 82vw));
    overflow-x: auto;
    scroll-snap-type: x mandatory;
  }
  .home-kanban-col__body {
    max-height: none;
    overflow-y: visible;
  }
}

/* ============================================================================
   v53.5: KANBAN COMPACTO + BARRA DE PERÍODO + TARJETAS MÓVILES CUENTAS POR PAGAR
   ============================================================================ */
.home-kanban-density-toggle {
  display: inline-flex;
  align-items: center;
  background: var(--bg-input);
  border: 1px solid var(--border-subtle);
  border-radius: 9px;
  padding: 2px;
  gap: 2px;
}
.home-kanban-density-btn {
  border: none;
  background: transparent;
  color: var(--text-muted);
  font-size: 11px;
  font-weight: 800;
  padding: 4px 9px;
  border-radius: 7px;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  gap: 4px;
  transition: all 0.15s ease;
}
.home-kanban-density-btn.active {
  background: var(--renacer-gold);
  color: #0f172a;
}
[data-theme="light"] .home-kanban-density-btn.active {
  background: #182254;
  color: #fde047;
}
.home-kanban-datebar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 8px;
  background: var(--bg-input);
  border: 1px solid var(--border-subtle);
  border-radius: 12px;
  padding: 8px 12px;
}
.home-kanban-date-presets {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  flex-wrap: wrap;
}
.home-kanban-date-label {
  font-size: 11px;
  font-weight: 800;
  color: var(--text-muted);
  margin-right: 2px;
}
.home-kanban-date-pill {
  border: 1px solid var(--border-subtle);
  background: var(--bg-card);
  color: var(--text-secondary);
  font-size: 11px;
  font-weight: 800;
  padding: 4px 10px;
  border-radius: 99px;
  cursor: pointer;
  transition: all 0.15s ease;
}
.home-kanban-date-pill:hover {
  border-color: var(--renacer-gold);
  color: var(--text-main);
}
.home-kanban-date-pill.active {
  background: var(--renacer-gold);
  border-color: var(--renacer-gold);
  color: #0f172a;
}
[data-theme="light"] .home-kanban-date-pill.active {
  background: #182254;
  border-color: #182254;
  color: #fde047;
}
.home-kanban-date-range {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
  font-size: 11px;
  font-weight: 700;
  color: var(--text-muted);
}
.home-kanban-date-range label {
  display: inline-flex;
  align-items: center;
  gap: 5px;
}
.home-kanban-date-range input[type="date"] {
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  color: var(--text-main);
  border-radius: 8px;
  padding: 4px 7px;
  font-size: 11px;
  font-weight: 700;
}
.home-kanban-card--compact {
  padding: 7px 7px;
  gap: 5px;
  min-width: 0;
}
.home-kanban-card--compact .home-kanban-troquel {
  font-size: 10.5px;
  padding: 2px 5px;
}
.home-kanban-card--compact .home-kanban-card__title strong {
  font-size: 12px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.home-kanban-card--compact .home-kanban-card__sub {
  font-size: 10px;
}
.home-kanban-card--compact .home-kanban-icon-btn {
  width: 22px;
  height: 22px;
  font-size: 10px;
}
.home-kanban-card--compact .home-kanban-cta {
  padding: 4px 6px;
  font-size: 10px;
  gap: 3px;
}
.home-kanban-compact-client {
  display: flex;
  align-items: center;
  gap: 5px;
  font-size: 10.5px;
  color: var(--text-secondary);
  font-weight: 600;
  min-width: 0;
}
.home-kanban-compact-client i {
  font-size: 10px;
  color: var(--text-muted);
  flex-shrink: 0;
}
.home-kanban-compact-client span {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.home-kanban-card__actions--compact {
  padding-top: 5px;
  border-top: 1px dashed var(--border-subtle);
  gap: 4px;
}
.ap-mobile-card {
  background: var(--bg-input);
  border: 1px solid var(--border-subtle);
  border-left: 4px solid #ef4444;
  border-radius: 12px;
  padding: 12px;
  display: flex;
  flex-direction: column;
  gap: 10px;
  margin-bottom: 10px;
}
.ap-mobile-card.is-paid {
  border-left-color: #22c55e;
  opacity: 0.88;
}
.ap-mobile-card__top {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 8px;
}
.ap-mobile-card__nums {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 6px;
  background: var(--bg-card);
  border-radius: 9px;
  padding: 7px 9px;
  text-align: center;
}
.ap-mobile-card__nums span {
  display: block;
  font-size: 10px;
  color: var(--text-muted);
  font-weight: 700;
}
.ap-mobile-card__nums strong {
  font-family: 'JetBrains Mono', monospace;
  font-size: 13px;
  font-weight: 900;
}
.ap-mobile-card__actions {
  display: flex;
  align-items: center;
  gap: 6px;
  flex-wrap: wrap;
}

/* ============================================================================
   v53.5: 3 VISTAS EN INICIO (KANBAN / TARJETAS / TABLA) + DRAWER ENTREGADOS
   ============================================================================ */
.home-kanban-stage-chip {
  font-size: 9.5px;
  font-weight: 900;
  padding: 2px 7px;
  border-radius: 99px;
  background: rgba(148, 163, 184, 0.14);
  color: var(--col-accent, #38bdf8);
  border: 1px solid var(--col-accent, #38bdf8);
  white-space: nowrap;
}
.home-kanban-compact-status {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 3px 5px;
  padding-top: 2px;
}
.home-kanban-assign-tag {
  font-size: 9.5px;
  font-weight: 800;
  padding: 2px 5px;
  border-radius: 6px;
  display: inline-flex;
  align-items: center;
  gap: 3px;
  white-space: nowrap;
  max-width: 100%;
  overflow: hidden;
  text-overflow: ellipsis;
}
.home-kanban-assign-tag.is-assigned {
  background: rgba(56, 189, 248, 0.14);
  color: #38bdf8;
}
.home-kanban-assign-tag.is-unassigned {
  background: rgba(245, 158, 11, 0.14);
  color: #f59e0b;
}
[data-theme="light"] .home-kanban-assign-tag.is-assigned {
  background: #e0f2fe;
  color: #0369a1;
}
[data-theme="light"] .home-kanban-assign-tag.is-unassigned {
  background: #fef3c7;
  color: #b45309;
}
.home-kanban-cards-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(235px, 1fr));
  gap: 10px;
}
.home-board-table th,
.home-board-table td {
  padding: 8px 10px;
  font-size: 12px;
}
.home-kanban-closed-drawer {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 12px;
  margin-top: 4px;
}
.home-kanban-closed-col {
  background: var(--bg-input);
  border: 1px solid var(--border-subtle);
  border-radius: 12px;
  padding: 10px 12px;
  display: flex;
  flex-direction: column;
  gap: 8px;
}
.home-kanban-closed-col__head {
  font-size: 11.5px;
  font-weight: 900;
  color: var(--text-main);
  padding-bottom: 6px;
  border-bottom: 1px dashed var(--border-subtle);
}
.home-kanban-closed-list {
  display: flex;
  flex-direction: column;
  gap: 6px;
  max-height: 240px;
  overflow-y: auto;
}
.home-kanban-closed-item {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 6px 8px;
  border-radius: 9px;
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  cursor: pointer;
  font-size: 11.5px;
  transition: border-color 0.15s ease;
}
.home-kanban-closed-item:hover {
  border-color: var(--renacer-gold);
}
.home-kanban-closed-item.is-cancelled {
  opacity: 0.78;
  border-left: 3px solid #ef4444;
}
.home-kanban-closed-veh {
  color: var(--text-main);
  font-weight: 800;
  white-space: nowrap;
}
.home-kanban-closed-cli {
  color: var(--text-muted);
  flex: 1;
  min-width: 0;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.home-kanban-closed-date {
  font-family: 'JetBrains Mono', monospace;
  font-size: 10.5px;
  color: var(--text-muted);
  flex-shrink: 0;
}

/* ============================================================================
   v53.8: PLANTILLAS PERSONALIZADAS WHATSAPP + INVENTARIO DE INSUMOS / MAQUINARIA
   ============================================================================ */
.wa-mode-tab--custom {
  border-style: dashed;
  border-color: rgba(34, 197, 94, 0.55);
}
.wa-mode-tab--custom.active {
  border-style: solid;
  border-color: #22c55e;
  background: rgba(34, 197, 94, 0.16);
  color: #4ade80;
}
[data-theme="light"] .wa-mode-tab--custom.active {
  background: #dcfce7;
  color: #166534;
  border-color: #22c55e;
}

.wa-quick-list-bar {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
  margin-bottom: 10px;
  padding: 9px 11px;
  border-radius: 11px;
  background: rgba(34, 197, 94, 0.08);
  border: 1.5px solid rgba(34, 197, 94, 0.35);
}
.wa-quick-list-bar input {
  flex: 1;
  min-width: 210px;
  padding: 8px 11px;
  border-radius: 9px;
  border: 1.5px solid var(--border-color);
  background: var(--bg-input);
  color: var(--text-main);
  font-size: 12.5px;
}
.wa-quick-list-bar input:focus {
  outline: none;
  border-color: #22c55e;
}

.wa-custom-meta-bar {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
  align-items: flex-end;
  padding: 10px 12px;
  margin-bottom: 10px;
  border-radius: 11px;
  background: rgba(34, 197, 94, 0.07);
  border: 1px solid rgba(34, 197, 94, 0.3);
}

.wa-tpl-add-new-btn {
  border-style: dashed !important;
  border-color: #22c55e !important;
  color: #4ade80 !important;
  background: rgba(34, 197, 94, 0.12) !important;
}
.wa-tpl-add-new-btn:hover {
  background: rgba(34, 197, 94, 0.24) !important;
}
[data-theme="light"] .wa-tpl-add-new-btn {
  color: #15803d !important;
  background: #ecfdf5 !important;
}
[data-theme="light"] .wa-tpl-add-new-btn:hover {
  background: #dcfce7 !important;
}

.inv-subtabs-bar {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  padding: 8px;
  border-radius: 14px;
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
}
.inv-subtab-btn {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  padding: 8px 14px;
  border-radius: 10px;
  border: 1.5px solid var(--border-subtle);
  background: transparent;
  color: var(--text-secondary);
  font-size: 12.5px;
  font-weight: 800;
  cursor: pointer;
  transition: all 0.15s ease;
}
.inv-subtab-btn:hover {
  border-color: var(--renacer-gold);
  color: var(--text-main);
}
.inv-subtab-btn.active {
  background: linear-gradient(135deg, rgba(245, 223, 0, 0.2), rgba(245, 196, 0, 0.1));
  border-color: var(--renacer-gold);
  color: var(--renacer-gold);
}
[data-theme="light"] .inv-subtab-btn.active {
  background: #182254;
  border-color: #182254;
  color: #fde047;
}
.inv-subtab-badge {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 19px;
  height: 19px;
  padding: 0 6px;
  border-radius: 999px;
  font-size: 10.5px;
  font-weight: 900;
  font-family: 'JetBrains Mono', monospace;
}
.inv-subtab-badge--danger {
  background: rgba(239, 68, 68, 0.22);
  color: #f87171;
}
.inv-subtab-badge--gold {
  background: rgba(245, 196, 0, 0.24);
  color: #fde047;
}
[data-theme="light"] .inv-subtab-badge--danger {
  background: #fee2e2;
  color: #b91c1c;
}
[data-theme="light"] .inv-subtab-badge--gold {
  background: #fef3c7;
  color: #92400e;
}

.insumo-cat-pill {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 2px 8px;
  border-radius: 999px;
  font-size: 10px;
  font-weight: 800;
  background: rgba(148, 163, 184, 0.16);
  color: var(--text-muted);
  white-space: nowrap;
}
.insumo-cat-pill--supply {
  background: rgba(14, 165, 233, 0.16);
  color: #38bdf8;
}
.insumo-cat-pill--mach1 {
  background: rgba(245, 158, 11, 0.18);
  color: #fbbf24;
}
.insumo-cat-pill--mach2 {
  background: rgba(168, 85, 247, 0.18);
  color: #c084fc;
}
.insumo-cat-pill--spare {
  background: rgba(34, 197, 94, 0.16);
  color: #4ade80;
}
[data-theme="light"] .insumo-cat-pill--supply {
  background: #e0f2fe;
  color: #0369a1;
}
[data-theme="light"] .insumo-cat-pill--mach1 {
  background: #fef3c7;
  color: #b45309;
}
[data-theme="light"] .insumo-cat-pill--mach2 {
  background: #f3e8ff;
  color: #7e22ce;
}
[data-theme="light"] .insumo-cat-pill--spare {
  background: #dcfce7;
  color: #15803d;
}

.insumo-life-track {
  width: 100%;
  height: 6px;
  border-radius: 999px;
  background: rgba(148, 163, 184, 0.22);
  overflow: hidden;
  margin-top: 3px;
}
.insumo-life-fill {
  height: 100%;
  border-radius: 999px;
  transition: width 0.25s ease;
}

/* ============================================================================
   v53.9: ACCESO LISTA DE COMPRAS EN INICIO + APARTADO INSUMOS PARA TÉCNICOS
   ============================================================================ */
.home-shopping-strip {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 12px;
  padding: 12px 16px;
  border-radius: 16px;
  background: var(--bg-card);
  border: 1.5px solid rgba(245, 223, 0, 0.35);
}
.home-shopping-strip.has-alerts {
  border-color: rgba(245, 158, 11, 0.65);
  background: linear-gradient(135deg, rgba(245, 196, 0, 0.08), rgba(245, 158, 11, 0.04));
}
.home-shopping-strip__left {
  display: flex;
  align-items: center;
  gap: 12px;
  flex: 1;
  min-width: 240px;
}
.home-shopping-strip__icon {
  width: 40px;
  height: 40px;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 18px;
  background: rgba(245, 223, 0, 0.16);
  color: var(--renacer-gold);
  flex-shrink: 0;
}
[data-theme="light"] .home-shopping-strip__icon {
  background: #182254;
  color: #fde047;
}
.home-shopping-strip__preview {
  display: flex;
  flex-wrap: wrap;
  gap: 5px;
  margin-top: 5px;
}
.home-shop-chip {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 2px 8px;
  border-radius: 8px;
  font-size: 11px;
  background: var(--bg-input);
  border: 1px solid var(--border-subtle);
  color: var(--text-main);
}
.home-shop-pill {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 2px 8px;
  border-radius: 999px;
  font-size: 10.5px;
  font-weight: 900;
  font-family: 'JetBrains Mono', monospace;
}
.home-shop-pill--warn {
  background: rgba(245, 158, 11, 0.2);
  color: #fbbf24;
}
.home-shop-pill--danger {
  background: rgba(239, 68, 68, 0.18);
  color: #f87171;
}
.home-shop-pill--info {
  background: rgba(56, 189, 248, 0.18);
  color: #38bdf8;
}
.home-shop-pill--ok {
  background: rgba(34, 197, 94, 0.16);
  color: #4ade80;
}
[data-theme="light"] .home-shop-pill--warn { background: #fef3c7; color: #92400e; }
[data-theme="light"] .home-shop-pill--danger { background: #fee2e2; color: #b91c1c; }
[data-theme="light"] .home-shop-pill--info { background: #e0f2fe; color: #0369a1; }
[data-theme="light"] .home-shop-pill--ok { background: #dcfce7; color: #166534; }

.home-shopping-strip__actions {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}
.home-shop-cta-btn {
  padding: 9px 16px !important;
  font-size: 13px !important;
  font-weight: 900 !important;
  display: inline-flex;
  align-items: center;
  gap: 8px;
  box-shadow: 0 4px 14px rgba(245, 223, 0, 0.24);
}
.home-shop-cta-badge {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 20px;
  height: 20px;
  padding: 0 6px;
  border-radius: 999px;
  background: #182254;
  color: #fde047;
  font-size: 11px;
  font-weight: 900;
  font-family: 'JetBrains Mono', monospace;
}

.tech-insumos-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(265px, 1fr));
  gap: 12px;
}
.tech-insumo-card {
  background: var(--bg-card);
  border: 1.5px solid var(--border-subtle);
  border-radius: 15px;
  padding: 14px;
  display: flex;
  flex-direction: column;
  gap: 9px;
  transition: border-color 0.15s ease;
}
.tech-insumo-card:hover {
  border-color: rgba(56, 189, 248, 0.55);
}
.tech-insumo-card.is-low {
  border-color: rgba(245, 158, 11, 0.55);
}
.tech-insumo-card.is-empty {
  border-color: rgba(239, 68, 68, 0.45);
  opacity: 0.92;
}
.tech-insumo-card__top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 6px;
  flex-wrap: wrap;
}
.tech-insumo-stock-pill {
  padding: 3px 9px;
  border-radius: 999px;
  font-size: 11px;
  font-weight: 900;
  font-family: 'JetBrains Mono', monospace;
}
.tech-insumo-stock-pill.is-ok {
  background: rgba(34, 197, 94, 0.16);
  color: #22c55e;
}
.tech-insumo-stock-pill.is-low {
  background: rgba(245, 158, 11, 0.2);
  color: #f59e0b;
}
.tech-insumo-stock-pill.is-zero {
  background: rgba(239, 68, 68, 0.2);
  color: #ef4444;
}
.tech-insumo-card__name {
  font-size: 15px;
  font-weight: 900;
  color: var(--text-main);
  line-height: 1.3;
}
.tech-insumo-card__meta {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  font-size: 11.5px;
  color: var(--text-muted);
}
.tech-insumo-card__actions {
  display: flex;
  gap: 7px;
  margin-top: auto;
  padding-top: 4px;
}
.tech-insumo-exit-btn {
  flex: 1;
  justify-content: center;
  font-weight: 900 !important;
  padding: 9px 12px !important;
}

.tech-exit-mode-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 8px;
}
.tech-exit-mode-btn {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  gap: 4px;
  padding: 12px 10px;
  border-radius: 12px;
  border: 1.5px solid var(--border-subtle);
  background: var(--bg-input);
  color: var(--text-main);
  cursor: pointer;
  transition: all 0.15s ease;
}
.tech-exit-mode-btn small {
  font-size: 11px;
  color: var(--text-muted);
}
.tech-exit-mode-btn.active {
  border-color: var(--renacer-gold);
  background: rgba(245, 223, 0, 0.12);
  box-shadow: 0 0 0 2px rgba(245, 223, 0, 0.18);
}

/* v54.0: Cobro Agrupado de Varias Facturas ("Cobrar Todo") en Cuentas por Cobrar */
.ar-batch-collect-btn {
  font-weight: 900 !important;
  box-shadow: 0 3px 10px rgba(245, 196, 0, 0.25);
}

.ar-batch-orders-list {
  display: flex;
  flex-direction: column;
  gap: 8px;
  max-height: 245px;
  overflow-y: auto;
  padding-right: 2px;
}

.ar-batch-order-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 10px;
  flex-wrap: wrap;
  padding: 10px 12px;
  border-radius: 11px;
  background: var(--bg-input);
  border: 1.5px solid var(--border-subtle);
  cursor: pointer;
  transition: border-color 0.15s ease, background 0.15s ease;
}

.ar-batch-order-item.is-selected {
  border-color: var(--gold-readable-bdr, rgba(245, 196, 0, 0.55));
  background: rgba(245, 223, 0, 0.06);
}

.ar-batch-order-item.is-unselected {
  opacity: 0.62;
}

.ar-batch-alloc-pill {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  font-size: 10.5px;
  font-weight: 800;
  padding: 2px 8px;
  border-radius: 999px;
  margin-top: 3px;
}

.ar-batch-alloc-pill.is-full {
  background: rgba(34, 197, 94, 0.14);
  color: #16a34a;
  border: 1px solid rgba(34, 197, 94, 0.4);
}

.ar-batch-alloc-pill.is-partial {
  background: rgba(245, 158, 11, 0.16);
  color: #d97706;
  border: 1px solid rgba(245, 158, 11, 0.45);
}

.ar-batch-alloc-pill.is-none {
  background: rgba(148, 163, 184, 0.14);
  color: var(--text-muted);
  border: 1px solid var(--border-subtle);
}

.ar-batch-entries-preview {
  margin-top: 12px;
  padding: 10px 12px;
  border-radius: 12px;
  background: var(--bg-input);
  border: 1px solid var(--border-subtle);
}

.ar-batch-entry-row {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 10px;
  padding: 6px 8px;
  border-radius: 8px;
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  font-size: 11.5px;
}

.ar-batch-entry-row + .ar-batch-entry-row {
  margin-top: 5px;
}

[data-theme="dark"] .ar-batch-alloc-pill.is-full {
  color: #4ade80;
}

[data-theme="dark"] .ar-batch-alloc-pill.is-partial {
  color: #fbbf24;
}

/* ==================== V55.2/V55.3: CHECK-IN ALIADOS EXTERNOS (AMARILLO TERMINAR + AZUL EN PROCESO) Y FIN DE SEMANA LIBRE ==================== */
.btn-ext-checkin-quick {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 3px 10px;
  border-radius: 99px;
  border: 1.5px solid #d97706;
  background: linear-gradient(135deg, #facc15 0%, #f59e0b 100%);
  color: #182254;
  font-size: 10.5px;
  font-weight: 900;
  cursor: pointer;
  transition: transform 0.12s ease, filter 0.15s ease, box-shadow 0.15s ease;
  white-space: nowrap;
  box-shadow: 0 1px 4px rgba(217, 119, 6, 0.25);
}

.btn-ext-checkin-quick:hover {
  filter: brightness(1.05);
  transform: translateY(-1px);
  box-shadow: 0 3px 9px rgba(217, 119, 6, 0.42);
}

[data-theme="dark"] .btn-ext-checkin-quick {
  background: linear-gradient(135deg, #f5df00 0%, #f59e0b 100%);
  border-color: #fde047;
  color: #0b112c;
}

.btn-ext-checkin-edit {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 2px 8px;
  border-radius: 99px;
  border: 1px solid rgba(148, 163, 184, 0.45);
  background: rgba(148, 163, 184, 0.12);
  color: var(--text-muted);
  font-size: 10.5px;
  font-weight: 800;
  cursor: pointer;
  transition: background 0.15s ease, color 0.15s ease;
  white-space: nowrap;
}

.btn-ext-checkin-edit:hover {
  background: rgba(56, 189, 248, 0.2);
  color: #0284c7;
}

[data-theme="dark"] .btn-ext-checkin-edit:hover {
  color: #7dd3fc;
}

.ext-direct-pill--done {
  background: rgba(22, 163, 74, 0.16);
  color: #15803d;
  border-color: rgba(22, 163, 74, 0.5);
}

[data-theme="dark"] .ext-direct-pill--done {
  color: #4ade80;
}

.ext-direct-pill--exec {
  background: rgba(56, 189, 248, 0.16);
  color: #0284c7;
  border-color: rgba(56, 189, 248, 0.55);
}

[data-theme="dark"] .ext-direct-pill--exec {
  color: #38bdf8;
}

.ext-direct-pill--pending {
  background: rgba(245, 158, 11, 0.16);
  color: #b45309;
  border-color: rgba(245, 158, 11, 0.55);
}

[data-theme="dark"] .ext-direct-pill--pending {
  color: #fbbf24;
}

.assignee-task-chip.is-ext-pending {
  border-style: dashed;
  border-color: rgba(56, 189, 248, 0.5);
  background: rgba(56, 189, 248, 0.08);
}

.order-clean-assignee-row.is-ext-awaiting {
  border-left: 3px solid #38bdf8;
}

.sics-cell--L-auto {
  border-style: dashed;
  opacity: 0.88;
}

.sics-cell--L-auto:hover {
  opacity: 1;
  border-style: solid;
}

/* ==================== V55.5: MODAL WHATSAPP CON FOTOS DIRECTAS (ESTILO BAUHAUS) + BITÁCORA MULTIFOTO ==================== */
.wa-tab-photo-dot {
  display: inline-flex;
  align-items: center;
  gap: 3px;
  margin-left: 5px;
  padding: 1px 6px;
  border-radius: 99px;
  font-size: 9.5px;
  font-weight: 900;
  background: rgba(16, 185, 129, 0.18);
  color: #10b981;
  border: 1px solid rgba(16, 185, 129, 0.35);
}

.wa-mode-tab.active .wa-tab-photo-dot {
  background: rgba(16, 185, 129, 0.28);
  color: #a7f3d0;
  border-color: rgba(167, 243, 208, 0.5);
}

[data-theme="light"] .wa-tab-photo-dot {
  background: rgba(5, 150, 105, 0.13);
  color: #047857;
  border-color: rgba(5, 150, 105, 0.35);
}

[data-theme="light"] .wa-mode-tab.active .wa-tab-photo-dot {
  background: rgba(245, 223, 0, 0.22);
  color: #fde047;
  border-color: rgba(245, 223, 0, 0.45);
}

.wa-photo-picker-box {
  display: flex;
  flex-direction: column;
  gap: 10px;
  padding: 12px 14px;
  border-radius: 14px;
  margin-bottom: 12px;
  background: linear-gradient(135deg, rgba(16, 185, 129, 0.10), rgba(5, 150, 105, 0.05));
  border: 1.5px solid rgba(16, 185, 129, 0.36);
}

.wa-photo-picker-box.is-entry-scope {
  background: linear-gradient(135deg, rgba(14, 165, 233, 0.10), rgba(2, 132, 199, 0.05));
  border-color: rgba(56, 189, 248, 0.38);
}

[data-theme="light"] .wa-photo-picker-box {
  background: linear-gradient(135deg, rgba(5, 150, 105, 0.07), rgba(16, 185, 129, 0.03));
  border-color: rgba(5, 150, 105, 0.34);
}

[data-theme="light"] .wa-photo-picker-box.is-entry-scope {
  background: linear-gradient(135deg, rgba(2, 132, 199, 0.07), rgba(14, 165, 233, 0.03));
  border-color: rgba(2, 132, 199, 0.32);
}

.wa-photo-picker-head {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}

.wa-photo-toggle-label {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  flex-wrap: wrap;
  cursor: pointer;
  font-weight: 800;
  font-size: 12.5px;
  color: var(--text-main);
}

.wa-photo-toggle-label input[type="checkbox"] {
  width: 16px;
  height: 16px;
  accent-color: #10b981;
  cursor: pointer;
}

.wa-photo-picker-box.is-entry-scope .wa-photo-toggle-label input[type="checkbox"] {
  accent-color: #0284c7;
}

.wa-photo-status-pill {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 2px 8px;
  border-radius: 99px;
  font-size: 10.5px;
  font-weight: 800;
  border: 1px solid transparent;
}

.wa-photo-status-pill.is-ok {
  background: rgba(16, 185, 129, 0.18);
  color: #34d399;
  border-color: rgba(16, 185, 129, 0.4);
}

.wa-photo-status-pill.is-info {
  background: rgba(56, 189, 248, 0.16);
  color: #38bdf8;
  border-color: rgba(56, 189, 248, 0.4);
}

.wa-photo-status-pill.is-warn {
  background: rgba(245, 158, 11, 0.16);
  color: #fbbf24;
  border-color: rgba(245, 158, 11, 0.4);
}

.wa-photo-status-pill.is-muted {
  background: rgba(148, 163, 184, 0.16);
  color: var(--text-muted);
  border-color: var(--border-subtle);
}

[data-theme="light"] .wa-photo-status-pill.is-ok {
  background: #dcfce7;
  color: #15803d;
  border-color: #86efac;
}

[data-theme="light"] .wa-photo-status-pill.is-info {
  background: #e0f2fe;
  color: #0369a1;
  border-color: #7dd3fc;
}

[data-theme="light"] .wa-photo-status-pill.is-warn {
  background: #fef3c7;
  color: #b45309;
  border-color: #fcd34d;
}

.wa-photo-empty-box {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 12px;
  border-radius: 11px;
  border: 1.5px dashed rgba(16, 185, 129, 0.35);
  background: var(--bg-card);
  font-size: 12px;
  color: var(--text-muted);
  line-height: 1.4;
}

.wa-photo-picker-box.is-entry-scope .wa-photo-empty-box {
  border-color: rgba(56, 189, 248, 0.38);
}

.wa-photo-preview-card {
  display: flex;
  align-items: flex-start;
  gap: 11px;
  padding: 10px;
  border-radius: 12px;
  border: 1.5px solid rgba(16, 185, 129, 0.34);
  background: var(--bg-card);
  transition: opacity 0.18s ease, filter 0.18s ease, border-color 0.18s ease;
}

.wa-photo-picker-box.is-entry-scope .wa-photo-preview-card {
  border-color: rgba(56, 189, 248, 0.36);
}

.wa-photo-preview-card.is-skipped {
  opacity: 0.6;
  filter: grayscale(0.45);
  border-style: dashed;
  border-color: var(--border-color);
}

.wa-photo-preview-card img {
  width: 74px;
  height: 74px;
  object-fit: cover;
  border-radius: 10px;
  border: 1.5px solid rgba(16, 185, 129, 0.45);
  cursor: zoom-in;
  flex-shrink: 0;
}

.wa-photo-picker-box.is-entry-scope .wa-photo-preview-card img {
  border-color: rgba(56, 189, 248, 0.45);
}

.wa-photo-thumbs-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 6px;
  margin-bottom: 6px;
  flex-wrap: wrap;
}

.wa-photo-thumbs-grid {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
}

.wa-photo-chip-btn {
  position: relative;
  padding: 4px;
  border: 2px solid var(--border-color);
  border-radius: 11px;
  background: var(--bg-card);
  width: 84px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
  cursor: pointer;
  transition: transform 0.14s ease, border-color 0.14s ease, box-shadow 0.14s ease, background 0.14s ease;
  text-align: center;
}

.wa-photo-chip-btn:hover {
  transform: translateY(-1px);
  border-color: rgba(16, 185, 129, 0.65);
}

.wa-photo-chip-btn.is-selected {
  border-color: #10b981;
  background: rgba(16, 185, 129, 0.10);
  box-shadow: 0 0 0 2px rgba(16, 185, 129, 0.24);
}

.wa-photo-picker-box.is-entry-scope .wa-photo-chip-btn.is-selected {
  border-color: #0284c7;
  background: rgba(14, 165, 233, 0.10);
  box-shadow: 0 0 0 2px rgba(14, 165, 233, 0.24);
}

.wa-photo-chip-btn img {
  width: 72px;
  height: 56px;
  object-fit: cover;
  border-radius: 7px;
  display: block;
}

.wa-photo-chip-check {
  position: absolute;
  top: 6px;
  right: 6px;
  width: 19px;
  height: 19px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 9px;
  background: rgba(15, 23, 42, 0.72);
  color: #ffffff;
  border: 1.5px solid rgba(255, 255, 255, 0.88);
}

.wa-photo-chip-btn.is-selected .wa-photo-chip-check {
  background: #059669;
  border-color: #ffffff;
}

.wa-photo-picker-box.is-entry-scope .wa-photo-chip-btn.is-selected .wa-photo-chip-check {
  background: #0284c7;
}

.wa-photo-chip-label {
  width: 100%;
  font-size: 9.5px;
  font-weight: 800;
  line-height: 1.2;
  color: var(--text-main);
  overflow: hidden;
  text-overflow: ellipsis;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  word-break: break-word;
}

.wa-photo-hd-link-toggle {
  display: flex;
  align-items: center;
  gap: 7px;
  cursor: pointer;
  font-weight: 700;
  font-size: 11.5px;
  color: var(--text-secondary);
}

.wa-photo-hd-link-toggle input[type="checkbox"] {
  width: 14px;
  height: 14px;
  accent-color: #10b981;
  cursor: pointer;
}

.wa-photo-videos-note {
  display: flex;
  align-items: center;
  gap: 6px;
  flex-wrap: wrap;
  padding: 6px 10px;
  border-radius: 9px;
  background: rgba(248, 113, 113, 0.08);
  border: 1px dashed rgba(248, 113, 113, 0.35);
  font-size: 11px;
  color: var(--text-muted);
}

.wa-modal-footer-inner {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 8px;
  width: 100%;
}

.wa-modal-footer-group {
  display: flex;
  align-items: center;
  gap: 6px;
  flex-wrap: wrap;
}

/* Bitácora: Tira de previsualización multi-foto antes de publicar y álbum agrupado */
.crm-staged-strip {
  margin-top: 10px;
  padding: 10px 12px;
  border-radius: 12px;
  background: var(--bg-subtle);
  border: 1.5px solid rgba(56, 189, 248, 0.35);
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.crm-staged-strip.hidden {
  display: none;
}

.crm-staged-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
  font-size: 11.5px;
  font-weight: 800;
  color: var(--text-main);
}

.crm-staged-grid {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
  align-items: flex-start;
}

.crm-staged-item {
  position: relative;
  width: 74px;
  height: 74px;
  border-radius: 10px;
  overflow: hidden;
  border: 1.5px solid var(--border-color);
  background: #0f172a;
  flex-shrink: 0;
}

.crm-staged-item.is-uploaded {
  border-color: #22c55e;
}

.crm-staged-item.is-error {
  border-color: #ef4444;
}

.crm-staged-item img,
.crm-staged-item video {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.crm-staged-remove {
  position: absolute;
  top: 3px;
  right: 3px;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  border: 1.5px solid #ffffff;
  background: rgba(220, 38, 38, 0.94);
  color: #ffffff;
  font-size: 12px;
  line-height: 1;
  font-weight: 900;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  z-index: 3;
}

.crm-staged-badge {
  position: absolute;
  left: 3px;
  bottom: 3px;
  padding: 1px 5px;
  border-radius: 6px;
  font-size: 9px;
  font-weight: 800;
  background: rgba(15, 23, 42, 0.82);
  color: #e2e8f0;
  display: inline-flex;
  align-items: center;
  gap: 3px;
}

.crm-staged-badge.is-ok {
  color: #4ade80;
}

.crm-staged-badge.is-err {
  color: #f87171;
}

.crm-msg-photo-grid {
  margin-top: 8px;
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(110px, 1fr));
  gap: 7px;
  max-width: 420px;
}

.crm-msg-photo-grid .crm-msg-photo {
  margin-top: 0;
  width: 100%;
  max-width: none;
  height: 112px;
  max-height: 112px;
  object-fit: cover;
  border-radius: 8px;
}

.crm-msg-batch-pill {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 1px 7px;
  border-radius: 99px;
  font-size: 10px;
  font-weight: 800;
  background: rgba(56, 189, 248, 0.16);
  color: #38bdf8;
  margin-left: 6px;
}

[data-theme="light"] .crm-msg-batch-pill {
  background: #e0f2fe;
  color: #0369a1;
}

/* ==================== V55.6: ACTIVIDAD DE LA APP Y DISPOSITIVOS (DEBAJO DE ASISTENCIA — SOLO GERENCIA) ==================== */
.dev-act-section {
  margin-top: 20px;
  border-radius: 16px;
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  box-shadow: 0 4px 18px rgba(0, 0, 0, 0.14);
  overflow: hidden;
}

[data-theme="light"] .dev-act-section {
  border-color: #cbd5e1;
  box-shadow: 0 2px 12px rgba(15, 23, 42, 0.06);
}

.dev-act-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 10px;
  padding: 13px 16px;
  background: linear-gradient(135deg, rgba(24, 34, 84, 0.22), rgba(15, 23, 42, 0.12));
  border-bottom: 1px solid var(--border-subtle);
}

[data-theme="light"] .dev-act-header {
  background: linear-gradient(135deg, #f8fafc, #f1f5f9);
  border-bottom-color: #e2e8f0;
}

.dev-act-title-wrap {
  display: flex;
  align-items: center;
  gap: 10px;
  min-width: 0;
}

.dev-act-icon-box {
  width: 34px;
  height: 34px;
  border-radius: 10px;
  background: rgba(56, 189, 248, 0.14);
  border: 1px solid rgba(56, 189, 248, 0.35);
  color: #38bdf8;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 15px;
  flex-shrink: 0;
}

[data-theme="light"] .dev-act-icon-box {
  background: #e0f2fe;
  border-color: #7dd3fc;
  color: #0369a1;
}

.dev-act-title {
  font-size: 14px;
  font-weight: 900;
  color: var(--text-main);
  line-height: 1.25;
}

.dev-act-subtitle {
  font-size: 11.5px;
  color: var(--text-muted);
  font-weight: 600;
  margin-top: 2px;
}

.dev-act-header-right {
  display: flex;
  align-items: center;
  gap: 6px;
  flex-wrap: wrap;
}

.dev-act-summary-pill {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 4px 9px;
  border-radius: 99px;
  font-size: 11px;
  font-weight: 800;
  border: 1px solid var(--border-subtle);
  background: var(--bg-subtle);
  color: var(--text-main);
  white-space: nowrap;
}

.dev-act-summary-pill.is-online {
  background: rgba(34, 197, 94, 0.14);
  border-color: rgba(34, 197, 94, 0.42);
  color: #4ade80;
}

.dev-act-summary-pill.is-today {
  background: rgba(56, 189, 248, 0.14);
  border-color: rgba(56, 189, 248, 0.4);
  color: #38bdf8;
}

.dev-act-summary-pill.is-absent {
  background: rgba(148, 163, 184, 0.14);
  border-color: rgba(148, 163, 184, 0.35);
  color: var(--text-muted);
}

[data-theme="light"] .dev-act-summary-pill.is-online {
  background: #dcfce7;
  border-color: #86efac;
  color: #15803d;
}

[data-theme="light"] .dev-act-summary-pill.is-today {
  background: #e0f2fe;
  border-color: #7dd3fc;
  color: #0369a1;
}

[data-theme="light"] .dev-act-summary-pill.is-absent {
  background: #f1f5f9;
  border-color: #cbd5e1;
  color: #475569;
}

.dev-presence-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  display: inline-block;
  flex-shrink: 0;
}

.dev-presence-dot.is-online {
  background: #22c55e;
  box-shadow: 0 0 0 3px rgba(34, 197, 94, 0.28);
  animation: devPulseGreen 2s infinite;
}

.dev-presence-dot.is-recent {
  background: #f59e0b;
  box-shadow: 0 0 0 2px rgba(245, 158, 11, 0.22);
}

.dev-presence-dot.is-today {
  background: #38bdf8;
}

.dev-presence-dot.is-absent {
  background: #94a3b8;
  opacity: 0.7;
}

@keyframes devPulseGreen {
  0%, 100% { box-shadow: 0 0 0 2px rgba(34, 197, 94, 0.28); }
  50% { box-shadow: 0 0 0 5px rgba(34, 197, 94, 0.08); }
}

.dev-act-body {
  padding: 13px 16px 16px;
}

.dev-act-tabs {
  display: flex;
  gap: 6px;
  flex-wrap: wrap;
  margin-bottom: 13px;
}

.dev-act-tab-btn {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 6px 12px;
  border-radius: 10px;
  border: 1.5px solid var(--border-subtle);
  background: var(--bg-subtle);
  color: var(--text-secondary);
  font-size: 12px;
  font-weight: 800;
  cursor: pointer;
  transition: all 0.15s ease;
}

.dev-act-tab-btn:hover {
  border-color: var(--renacer-gold);
  color: var(--text-main);
}

.dev-act-tab-btn.active {
  background: #182254;
  border-color: var(--renacer-gold);
  color: #fde047;
}

[data-theme="light"] .dev-act-tab-btn {
  background: #f8fafc;
  border-color: #cbd5e1;
  color: #334155;
}

[data-theme="light"] .dev-act-tab-btn.active {
  background: #182254;
  border-color: #182254;
  color: #fde047;
}

.dev-act-block-title {
  font-size: 11.5px;
  font-weight: 900;
  text-transform: uppercase;
  letter-spacing: 0.4px;
  color: var(--text-muted);
  margin: 0 0 8px;
  display: flex;
  align-items: center;
  gap: 6px;
}

.dev-act-users-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 10px;
}

.dev-act-user-card {
  padding: 11px 12px;
  border-radius: 12px;
  background: var(--bg-subtle);
  border: 1px solid var(--border-subtle);
  display: flex;
  flex-direction: column;
  gap: 7px;
  min-width: 0;
}

.dev-act-user-card.is-online {
  border-color: rgba(34, 197, 94, 0.45);
  background: linear-gradient(135deg, rgba(34, 197, 94, 0.08), var(--bg-subtle));
}

.dev-act-user-card.is-cross {
  border-color: rgba(245, 158, 11, 0.55);
}

[data-theme="light"] .dev-act-user-card {
  background: #ffffff;
  border-color: #e2e8f0;
}

[data-theme="light"] .dev-act-user-card.is-online {
  background: linear-gradient(135deg, #f0fdf4, #ffffff);
  border-color: #86efac;
}

.dev-act-card-top {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 8px;
}

.dev-act-user-name {
  font-size: 13.5px;
  font-weight: 800;
  color: var(--text-main);
  word-break: break-word;
}

.dev-act-user-role {
  font-size: 10.5px;
  font-weight: 700;
  color: var(--text-muted);
}

.dev-act-presence-pill {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 3px 8px;
  border-radius: 99px;
  font-size: 10.5px;
  font-weight: 800;
  white-space: nowrap;
  flex-shrink: 0;
}

.dev-act-presence-pill.is-online {
  background: rgba(34, 197, 94, 0.16);
  color: #4ade80;
  border: 1px solid rgba(34, 197, 94, 0.42);
}

.dev-act-presence-pill.is-recent {
  background: rgba(245, 158, 11, 0.16);
  color: #fbbf24;
  border: 1px solid rgba(245, 158, 11, 0.42);
}

.dev-act-presence-pill.is-today {
  background: rgba(56, 189, 248, 0.15);
  color: #38bdf8;
  border: 1px solid rgba(56, 189, 248, 0.4);
}

.dev-act-presence-pill.is-absent {
  background: rgba(148, 163, 184, 0.14);
  color: var(--text-muted);
  border: 1px solid var(--border-subtle);
}

[data-theme="light"] .dev-act-presence-pill.is-online {
  background: #dcfce7;
  color: #15803d;
  border-color: #86efac;
}

[data-theme="light"] .dev-act-presence-pill.is-recent {
  background: #fef3c7;
  color: #b45309;
  border-color: #fcd34d;
}

[data-theme="light"] .dev-act-presence-pill.is-today {
  background: #e0f2fe;
  color: #0369a1;
  border-color: #7dd3fc;
}

.dev-act-meta-row {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 6px;
  font-size: 11.5px;
  color: var(--text-secondary);
}

.dev-act-chip {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 2px 7px;
  border-radius: 7px;
  font-size: 10.5px;
  font-weight: 800;
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  color: var(--text-main);
  max-width: 100%;
  word-break: break-word;
}

[data-theme="light"] .dev-act-chip {
  background: #f8fafc;
  border-color: #cbd5e1;
}

.dev-act-chip--count {
  background: rgba(56, 189, 248, 0.14);
  border-color: rgba(56, 189, 248, 0.35);
  color: #38bdf8;
}

[data-theme="light"] .dev-act-chip--count {
  background: #e0f2fe;
  color: #0369a1;
}

.dev-act-chip--ver-ok {
  background: rgba(34, 197, 94, 0.12);
  border-color: rgba(34, 197, 94, 0.32);
  color: #4ade80;
}

.dev-act-chip--ver-old {
  background: rgba(239, 68, 68, 0.14);
  border-color: rgba(239, 68, 68, 0.42);
  color: #f87171;
}

[data-theme="light"] .dev-act-chip--ver-ok {
  background: #dcfce7;
  color: #15803d;
}

[data-theme="light"] .dev-act-chip--ver-old {
  background: #fee2e2;
  color: #b91c1c;
}

.dev-act-cross-alert {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  flex-wrap: wrap;
  padding: 5px 9px;
  border-radius: 9px;
  background: rgba(245, 158, 11, 0.14);
  border: 1px solid rgba(245, 158, 11, 0.48);
  color: #fbbf24;
  font-size: 11px;
  font-weight: 800;
  line-height: 1.35;
}

[data-theme="light"] .dev-act-cross-alert {
  background: #fffbeb;
  border-color: #f59e0b;
  color: #92400e;
}

.dev-act-absent-box {
  margin-top: 14px;
  padding: 11px 13px;
  border-radius: 12px;
  background: rgba(148, 163, 184, 0.08);
  border: 1px dashed rgba(148, 163, 184, 0.42);
}

[data-theme="light"] .dev-act-absent-box {
  background: #f8fafc;
  border-color: #cbd5e1;
}

.dev-act-absent-list {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.dev-act-absent-item {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 5px 10px;
  border-radius: 9px;
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  font-size: 11.5px;
  color: var(--text-main);
}

.dev-act-device-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 10px;
}

.dev-act-device-card {
  padding: 12px 13px;
  border-radius: 12px;
  background: var(--bg-subtle);
  border: 1px solid var(--border-subtle);
  display: flex;
  flex-direction: column;
  gap: 8px;
  min-width: 0;
}

.dev-act-device-card.is-cross {
  border-color: rgba(245, 158, 11, 0.55);
}

[data-theme="light"] .dev-act-device-card {
  background: #ffffff;
  border-color: #e2e8f0;
}

.dev-act-accounts-chips {
  display: flex;
  flex-wrap: wrap;
  gap: 5px;
}

.dev-act-history-filters {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
  align-items: center;
  margin-bottom: 10px;
}

.dev-act-history-filters select {
  padding: 6px 9px;
  border-radius: 9px;
  border: 1px solid var(--border-color);
  background: var(--bg-input);
  color: var(--text-main);
  font-size: 12px;
  font-weight: 700;
  max-width: 100%;
  min-width: 0;
  flex: 1 1 150px;
}

.dev-act-history-list {
  display: flex;
  flex-direction: column;
  gap: 7px;
  max-height: 420px;
  overflow-y: auto;
}

.dev-act-log-row {
  padding: 9px 11px;
  border-radius: 10px;
  background: var(--bg-subtle);
  border: 1px solid var(--border-subtle);
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.dev-act-log-row.is-cross {
  border-left: 3px solid #f59e0b;
}

[data-theme="light"] .dev-act-log-row {
  background: #ffffff;
  border-color: #e2e8f0;
}

.dev-act-log-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 6px;
}

.dev-act-log-time {
  font-family: 'JetBrains Mono', monospace;
  font-size: 11px;
  font-weight: 700;
  color: var(--text-muted);
}

.dev-act-log-meta {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 6px;
  font-size: 11.5px;
  color: var(--text-secondary);
  word-break: break-word;
}

@media (max-width: 520px) {
  .dev-act-header {
    padding: 11px 12px;
  }
  .dev-act-body {
    padding: 11px 12px 13px;
  }
  .dev-act-users-grid,
  .dev-act-device-grid {
    grid-template-columns: 1fr;
  }
  .dev-act-tabs {
    gap: 5px;
  }
  .dev-act-tab-btn {
    padding: 6px 9px;
    font-size: 11px;
  }
  .dev-act-history-filters select {
    flex: 1 1 130px;
    font-size: 11.5px;
    padding: 6px 8px;
  }
}

/* ==================== V55.7: RETIRAR EQUIPO + CUMPLEAÑOS EN FICHA DEL TRABAJADOR ==================== */
.dev-act-card-actions {
  display: flex;
  justify-content: flex-end;
  align-items: center;
  gap: 6px;
  flex-wrap: wrap;
  margin-top: auto;
  padding-top: 4px;
}

.dev-act-btn-remove {
  color: #f87171 !important;
  border-color: rgba(239, 68, 68, 0.42) !important;
}

.dev-act-btn-remove:hover {
  background: rgba(239, 68, 68, 0.14) !important;
  border-color: rgba(239, 68, 68, 0.72) !important;
}

[data-theme="light"] .dev-act-btn-remove {
  color: #dc2626 !important;
  border-color: #fca5a5 !important;
}

.worker-birthday-pill {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 2px 9px;
  border-radius: 99px;
  font-size: 11px;
  font-weight: 800;
  white-space: nowrap;
}

.worker-birthday-pill--today {
  background: rgba(245, 223, 0, 0.2);
  border: 1px solid rgba(245, 223, 0, 0.65);
  color: var(--renacer-gold);
}

.worker-birthday-pill--soon {
  background: rgba(56, 189, 248, 0.16);
  border: 1px solid rgba(56, 189, 248, 0.48);
  color: #38bdf8;
}

[data-theme="light"] .worker-birthday-pill--today {
  background: #fef9c3;
  border-color: #eab308;
  color: #854d0e;
}

[data-theme="light"] .worker-birthday-pill--soon {
  background: #e0f2fe;
  border-color: #38bdf8;
  color: #0369a1;
}

/* ==================== V55.8: CHECKLIST PARCIAL POR TAREA Y CONTADOR X/Y ==================== */
.assignee-progress-pill {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 2px 8px;
  border-radius: 99px;
  font-family: 'JetBrains Mono', monospace;
  font-size: 10.5px;
  font-weight: 900;
  letter-spacing: 0.2px;
  background: rgba(148, 163, 184, 0.14);
  border: 1px solid rgba(148, 163, 184, 0.35);
  color: var(--text-muted);
  white-space: nowrap;
}

.assignee-progress-pill--partial {
  background: rgba(16, 185, 129, 0.16);
  border-color: rgba(16, 185, 129, 0.5);
  color: #34d399;
}

.assignee-progress-pill--await-photo {
  background: rgba(245, 158, 11, 0.16);
  border-color: rgba(245, 158, 11, 0.52);
  color: #fbbf24;
}

.assignee-progress-pill--done {
  background: rgba(34, 197, 94, 0.16);
  border-color: rgba(34, 197, 94, 0.45);
  color: #4ade80;
}

[data-theme="light"] .assignee-progress-pill {
  background: #f1f5f9;
  border-color: #cbd5e1;
  color: #475569;
}

[data-theme="light"] .assignee-progress-pill--partial {
  background: #d1fae5;
  border-color: #34d399;
  color: #047857;
}

[data-theme="light"] .assignee-progress-pill--await-photo {
  background: #fef3c7;
  border-color: #f59e0b;
  color: #b45309;
}

[data-theme="light"] .assignee-progress-pill--done {
  background: #dcfce7;
  border-color: #4ade80;
  color: #15803d;
}

.assignee-task-chip.is-partial-done {
  background: rgba(16, 185, 129, 0.13);
  border-color: rgba(16, 185, 129, 0.48);
  color: var(--text-main);
  font-weight: 800;
  text-decoration: none;
}

.assignee-task-chip.is-internal-open {
  background: rgba(148, 163, 184, 0.08);
  border-color: var(--border-subtle);
  color: var(--text-muted);
  text-decoration: none;
}

.assignee-task-chip.is-internal-open:hover,
.assignee-task-chip.is-partial-done:hover {
  border-color: #10b981;
}

[data-theme="light"] .assignee-task-chip.is-partial-done {
  background: #ecfdf5;
  border-color: #34d399;
  color: #065f46;
}

.task-mini-photo-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border: 1px solid rgba(56, 189, 248, 0.45);
  background: rgba(56, 189, 248, 0.14);
  color: #38bdf8;
  border-radius: 99px;
  padding: 1px 6px;
  margin-left: 4px;
  font-size: 10px;
  cursor: pointer;
  line-height: 1.3;
}

.task-mini-photo-btn:hover {
  background: rgba(56, 189, 248, 0.25);
}

.task-mini-photo-btn--worker {
  padding: 3px 7px;
  font-size: 11px;
  margin-left: 0;
}

[data-theme="light"] .task-mini-photo-btn {
  background: #e0f2fe;
  border-color: #7dd3fc;
  color: #0369a1;
}

.worker-task-check-btn {
  width: 24px;
  height: 24px;
  min-width: 24px;
  border-radius: 7px;
  border: 2px solid rgba(148, 163, 184, 0.55);
  background: var(--bg-card);
  color: transparent;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all 0.15s ease;
  padding: 0;
  font-size: 12px;
  flex-shrink: 0;
}

.worker-task-check-btn:hover {
  border-color: #10b981;
  background: rgba(16, 185, 129, 0.12);
}

.worker-task-check-btn.is-checked {
  background: linear-gradient(135deg, #10b981 0%, #16a34a 100%);
  border-color: #22c55e;
  color: #ffffff;
  box-shadow: 0 2px 6px rgba(16, 185, 129, 0.35);
}

.worker-checklist-row.checklist-row--partial-done {
  background: rgba(16, 185, 129, 0.08);
  border-left: 3px solid #10b981;
}

.worker-checklist-row.checklist-row--partial-done .checklist-subtask-name-compact {
  color: var(--text-main);
  font-weight: 800;
  text-decoration: none;
}

.checklist-substate-pill.substate--partial {
  background: rgba(16, 185, 129, 0.16);
  border: 1px solid rgba(16, 185, 129, 0.45);
  color: #10b981;
  font-weight: 800;
}

[data-theme="light"] .checklist-substate-pill.substate--partial {
  background: #d1fae5;
  border-color: #34d399;
  color: #047857;
}

.worker-partial-note-inline {
  font-size: 11px;
  font-weight: 600;
  color: #10b981;
  margin-left: 5px;
}

.worker-comm-status-pill.comm-status--partial {
  background: rgba(16, 185, 129, 0.16);
  border-color: rgba(16, 185, 129, 0.48);
  color: #10b981;
}

.worker-await-final-photo-banner {
  margin: 0 12px 8px;
  padding: 7px 11px;
  border-radius: 9px;
  background: rgba(245, 158, 11, 0.13);
  border: 1px solid rgba(245, 158, 11, 0.45);
  color: var(--text-main);
  font-size: 11.5px;
  font-weight: 700;
  display: flex;
  align-items: center;
  gap: 7px;
  line-height: 1.35;
}

.worker-await-final-photo-banner i {
  color: #f59e0b;
  flex-shrink: 0;
}

@media (max-width: 520px) {
  .worker-checklist-row--compact {
    flex-wrap: wrap;
    row-gap: 6px;
  }
  .checklist-row-left-compact {
    min-width: 0;
    flex: 1 1 180px;
  }
  .checklist-subtask-meta-compact {
    margin-left: auto;
    flex-wrap: wrap;
    justify-content: flex-end;
  }
  .worker-partial-note-inline {
    display: block;
    margin-left: 0;
    margin-top: 2px;
    font-size: 10.5px;
  }
}

/* ==================== V55.9: BOTÓN DIRECTO 📷 FOTO TROQUEL FINALIZADO JUNTO A LISTO (TÉCNICOS INTERNOS Y EXTERNOS) ==================== */
.assignee-status-group {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  white-space: nowrap;
}

.btn-assignee-photo-quick {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 4px;
  padding: 2px 7px;
  border-radius: 99px;
  border: 1px solid rgba(56, 189, 248, 0.5);
  background: rgba(56, 189, 248, 0.14);
  color: #38bdf8;
  font-size: 11px;
  font-weight: 800;
  line-height: 1.25;
  cursor: pointer;
  white-space: nowrap;
  flex-shrink: 0;
  transition: transform 0.12s ease, background 0.15s ease, border-color 0.15s ease, box-shadow 0.15s ease;
}

.btn-assignee-photo-quick:hover {
  background: rgba(56, 189, 248, 0.26);
  border-color: #38bdf8;
  color: #7dd3fc;
  transform: translateY(-1px);
  box-shadow: 0 2px 7px rgba(56, 189, 248, 0.28);
}

.btn-assignee-photo-quick:active {
  transform: translateY(0);
}

.btn-assignee-photo-quick__cnt {
  font-family: 'JetBrains Mono', monospace;
  font-size: 10px;
  font-weight: 900;
  line-height: 1;
}

.btn-assignee-photo-quick--compact {
  padding: 1px 6px;
  font-size: 10px;
  gap: 3px;
}

.btn-assignee-photo-quick--compact .btn-assignee-photo-quick__cnt {
  font-size: 9.5px;
}

[data-theme="light"] .btn-assignee-photo-quick {
  background: #e0f2fe;
  border-color: #7dd3fc;
  color: #0284c7;
}

[data-theme="light"] .btn-assignee-photo-quick:hover {
  background: #bae6fd;
  border-color: #0284c7;
  color: #0369a1;
  box-shadow: 0 2px 6px rgba(2, 132, 199, 0.2);
}

@media (max-width: 520px) {
  .btn-assignee-photo-quick {
    padding: 3px 8px;
    font-size: 11px;
  }
  .btn-assignee-photo-quick--compact {
    padding: 2px 6px;
    font-size: 10px;
  }
}

/* ============================================================================
   V56.0: 1) BOTÓN MIRITA DIRECTO EN KANBAN (.is-jump)
          2) BARRA INFERIOR MÓVIL ESTILO #03 — BOTÓN CENTRAL DESPLEGABLE ESCALONADO
             (SOLO MÓVIL <= 768px · 100% OCULTO EN ESCRITORIO >= 769px)
   ============================================================================ */

/* 1) Botón directo "La Mirita" (fa-crosshairs) en tarjetas Kanban y Tabla de Inicio */
.home-kanban-icon-btn.is-jump {
  background: rgba(245, 223, 0, 0.14);
  border-color: rgba(245, 223, 0, 0.52);
  color: #f5df00;
  box-shadow: 0 1px 6px rgba(245, 223, 0, 0.16);
}
.home-kanban-icon-btn.is-jump:hover {
  background: #f5df00;
  border-color: #f5df00;
  color: #0f172a;
  transform: translateY(-1px) scale(1.06);
  box-shadow: 0 4px 12px rgba(245, 223, 0, 0.42);
}
.home-kanban-icon-btn.is-jump:active {
  transform: scale(0.96);
}
[data-theme="light"] .home-kanban-icon-btn.is-jump {
  background: rgba(245, 158, 11, 0.14);
  border-color: rgba(217, 119, 6, 0.5);
  color: #b45309;
  box-shadow: 0 1px 4px rgba(217, 119, 6, 0.12);
}
[data-theme="light"] .home-kanban-icon-btn.is-jump:hover {
  background: #f5df00;
  border-color: #ca8a04;
  color: #182254;
  box-shadow: 0 4px 10px rgba(234, 179, 8, 0.34);
}

/* 2) Barra inferior móvil Estilo #03 — Oculta estrictamente en escritorio (>= 769px) */
.mobile-dock-backdrop {
  display: none;
}

@media (min-width: 769px) {
  #mobile-bottom-nav,
  .mobile-bottom-nav,
  #mobile-dock-backdrop,
  .mobile-dock-backdrop {
    display: none !important;
  }
}

@media (max-width: 768px) {
  /* Espacio inferior seguro para que el dock flotante nunca tape tarjetas ni botones */
  .main-workspace {
    padding: 10px 8px calc(98px + env(safe-area-inset-bottom, 0px)) !important;
  }

  .cloud-sync-floating-pill {
    bottom: calc(88px + env(safe-area-inset-bottom, 0px)) !important;
    z-index: 9300 !important;
  }

  .renacer-toast {
    bottom: calc(88px + env(safe-area-inset-bottom, 0px)) !important;
    right: 12px !important;
    left: 12px !important;
    max-width: none !important;
  }

  /* El menú lateral completo siempre abre por encima del dock inferior */
  .sidebar-mobile-backdrop {
    z-index: 11500 !important;
  }
  .renacer-sidebar {
    z-index: 12000 !important;
  }

  /* Fondo atenuado al desplegar el abanico central */
  .mobile-dock-backdrop {
    display: block;
    position: fixed;
    inset: 0;
    z-index: 9400;
    background: rgba(5, 10, 28, 0.56);
    backdrop-filter: blur(5px);
    -webkit-backdrop-filter: blur(5px);
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.24s ease;
  }
  .mobile-dock-backdrop.is-open {
    opacity: 1;
    pointer-events: auto;
  }

  /* Contenedor flotante del dock Estilo #03 */
  .mobile-bottom-nav {
    display: block !important;
    position: fixed !important;
    left: 10px !important;
    right: 10px !important;
    bottom: calc(10px + env(safe-area-inset-bottom, 0px)) !important;
    width: auto !important;
    max-width: 500px !important;
    margin: 0 auto !important;
    height: 64px !important;
    padding: 0 !important;
    background: transparent !important;
    border: none !important;
    box-shadow: none !important;
    z-index: 9500 !important;
    overflow: visible !important;
    box-sizing: border-box !important;
  }

  /* Cápsula dark-glass flotante */
  .mobile-dock-shell {
    position: relative;
    width: 100%;
    height: 64px;
    border-radius: 24px;
    background: rgba(12, 19, 48, 0.88);
    backdrop-filter: blur(18px) saturate(165%);
    -webkit-backdrop-filter: blur(18px) saturate(165%);
    border: 1px solid rgba(245, 223, 0, 0.28);
    box-shadow:
      0 14px 34px rgba(2, 6, 23, 0.54),
      0 2px 10px rgba(0, 0, 0, 0.35),
      inset 0 1px 0 rgba(255, 255, 255, 0.14);
    overflow: visible;
  }

  [data-theme="light"] .mobile-dock-shell {
    background: rgba(18, 28, 68, 0.92);
    border-color: rgba(245, 223, 0, 0.38);
    box-shadow:
      0 12px 28px rgba(15, 23, 42, 0.34),
      0 2px 8px rgba(15, 23, 42, 0.18),
      inset 0 1px 0 rgba(255, 255, 255, 0.18);
  }

  /* Grid 5 columnas: 2 izq + centro + 2 der */
  .mobile-dock-bar {
    display: grid;
    grid-template-columns: minmax(0, 1fr) minmax(0, 1fr) 66px minmax(0, 1fr) minmax(0, 1fr);
    align-items: center;
    height: 100%;
    padding: 0 4px;
    position: relative;
  }

  /* 4 slots laterales de navegación */
  .mobile-bottom-nav .mobile-dock-slot {
    position: relative !important;
    display: flex !important;
    flex-direction: column !important;
    align-items: center !important;
    justify-content: center !important;
    gap: 2px !important;
    height: 100% !important;
    min-width: 0 !important;
    padding: 6px 2px 4px !important;
    margin: 0 !important;
    border: none !important;
    border-radius: 16px !important;
    background: transparent !important;
    color: rgba(203, 213, 225, 0.78) !important;
    cursor: pointer !important;
    -webkit-tap-highlight-color: transparent;
    transition: color 0.18s ease, transform 0.14s ease !important;
  }

  .mobile-bottom-nav .mobile-dock-slot::before {
    content: "";
    position: absolute;
    top: 3px;
    left: 50%;
    width: 22px;
    height: 2.5px;
    border-radius: 99px;
    background: var(--renacer-gold, #f5df00);
    box-shadow: 0 0 10px rgba(245, 223, 0, 0.85);
    transform: translateX(-50%) scaleX(0);
    opacity: 0;
    transition: transform 0.24s cubic-bezier(0.34, 1.56, 0.64, 1), opacity 0.2s ease;
  }

  .mobile-bottom-nav .mobile-dock-slot:active {
    transform: scale(0.94);
  }

  .mobile-bottom-nav .mobile-dock-slot.active {
    color: #f5df00 !important;
    background: transparent !important;
  }

  .mobile-bottom-nav .mobile-dock-slot.active::before {
    transform: translateX(-50%) scaleX(1);
    opacity: 1;
  }

  .mobile-dock-icon-wrap {
    position: relative;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 36px;
    height: 28px;
    border-radius: 12px;
    transition: background 0.2s ease, transform 0.2s ease;
  }

  .mobile-bottom-nav .mobile-dock-slot.active .mobile-dock-icon-wrap {
    background: rgba(245, 223, 0, 0.16);
    transform: translateY(-1px);
  }

  .mobile-bottom-nav .mobile-dock-slot i {
    font-size: 16px !important;
    line-height: 1;
  }

  .mobile-dock-label {
    font-size: 10px !important;
    font-weight: 700 !important;
    letter-spacing: 0.01em;
    line-height: 1.15;
    max-width: 100%;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }

  .mobile-bottom-nav .mobile-dock-slot.active .mobile-dock-label {
    font-weight: 800 !important;
    color: #fef08a !important;
  }

  .mobile-dock-badge {
    position: absolute;
    top: -3px;
    right: -3px;
    min-width: 16px;
    height: 16px;
    padding: 0 4px;
    border-radius: 999px;
    background: linear-gradient(135deg, #f43f5e, #e11d48);
    color: #ffffff;
    font-family: 'JetBrains Mono', monospace;
    font-size: 9px;
    font-weight: 900;
    line-height: 16px;
    text-align: center;
    border: 1.5px solid #0e1639;
    box-shadow: 0 2px 6px rgba(225, 29, 72, 0.45);
  }

  /* Columna central del FAB + abanico escalonado */
  .mobile-dock-fab-wrap {
    position: relative;
    display: flex;
    align-items: center;
    justify-content: center;
    height: 100%;
    overflow: visible;
  }

  .mobile-dock-fab {
    position: relative;
    z-index: 3;
    width: 56px;
    height: 56px;
    margin-top: -26px;
    border-radius: 50%;
    border: 3.5px solid #0d1432;
    background: linear-gradient(135deg, #f5df00 0%, #f59e0b 62%, #e11d48 150%);
    color: #0f172a;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    -webkit-tap-highlight-color: transparent;
    box-shadow:
      0 10px 26px rgba(245, 196, 0, 0.46),
      0 0 0 1px rgba(245, 223, 0, 0.42),
      inset 0 1.5px 1px rgba(255, 255, 255, 0.55);
    transition:
      transform 0.28s cubic-bezier(0.34, 1.56, 0.64, 1),
      background 0.25s ease,
      box-shadow 0.25s ease,
      color 0.2s ease;
  }

  .mobile-dock-fab:active {
    transform: scale(0.92);
  }

  .mobile-dock-fab-icon {
    font-size: 21px;
    font-weight: 900;
    transition: transform 0.34s cubic-bezier(0.34, 1.56, 0.64, 1);
  }

  /* Estado abierto del botón central: rota + -> × (45deg) y cambia a acento carmesí luminoso */
  .mobile-bottom-nav.is-fab-open .mobile-dock-fab {
    background: linear-gradient(135deg, #f43f5e 0%, #be123c 100%);
    color: #ffffff;
    box-shadow:
      0 10px 28px rgba(225, 29, 72, 0.58),
      0 0 0 2px rgba(251, 113, 133, 0.48),
      inset 0 1px 1px rgba(255, 255, 255, 0.32);
    transform: scale(1.04);
  }

  .mobile-bottom-nav.is-fab-open .mobile-dock-fab-icon {
    transform: rotate(45deg);
  }

  /* Contenedor del arco desplegable de 3 burbujas flotantes */
  .mobile-dock-fan-arc {
    position: absolute;
    left: 50%;
    top: 18px;
    width: 0;
    height: 0;
    z-index: 2;
    pointer-events: none;
    overflow: visible;
  }

  .mobile-dock-fan-item {
    position: absolute;
    left: 0;
    top: 0;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 5px;
    border: none;
    background: transparent;
    padding: 0;
    cursor: pointer;
    -webkit-tap-highlight-color: transparent;
    opacity: 0;
    pointer-events: none;
    transform: translate(-50%, -10px) scale(0.3);
    transition:
      transform 0.24s cubic-bezier(0.4, 0, 0.2, 1),
      opacity 0.18s ease;
  }

  /* Delays inversos al cerrar */
  .mobile-dock-fan-item--0 { transition-delay: 70ms; }
  .mobile-dock-fan-item--1 { transition-delay: 35ms; }
  .mobile-dock-fan-item--2 { transition-delay: 0ms; }

  /* Estado abierto: spring escalonado 0ms / 55ms / 110ms en arco simétrico */
  .mobile-bottom-nav.is-fab-open .mobile-dock-fan-item {
    opacity: 1;
    pointer-events: auto;
    transition:
      transform 0.36s cubic-bezier(0.34, 1.56, 0.64, 1),
      opacity 0.22s ease;
  }

  .mobile-bottom-nav.is-fab-open .mobile-dock-fan-item--0 {
    transition-delay: 0ms;
    transform: translate(calc(-50% - 108px), -106px) scale(1);
  }

  .mobile-bottom-nav.is-fab-open .mobile-dock-fan-item--1 {
    transition-delay: 55ms;
    transform: translate(-50%, -158px) scale(1);
  }

  .mobile-bottom-nav.is-fab-open .mobile-dock-fan-item--2 {
    transition-delay: 110ms;
    transform: translate(calc(-50% + 108px), -106px) scale(1);
  }

  .mobile-dock-fan-orb {
    width: 50px;
    height: 50px;
    border-radius: 50%;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    font-size: 19px;
    color: #ffffff;
    border: 2px solid rgba(255, 255, 255, 0.28);
    box-shadow: 0 10px 24px rgba(2, 6, 23, 0.52);
    transition: transform 0.16s ease, box-shadow 0.16s ease;
  }

  .mobile-dock-fan-item:active .mobile-dock-fan-orb {
    transform: scale(0.92);
  }

  .mobile-dock-fan-item--gold .mobile-dock-fan-orb {
    background: linear-gradient(135deg, #f5df00 0%, #eab308 100%);
    color: #10173e;
    border-color: rgba(254, 240, 138, 0.85);
    box-shadow: 0 10px 24px rgba(245, 196, 0, 0.45);
  }

  .mobile-dock-fan-item--emerald .mobile-dock-fan-orb {
    background: linear-gradient(135deg, #10b981 0%, #059669 100%);
    border-color: rgba(167, 243, 208, 0.5);
    box-shadow: 0 10px 24px rgba(16, 185, 129, 0.42);
  }

  .mobile-dock-fan-item--sky .mobile-dock-fan-orb {
    background: linear-gradient(135deg, #38bdf8 0%, #2563eb 100%);
    border-color: rgba(186, 230, 253, 0.5);
    box-shadow: 0 10px 24px rgba(37, 99, 235, 0.44);
  }

  .mobile-dock-fan-caption {
    padding: 3px 9px;
    border-radius: 999px;
    background: rgba(10, 16, 42, 0.94);
    color: #f8fafc;
    border: 1px solid rgba(255, 255, 255, 0.16);
    font-size: 10.5px;
    font-weight: 800;
    letter-spacing: 0.01em;
    white-space: nowrap;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.4);
  }

  /* Pantallas ultra-compactas (<= 340px) ajustan suavemente el arco */
  @media (max-width: 340px) {
    .mobile-bottom-nav.is-fab-open .mobile-dock-fan-item--0 {
      transform: translate(calc(-50% - 94px), -102px) scale(1);
    }
    .mobile-bottom-nav.is-fab-open .mobile-dock-fan-item--2 {
      transform: translate(calc(-50% + 94px), -102px) scale(1);
    }
  }
}

@media (prefers-reduced-motion: reduce) {
  .mobile-dock-fab,
  .mobile-dock-fab-icon,
  .mobile-dock-fan-item,
  .mobile-dock-backdrop {
    transition-duration: 0.01ms !important;
    transition-delay: 0ms !important;
  }
}















