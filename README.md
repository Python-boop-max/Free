
<!DOCTYPE html>
<html lang="bn" data-theme="light">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>FreeRouter OS v2 — Enterprise Serverless Free AI Workspace</title>
<meta name="description" content="Enterprise-grade 100% Serverless Free AI Workspace powered by OpenRouter on GitHub Pages." />
<style>
/* ==========================================================================
   FREEROUTER OS v2 — TRUE 6-STYLE HYBRID ENTERPRISE DESIGN SYSTEM
   1. Minimalism (Crisp grid, architectural typography, orange check circles)
   2. Neumorphism (Tactile dual-shadow surfaces, recessed inputs, KPI cards)
   3. Glassmorphism (Frosted floating composer, translucent modals, soft pills)
   4. Spatial UI (Floating dock rail, specular glass edges, depth hierarchy)
   5. Agent Workflow Canvas (Dotted blueprint grid + animated SVG Bezier wires)
   6. Developer HUD (Live telemetry bars, constellation node map, terminal log)
   ========================================================================== */
:root {
  --bg: #ebeff5;
  --bg-mesh: radial-gradient(620px circle at 10% 8%, rgba(249, 115, 22, 0.10), transparent 55%),
             radial-gradient(680px circle at 92% 90%, rgba(37, 99, 235, 0.10), transparent 58%),
             radial-gradient(450px circle at 52% 45%, rgba(16, 185, 129, 0.05), transparent 60%);
  --surface: #f3f6fa;
  --surface-solid: #ffffff;
  --glass: rgba(255, 255, 255, 0.68);
  --glass-strong: rgba(255, 255, 255, 0.86);
  --specular: rgba(255, 255, 255, 0.95);
  --border: #d9e1ec;
  --border-soft: rgba(15, 23, 42, 0.07);
  --text: #0f172a;
  --text-soft: #475569;
  --muted: #64748b;
  --accent: #f97316;
  --accent-2: #2563eb;
  --accent-soft: rgba(249, 115, 22, 0.12);
  --accent-2-soft: rgba(37, 99, 235, 0.11);
  --success: #16a34a;
  --success-soft: rgba(22, 163, 74, 0.12);
  --danger: #dc2626;
  --danger-soft: rgba(220, 38, 38, 0.12);
  --warn: #d97706;
  --neu-raise: 7px 7px 16px rgba(148, 163, 184, 0.30), -7px -7px 16px rgba(255, 255, 255, 0.94), inset 0 1px 0 var(--specular);
  --neu-sm: 4px 4px 10px rgba(148, 163, 184, 0.24), -4px -4px 10px rgba(255, 255, 255, 0.90);
  --neu-in: inset 3px 3px 7px rgba(148, 163, 184, 0.26), inset -3px -3px 7px rgba(255, 255, 255, 0.88);
  --code-bg: #0c1220;
  --code-head: #131c31;
  --code-text: #e2e8f0;
  --dot-grid: rgba(100, 116, 139, 0.22);
  --font-sans: -apple-system, BlinkMacSystemFont, "Segoe UI", Inter, Roboto, sans-serif;
  --font-mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  --radius: 18px;
  --radius-sm: 11px;
}

[data-theme="spatial-dark"] {
  --bg: #070b14;
  --bg-mesh: radial-gradient(700px circle at 14% 12%, rgba(59, 130, 246, 0.24), transparent 55%),
             radial-gradient(640px circle at 88% 82%, rgba(249, 115, 22, 0.18), transparent 55%),
             radial-gradient(500px circle at 50% 50%, rgba(139, 92, 246, 0.10), transparent 60%);
  --surface: rgba(20, 29, 47, 0.62);
  --surface-solid: #111827;
  --glass: rgba(18, 25, 40, 0.62);
  --glass-strong: rgba(20, 28, 45, 0.84);
  --specular: rgba(255, 255, 255, 0.16);
  --border: rgba(255, 255, 255, 0.11);
  --border-soft: rgba(255, 255, 255, 0.06);
  --text: #f8fafc;
  --text-soft: #cbd5e1;
  --muted: #94a3b8;
  --accent: #3b82f6;
  --accent-2: #f97316;
  --accent-soft: rgba(59, 130, 246, 0.18);
  --accent-2-soft: rgba(249, 115, 22, 0.16);
  --success: #4ade80;
  --success-soft: rgba(74, 222, 128, 0.15);
  --danger: #f87171;
  --danger-soft: rgba(248, 113, 113, 0.16);
  --warn: #fbbf24;
  --neu-raise: 0 18px 42px rgba(0, 0, 0, 0.55), inset 0 1px 0 var(--specular), inset 0 0 0 1px rgba(255, 255, 255, 0.05);
  --neu-sm: 0 8px 20px rgba(0, 0, 0, 0.40), inset 0 1px 0 var(--specular);
  --neu-in: inset 0 2px 8px rgba(0, 0, 0, 0.50);
  --code-bg: #030712;
  --code-head: #0b1220;
  --code-text: #e2e8f0;
  --dot-grid: rgba(148, 163, 184, 0.16);
}

[data-theme="cyber-hud"] {
  --bg: #04070a;
  --bg-mesh: linear-gradient(rgba(16, 185, 129, 0.05) 1px, transparent 1px),
             linear-gradient(90deg, rgba(16, 185, 129, 0.05) 1px, transparent 1px);
  --surface: #090e14;
  --surface-solid: #0b1118;
  --glass: rgba(9, 14, 20, 0.90);
  --glass-strong: rgba(9, 14, 20, 0.97);
  --specular: rgba(16, 185, 129, 0.45);
  --border: rgba(16, 185, 129, 0.28);
  --border-soft: rgba(16, 185, 129, 0.14);
  --text: #e6fffa;
  --text-soft: #99f6e4;
  --muted: #64748b;
  --accent: #10b981;
  --accent-2: #f59e0b;
  --accent-soft: rgba(16, 185, 129, 0.16);
  --accent-2-soft: rgba(245, 158, 11, 0.16);
  --success: #22c55e;
  --success-soft: rgba(34, 197, 94, 0.16);
  --danger: #ef4444;
  --danger-soft: rgba(239, 68, 68, 0.18);
  --warn: #f59e0b;
  --neu-raise: 0 0 0 1px rgba(16, 185, 129, 0.25), 0 0 24px rgba(16, 185, 129, 0.06);
  --neu-sm: 0 0 0 1px rgba(16, 185, 129, 0.22);
  --neu-in: inset 0 0 0 1px rgba(16, 185, 129, 0.24);
  --code-bg: #020508;
  --code-head: #071017;
  --code-text: #a7f3d0;
  --dot-grid: rgba(16, 185, 129, 0.22);
  --font-sans: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  --radius: 6px;
  --radius-sm: 4px;
}

* { box-sizing: border-box; margin: 0; padding: 0; }
html, body { height: 100%; overflow: hidden; }
body {
  font-family: var(--font-sans);
  background-color: var(--bg);
  background-image: var(--bg-mesh);
  color: var(--text);
  display: flex;
  font-size: 14px;
  line-height: 1.5;
  -webkit-font-smoothing: antialiased;
}
[data-theme="cyber-hud"] body { background-size: 26px 26px; }

::-webkit-scrollbar { width: 6px; height: 6px; }
::-webkit-scrollbar-track { background: transparent; }
::-webkit-scrollbar-thumb { background: var(--border); border-radius: 999px; }
::-webkit-scrollbar-thumb:hover { background: var(--muted); }

/* ================= SPATIAL FLOATING NAVIGATION DOCK ================= */
.spatial-dock {
  width: 72px;
  margin: 12px 0 12px 12px;
  padding: 12px 8px;
  background: var(--glass);
  backdrop-filter: blur(24px) saturate(150%);
  -webkit-backdrop-filter: blur(24px) saturate(150%);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  box-shadow: var(--neu-raise);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  flex-shrink: 0;
  z-index: 30;
}
.dock-logo {
  width: 44px;
  height: 44px;
  border-radius: 14px;
  background: linear-gradient(135deg, var(--accent), var(--accent-2));
  color: #fff;
  font-weight: 800;
  font-size: 14px;
  letter-spacing: -0.5px;
  display: grid;
  place-items: center;
  box-shadow: 0 8px 18px rgba(249, 115, 22, 0.32), inset 0 1px 1px rgba(255, 255, 255, 0.45);
  margin-bottom: 6px;
  user-select: none;
}
.dock-btn {
  width: 46px;
  height: 46px;
  border-radius: 13px;
  border: 1px solid transparent;
  background: transparent;
  color: var(--muted);
  cursor: pointer;
  display: grid;
  place-items: center;
  transition: all 0.18s cubic-bezier(0.2, 0.8, 0.2, 1);
  position: relative;
}
.dock-btn:hover {
  background: var(--surface-solid);
  color: var(--text);
  border-color: var(--border);
  box-shadow: var(--neu-sm);
  transform: translateY(-1px);
}
.dock-btn.active {
  background: linear-gradient(135deg, var(--accent), var(--accent-2));
  color: #fff;
  box-shadow: 0 8px 18px rgba(37, 99, 235, 0.26);
}
.dock-btn svg { width: 20px; height: 20px; }
.dock-spacer { flex: 1; }
.status-led {
  position: absolute;
  top: 8px;
  right: 8px;
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--danger);
  border: 2px solid var(--surface-solid);
}
.status-led.online { background: var(--success); box-shadow: 0 0 8px var(--success); }

/* ================= MAIN SHELL & GLASS TOPBAR ================= */
.shell {
  flex: 1;
  display: flex;
  flex-direction: column;
  min-width: 0;
  padding: 12px;
  gap: 12px;
  overflow: hidden;
}
.topbar {
  height: 60px;
  padding: 0 16px;
  background: var(--glass);
  backdrop-filter: blur(24px) saturate(150%);
  -webkit-backdrop-filter: blur(24px) saturate(150%);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  box-shadow: var(--neu-raise);
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  flex-shrink: 0;
}
.topbar-left { display: flex; align-items: center; gap: 10px; min-width: 0; }
.mobile-toggle { display: none; }
.title-stack { min-width: 0; }
.title-line {
  display: flex;
  align-items: center;
  gap: 8px;
  font-weight: 800;
  font-size: 0.96rem;
  letter-spacing: -0.2px;
}
.subtitle-line {
  font-size: 0.74rem;
  color: var(--muted);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  max-width: 44vw;
}
.topbar-right { display: flex; align-items: center; gap: 8px; flex-shrink: 0; }

.pill {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 2px 9px;
  border-radius: 999px;
  font-size: 0.68rem;
  font-weight: 750;
  letter-spacing: 0.25px;
  white-space: nowrap;
}
.pill-free { background: var(--success-soft); color: var(--success); }
.pill-warn { background: rgba(217, 119, 6, 0.14); color: var(--warn); }
.pill-accent { background: var(--accent-soft); color: var(--accent); }
.pill-blue { background: var(--accent-2-soft); color: var(--accent-2); }

.kbd-btn {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 6px 11px;
  border-radius: var(--radius-sm);
  border: 1px solid var(--border);
  background: var(--surface);
  color: var(--muted);
  font-size: 0.78rem;
  cursor: pointer;
  box-shadow: var(--neu-in);
}
.kbd-btn kbd {
  padding: 1px 5px;
  border-radius: 5px;
  background: var(--surface-solid);
  border: 1px solid var(--border);
  font-family: var(--font-mono);
  font-size: 0.7rem;
  color: var(--text);
}

/* ================= CONTROLS & SURFACES ================= */
.card {
  background: var(--glass);
  backdrop-filter: blur(22px) saturate(140%);
  -webkit-backdrop-filter: blur(22px) saturate(140%);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  box-shadow: var(--neu-raise);
}
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  padding: 8px 13px;
  border-radius: var(--radius-sm);
  border: 1px solid var(--border);
  background: var(--surface-solid);
  color: var(--text);
  font-family: inherit;
  font-size: 0.81rem;
  font-weight: 650;
  cursor: pointer;
  box-shadow: var(--neu-sm);
  transition: all 0.16s ease;
  white-space: nowrap;
}
.btn:hover:not(:disabled) { border-color: var(--accent); transform: translateY(-1px); }
.btn:disabled { opacity: 0.5; cursor: not-allowed; }
.btn-primary {
  background: linear-gradient(135deg, var(--accent), var(--accent-2));
  color: #fff;
  border-color: transparent;
  box-shadow: 0 6px 16px rgba(249, 115, 22, 0.25);
}
.btn-primary:hover:not(:disabled) { filter: brightness(1.06); color: #fff; }
.btn-danger { background: var(--danger); color: #fff; border-color: transparent; }
.btn-ghost { background: transparent; border-color: transparent; box-shadow: none; }
.btn-ghost:hover:not(:disabled) { background: var(--accent-soft); border-color: transparent; transform: none; }
.btn-sm { padding: 5px 9px; font-size: 0.75rem; }
.btn-icon { width: 34px; height: 34px; padding: 0; }

.input, .select, .textarea {
  width: 100%;
  padding: 9px 11px;
  border-radius: var(--radius-sm);
  border: 1px solid var(--border);
  background: var(--surface);
  color: var(--text);
  font-family: inherit;
  font-size: 0.84rem;
  outline: none;
  box-shadow: var(--neu-in);
  transition: border-color 0.15s;
}
.input:focus, .select:focus, .textarea:focus { border-color: var(--accent); }
.row { display: flex; align-items: center; gap: 8px; }

/* ================= VIEWS HOST ================= */
.views-host { flex: 1; min-height: 0; display: flex; position: relative; }
.view-pane { display: none; width: 100%; height: 100%; gap: 12px; min-height: 0; }
.view-pane.active { display: flex; }

/* ================= VIEW 1: WORKSPACE CHAT + ARTIFACT CANVAS ================= */
.sidebar {
  width: 316px;
  display: flex;
  flex-direction: column;
  flex-shrink: 0;
  overflow: hidden;
}
.seg-tabs {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 6px;
  padding: 10px;
  border-bottom: 1px solid var(--border);
}
.seg-tab {
  padding: 7px 10px;
  border-radius: var(--radius-sm);
  border: 1px solid transparent;
  background: transparent;
  color: var(--muted);
  font-weight: 700;
  font-size: 0.79rem;
  cursor: pointer;
  transition: all 0.15s;
}
.seg-tab.active {
  background: var(--surface-solid);
  color: var(--text);
  border-color: var(--border);
  box-shadow: var(--neu-sm);
}
.side-controls {
  padding: 10px;
  display: flex;
  flex-direction: column;
  gap: 8px;
  border-bottom: 1px solid var(--border);
}
.side-scroll {
  flex: 1;
  overflow-y: auto;
  padding: 8px;
  display: flex;
  flex-direction: column;
  gap: 7px;
}

/* Minimalist + Neumorphic Model Card */
.model-card {
  width: 100%;
  text-align: left;
  padding: 10px 11px;
  border-radius: 13px;
  border: 1px solid var(--border);
  background: var(--surface-solid);
  color: var(--text);
  cursor: pointer;
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 8px;
  transition: all 0.16s ease;
}
.model-card:hover { border-color: var(--accent); transform: translateY(-1px); box-shadow: var(--neu-sm); }
.model-card.active { border-color: var(--accent); background: var(--accent-soft); }
.model-card-body { min-width: 0; flex: 1; }
.model-title { font-size: 0.82rem; font-weight: 700; line-height: 1.3; word-break: break-word; }
.model-tags { margin-top: 5px; display: flex; flex-wrap: wrap; gap: 4px; font-size: 0.68rem; color: var(--muted); }
.m-tag {
  padding: 1px 6px;
  border-radius: 5px;
  border: 1px solid var(--border);
  background: var(--surface);
}
.m-tag.vision { color: var(--accent-2); border-color: rgba(37, 99, 235, 0.32); }
.m-tag.reason { color: var(--accent); border-color: rgba(249, 115, 22, 0.35); }
.model-right-ctrl { display: flex; flex-direction: column; align-items: center; gap: 6px; flex-shrink: 0; }
.pin-btn {
  background: none;
  border: none;
  cursor: pointer;
  font-size: 0.82rem;
  opacity: 0.45;
  color: var(--text);
  transition: opacity 0.15s, transform 0.15s;
}
.pin-btn:hover, .pin-btn.pinned { opacity: 1; color: var(--accent); transform: scale(1.1); }
.orange-check {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  border: 1.5px solid var(--border);
  display: grid;
  place-items: center;
  font-size: 11px;
  font-weight: 800;
  color: transparent;
}
.model-card.active .orange-check {
  background: var(--accent);
  border-color: var(--accent);
  color: #fff;
  box-shadow: 0 3px 8px rgba(249, 115, 22, 0.35);
}

/* Session Card */
.session-card {
  padding: 10px 11px;
  border-radius: 12px;
  border: 1px solid transparent;
  background: var(--surface-solid);
  cursor: pointer;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 8px;
}
.session-card:hover { border-color: var(--border); }
.session-card.active { border-color: var(--accent); background: var(--accent-soft); }
.session-name { font-size: 0.82rem; font-weight: 650; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.session-meta { font-size: 0.7rem; color: var(--muted); }

/* Chat Center + Artifact Split */
.chat-stage {
  flex: 1;
  display: flex;
  gap: 12px;
  min-width: 0;
  overflow: hidden;
}
.chat-main {
  flex: 1;
  display: flex;
  flex-direction: column;
  min-width: 0;
  overflow: hidden;
  position: relative;
}
.chat-main.drag-over::after {
  content: "ছবি বা কোড ফাইল এখানে ছাড়ুন";
  position: absolute;
  inset: 12px;
  border: 2px dashed var(--accent);
  border-radius: var(--radius);
  background: var(--glass-strong);
  backdrop-filter: blur(8px);
  display: grid;
  place-items: center;
  font-size: 1.05rem;
  font-weight: 700;
  color: var(--accent);
  z-index: 25;
}

/* Neumorphic Live KPI Ribbon with Real Sparklines */
.kpi-strip {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 10px;
  padding: 12px 14px;
  border-bottom: 1px solid var(--border);
}
.kpi-tile {
  padding: 9px 12px;
  border-radius: 14px;
  background: var(--surface);
  border: 1px solid var(--border-soft);
  box-shadow: var(--neu-sm);
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 8px;
}
.kpi-k { font-size: 0.67rem; font-weight: 700; color: var(--muted); text-transform: uppercase; letter-spacing: 0.45px; }
.kpi-v { font-size: 0.98rem; font-weight: 800; font-family: var(--font-mono); margin-top: 2px; }
.spark-svg { width: 54px; height: 26px; flex-shrink: 0; overflow: visible; }

/* Chat Feed */
.chat-feed {
  flex: 1;
  overflow-y: auto;
  padding: 18px 16px;
  display: flex;
  flex-direction: column;
  gap: 18px;
}
.hero-empty {
  margin: auto;
  max-width: 600px;
  text-align: center;
  padding: 26px;
  border-radius: var(--radius);
  background: var(--surface);
  border: 1px solid var(--border);
  box-shadow: var(--neu-raise);
}
.hero-empty h1 { font-size: 1.45rem; font-weight: 850; letter-spacing: -0.5px; margin-bottom: 8px; }
.hero-empty p { color: var(--text-soft); font-size: 0.89rem; margin-bottom: 16px; }
.hero-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 8px;
  margin-bottom: 16px;
  text-align: left;
}
.hero-stat {
  padding: 10px;
  border-radius: 12px;
  background: var(--surface-solid);
  border: 1px solid var(--border);
  font-size: 0.76rem;
}
.hero-stat strong { display: block; font-size: 0.84rem; margin-bottom: 2px; }

/* Message Bubbles */
.msg-block {
  max-width: 880px;
  width: 100%;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
}
.msg-block.user { align-items: flex-end; }
.msg-block.assistant { align-items: flex-start; }
.msg-meta-row {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 0.72rem;
  color: var(--muted);
  margin-bottom: 5px;
  padding: 0 4px;
}
.msg-bubble {
  max-width: 92%;
  padding: 13px 16px;
  border-radius: 16px;
  word-break: break-word;
  line-height: 1.65;
  font-size: 0.92rem;
}
.msg-block.user .msg-bubble {
  background: linear-gradient(135deg, var(--accent), var(--accent-2));
  color: #fff;
  border-bottom-right-radius: 4px;
  box-shadow: 0 8px 20px rgba(37, 99, 235, 0.20);
}
.msg-block.assistant .msg-bubble {
  background: var(--surface-solid);
  border: 1px solid var(--border);
  border-bottom-left-radius: 4px;
  box-shadow: var(--neu-sm);
}
.msg-actions {
  display: flex;
  gap: 4px;
  margin-top: 5px;
  opacity: 0.78;
  transition: opacity 0.15s;
}
.msg-block:hover .msg-actions { opacity: 1; }
.act-btn {
  padding: 3px 8px;
  border-radius: 7px;
  border: 1px solid var(--border);
  background: var(--surface);
  color: var(--text-soft);
  font-size: 0.7rem;
  font-weight: 600;
  cursor: pointer;
}
.act-btn:hover { border-color: var(--accent); color: var(--accent); }
.msg-thumb {
  max-width: 240px;
  max-height: 180px;
  border-radius: 10px;
  margin-bottom: 8px;
  display: block;
  border: 1px solid rgba(255, 255, 255, 0.35);
}

/* Thinking / Reasoning Accordion (DeepSeek R1 / QwQ / Reasoning Free Models) */
.think-box {
  margin-bottom: 10px;
  border: 1px solid var(--border);
  border-radius: 11px;
  background: var(--surface);
  overflow: hidden;
}
.think-box summary {
  padding: 7px 12px;
  font-size: 0.77rem;
  font-weight: 700;
  color: var(--accent);
  cursor: pointer;
  user-select: none;
  list-style: none;
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.think-box summary::-webkit-details-marker { display: none; }
.think-body {
  padding: 10px 12px;
  border-top: 1px solid var(--border);
  font-size: 0.82rem;
  color: var(--text-soft);
  white-space: pre-wrap;
  max-height: 280px;
  overflow-y: auto;
  font-family: var(--font-mono);
}

/* Full Markdown & Built-in Syntax Highlighting */
.md h1, .md h2, .md h3 { margin: 13px 0 6px; line-height: 1.3; letter-spacing: -0.2px; }
.md h1 { font-size: 1.22rem; }
.md h2 { font-size: 1.08rem; }
.md h3 { font-size: 0.98rem; }
.md p { margin: 6px 0; }
.md ul, .md ol { margin: 6px 0 6px 20px; }
.md li { margin: 3px 0; }
.md hr { border: none; border-top: 1px solid var(--border); margin: 12px 0; }
.md blockquote {
  border-left: 3px solid var(--accent);
  padding: 7px 12px;
  margin: 8px 0;
  background: var(--accent-soft);
  border-radius: 0 9px 9px 0;
}
.md table {
  width: 100%;
  border-collapse: collapse;
  margin: 10px 0;
  font-size: 0.83rem;
  display: block;
  overflow-x: auto;
}
.md th, .md td { border: 1px solid var(--border); padding: 7px 10px; text-align: left; }
.md th { background: var(--surface); font-weight: 700; }
.md code.inline {
  background: var(--surface);
  border: 1px solid var(--border);
  padding: 1px 5px;
  border-radius: 5px;
  font-family: var(--font-mono);
  font-size: 0.85em;
}
.md a { color: var(--accent-2); text-decoration: underline; }

.code-card {
  margin: 10px 0;
  border-radius: 11px;
  overflow: hidden;
  background: var(--code-bg);
  color: var(--code-text);
  border: 1px solid rgba(255, 255, 255, 0.09);
}
.code-head {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 7px 12px;
  background: var(--code-head);
  font-family: var(--font-mono);
  font-size: 0.74rem;
  color: #94a3b8;
}
.code-head-btns { display: flex; gap: 6px; }
.code-act {
  background: rgba(255, 255, 255, 0.08);
  color: #e2e8f0;
  border: 1px solid rgba(255, 255, 255, 0.14);
  border-radius: 6px;
  padding: 2px 9px;
  font-size: 0.72rem;
  cursor: pointer;
}
.code-act:hover { background: var(--accent); border-color: var(--accent); color: #fff; }
.code-card pre {
  padding: 13px;
  overflow-x: auto;
  font-family: var(--font-mono);
  font-size: 0.82rem;
  line-height: 1.55;
}
/* Tokenizer colors */
.tok-kw { color: #c084fc; font-weight: 600; }
.tok-str { color: #86efac; }
.tok-num { color: #fbbf24; }
.tok-com { color: #64748b; font-style: italic; }
.tok-fn { color: #60a5fa; }

/* Side-by-Side Live Artifact Drawer */
.artifact-drawer {
  width: 46%;
  min-width: 340px;
  display: none;
  flex-direction: column;
  overflow: hidden;
}
.artifact-drawer.open { display: flex; }
.artifact-head {
  padding: 10px 14px;
  border-bottom: 1px solid var(--border);
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 8px;
}
.artifact-frame {
  flex: 1;
  width: 100%;
  border: none;
  background: #ffffff;
}

/* Floating Glass Composer */
.composer-dock {
  padding: 12px 16px;
  border-top: 1px solid var(--border);
  background: var(--glass);
  backdrop-filter: blur(20px);
}
.composer-inner {
  max-width: 880px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 8px;
}
.attach-strip { display: flex; flex-wrap: wrap; gap: 6px; }
.attach-pill {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 4px 10px;
  border-radius: 999px;
  background: var(--accent-soft);
  border: 1px solid var(--accent);
  font-size: 0.75rem;
  font-weight: 600;
}
.composer-bar { display: flex; align-items: flex-end; gap: 8px; }
.composer-bar textarea { flex: 1; min-height: 44px; max-height: 170px; resize: none; }
.mic-recording {
  background: var(--danger) !important;
  color: #fff !important;
  border-color: var(--danger) !important;
  animation: pulseGlow 1.1s infinite;
}
@keyframes pulseGlow {
  0%, 100% { box-shadow: 0 0 0 0 rgba(220, 38, 38, 0.45); }
  50% { box-shadow: 0 0 0 8px rgba(220, 38, 38, 0); }
}

/* ================= VIEW 2: MULTI-MODEL ARENA ================= */
.arena-shell { flex: 1; display: flex; flex-direction: column; padding: 14px; gap: 12px; overflow: hidden; }
.arena-cols { flex: 1; display: grid; grid-template-columns: 1fr 1fr; gap: 12px; min-height: 0; }
.arena-pane {
  display: flex;
  flex-direction: column;
  border-radius: var(--radius);
  border: 1px solid var(--border);
  background: var(--surface-solid);
  box-shadow: var(--neu-sm);
  overflow: hidden;
}
.arena-head { padding: 10px 12px; border-bottom: 1px solid var(--border); display: flex; flex-direction: column; gap: 6px; }
.arena-body { flex: 1; overflow-y: auto; padding: 14px; }

/* ================= VIEW 3: VISUAL AGENT WORKFLOW STUDIO ================= */
.studio-shell { flex: 1; display: flex; flex-direction: column; overflow: hidden; }
.studio-bar {
  padding: 12px 16px;
  border-bottom: 1px solid var(--border);
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 8px;
}
.studio-stage {
  flex: 1;
  overflow: auto;
  padding: 24px;
  position: relative;
  background-image: radial-gradient(var(--dot-grid) 1.6px, transparent 1.6px);
  background-size: 22px 22px;
}
.studio-wires {
  position: absolute;
  top: 0;
  left: 0;
  pointer-events: none;
  z-index: 1;
}
.wire-path {
  fill: none;
  stroke: var(--border);
  stroke-width: 2.5;
}
.wire-path.active {
  stroke: var(--accent);
  stroke-dasharray: 8 6;
  animation: wireFlow 0.7s linear infinite;
}
.wire-path.done { stroke: var(--success); }
@keyframes wireFlow {
  to { stroke-dashoffset: -28; }
}
.studio-nodes-wrap {
  position: relative;
  z-index: 2;
  display: flex;
  align-items: flex-start;
  gap: 36px;
  min-width: max-content;
  padding-bottom: 16px;
}
.agent-card {
  width: 310px;
  flex-shrink: 0;
  background: var(--surface-solid);
  border: 1.5px solid var(--border);
  border-radius: var(--radius);
  box-shadow: var(--neu-raise);
  padding: 14px;
  display: flex;
  flex-direction: column;
  gap: 9px;
}
.agent-card.running { border-color: var(--accent); box-shadow: 0 0 0 3px var(--accent-soft), var(--neu-raise); }
.agent-card.done { border-color: var(--success); }
.agent-card.error { border-color: var(--danger); }
.agent-out {
  max-height: 240px;
  overflow-y: auto;
  padding: 10px;
  border-radius: 10px;
  background: var(--surface);
  border: 1px solid var(--border);
  font-size: 0.8rem;
}

/* ================= VIEW 4: DEVELOPER HUD & CONSTELLATION GRAPH ================= */
.hud-shell {
  flex: 1;
  display: grid;
  grid-template-columns: 1.45fr 1fr;
  gap: 12px;
  padding: 12px;
  min-height: 0;
  overflow: hidden;
}
.hud-box {
  display: flex;
  flex-direction: column;
  border-radius: var(--radius);
  border: 1px solid var(--border);
  background: var(--surface-solid);
  overflow: hidden;
  min-height: 0;
}
.hud-bar {
  padding: 10px 14px;
  border-bottom: 1px solid var(--border);
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-family: var(--font-mono);
  font-size: 0.78rem;
  font-weight: 700;
}
.hud-right-stack {
  display: grid;
  grid-template-rows: 1fr 1.2fr;
  gap: 12px;
  min-height: 0;
}
.provider-bars {
  flex: 1;
  overflow-y: auto;
  padding: 12px 14px;
  display: flex;
  flex-direction: column;
  gap: 9px;
  font-family: var(--font-mono);
  font-size: 0.76rem;
}
.p-bar-row { display: grid; grid-template-columns: 105px 1fr 34px; align-items: center; gap: 8px; }
.p-bar-track { height: 9px; border-radius: 999px; background: var(--surface); overflow: hidden; border: 1px solid var(--border); }
.p-bar-fill { height: 100%; border-radius: 999px; background: linear-gradient(90deg, var(--accent), var(--accent-2)); }

#constellationCanvas { width: 100%; height: 100%; display: block; cursor: crosshair; }
.graph-tooltip {
  position: absolute;
  pointer-events: none;
  padding: 6px 10px;
  border-radius: 8px;
  background: var(--code-bg);
  color: var(--code-text);
  font-family: var(--font-mono);
  font-size: 0.72rem;
  border: 1px solid var(--accent);
  display: none;
  z-index: 10;
  max-width: 260px;
}
.term-feed {
  flex: 1;
  overflow-y: auto;
  padding: 12px;
  background: var(--code-bg);
  color: var(--code-text);
  font-family: var(--font-mono);
  font-size: 0.75rem;
  line-height: 1.55;
}
.t-ts { color: #64748b; }
.t-ok { color: #4ade80; }
.t-warn { color: #fbbf24; }
.t-err { color: #f87171; }
.t-info { color: #60a5fa; }

/* ================= MODALS (VAULT + COMMAND PALETTE) ================= */
.modal-bg {
  position: fixed;
  inset: 0;
  background: rgba(2, 6, 23, 0.56);
  backdrop-filter: blur(10px);
  display: none;
  place-items: center;
  padding: 16px;
  z-index: 100;
}
.modal-bg.open { display: grid; }
.modal-panel {
  width: min(640px, 100%);
  max-height: 90dvh;
  overflow-y: auto;
  background: var(--surface-solid);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  box-shadow: 0 28px 65px rgba(0, 0, 0, 0.38);
  padding: 20px;
  display: flex;
  flex-direction: column;
  gap: 14px;
}
.modal-top { display: flex; justify-content: space-between; align-items: center; padding-bottom: 10px; border-bottom: 1px solid var(--border); }
.field { display: flex; flex-direction: column; gap: 6px; }
.field label { font-size: 0.8rem; font-weight: 700; }
.help { font-size: 0.74rem; color: var(--muted); }
.sep { height: 1px; background: var(--border); }

/* Command Palette */
.cmd-panel {
  width: min(560px, 100%);
  background: var(--surface-solid);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  box-shadow: 0 28px 70px rgba(0, 0, 0, 0.45);
  overflow: hidden;
  display: flex;
  flex-direction: column;
}
.cmd-input {
  width: 100%;
  padding: 14px 16px;
  border: none;
  border-bottom: 1px solid var(--border);
  background: transparent;
  color: var(--text);
  font-size: 0.94rem;
  outline: none;
  font-family: inherit;
}
.cmd-list { max-height: 360px; overflow-y: auto; padding: 8px; display: flex; flex-direction: column; gap: 4px; }
.cmd-item {
  padding: 9px 12px;
  border-radius: 10px;
  cursor: pointer;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 8px;
  font-size: 0.84rem;
}
.cmd-item:hover, .cmd-item.selected { background: var(--accent-soft); color: var(--accent); }

/* Mobile Overlay & Responsive */
.mob-backdrop { display: none; position: fixed; inset: 0; background: rgba(0, 0, 0, 0.45); z-index: 40; }
@media (max-width: 1040px) {
  .kpi-strip { grid-template-columns: repeat(2, 1fr); }
  .artifact-drawer.open { position: fixed; inset: 12px; width: auto; min-width: 0; z-index: 80; }
  .arena-cols { grid-template-columns: 1fr; }
  .hud-shell { grid-template-columns: 1fr; overflow-y: auto; }
}
@media (max-width: 820px) {
  body { flex-direction: column-reverse; }
  .spatial-dock {
    width: auto;
    height: 60px;
    margin: 0 10px 10px 10px;
    flex-direction: row;
    justify-content: space-around;
    padding: 6px 8px;
  }
  .dock-logo, .dock-spacer, .kbd-btn { display: none; }
  .shell { padding: 10px; gap: 10px; }
  .mobile-toggle { display: inline-flex; }
  .hero-grid { grid-template-columns: 1fr; }
  .sidebar {
    position: fixed;
    top: 10px;
    bottom: 80px;
    left: 10px;
    z-index: 50;
    transform: translateX(-115%);
    transition: transform 0.2s ease;
    background: var(--surface-solid);
  }
  .sidebar.open { transform: translateX(0); }
  .mob-backdrop.open { display: block; }
}
</style>
</head>
<body>

<!-- ==================== SPATIAL VERTICAL DOCK ==================== -->
<nav class="spatial-dock" aria-label="Workspace Navigation">
  <div class="dock-logo" title="FreeRouter OS v2 Enterprise">FR</div>

  <button class="dock-btn active" data-view="chat" title="Chat Workspace (Alt+1)">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/></svg>
  </button>

  <button class="dock-btn" data-view="arena" title="Multi-Model Arena (Alt+2)">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="3" width="8" height="18" rx="2"/><rect x="13" y="3" width="8" height="18" rx="2"/></svg>
  </button>

  <button class="dock-btn" data-view="studio" title="Agent Workflow Canvas (Alt+3)">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="2" y="3" width="6" height="6" rx="1.5"/><rect x="16" y="3" width="6" height="6" rx="1.5"/><rect x="9" y="15" width="6" height="6" rx="1.5"/><path d="M5 9v3a2 2 0 0 0 2 2h10a2 2 0 0 0 2-2V9"/><path d="M12 14v1"/></svg>
  </button>

  <button class="dock-btn" data-view="hud" title="Constellation Graph & HUD (Alt+4)">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="3"/><circle cx="19" cy="5" r="2"/><circle cx="5" cy="19" r="2"/><circle cx="19" cy="19" r="2"/><circle cx="5" cy="5" r="2"/><path d="M10 10L6.5 6.5M14 10l3.5-3.5M10 14l-3.5 3.5M14 14l3.5 3.5"/></svg>
  </button>

  <div class="dock-spacer"></div>

  <button class="dock-btn" id="openVaultDockBtn" title="API Key Vault & Settings">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="11" width="18" height="11" rx="2"/><path d="M7 11V7a5 5 0 0 1 10 0v4"/></svg>
    <span class="status-led" id="dockLed"></span>
  </button>
</nav>

<div class="mob-backdrop" id="mobBackdrop"></div>

<!-- ==================== APPLICATION SHELL ==================== -->
<div class="shell">
  <header class="topbar">
    <div class="topbar-left">
      <button class="btn btn-sm mobile-toggle" id="mobMenuBtn">☰</button>
      <div class="title-stack">
        <div class="title-line">
          <span>FreeRouter OS</span>
          <span class="pill pill-free">100% FREE ONLY</span>
          <span class="pill pill-warn" id="authStatusPill">Key সংযুক্ত নয়</span>
        </div>
        <div class="subtitle-line" id="topSubtitle">OpenRouter থেকে লাইভ ফ্রি মডেল সিঙ্ক হচ্ছে...</div>
      </div>
    </div>
    <div class="topbar-right">
      <button class="kbd-btn" id="openCmdBtn" title="Command Palette">
        <span>দ্রুত খুঁজুন...</span>
        <kbd>Ctrl K</kbd>
      </button>
      <button class="btn btn-sm" id="exportMdBtn" title="বর্তমান চ্যাট Markdown (.md) হিসেবে ডাউনলোড">⬇ .md</button>
      <button class="btn btn-sm" id="themeBtn" title="থিম পরিবর্তন করুন">☀ Light</button>
      <button class="btn btn-sm btn-primary" id="topVaultBtn">Connect Key</button>
    </div>
  </header>

  <div class="views-host">

    <!-- ==================== VIEW 1: CHAT WORKSPACE ==================== -->
    <section class="view-pane active" id="view-chat">
      <aside class="sidebar card" id="sidebarEl">
        <div class="seg-tabs">
          <button class="seg-tab active" data-side="models">মডেল (<span id="countModels">0</span>)</button>
          <button class="seg-tab" data-side="history">হিস্ট্রি (<span id="countChats">0</span>)</button>
        </div>

        <!-- Models Tab -->
        <div id="panelModels" style="display:flex;flex-direction:column;flex:1;min-height:0;">
          <div class="side-controls">
            <div class="row">
              <input class="input" id="searchModels" placeholder="ফ্রি মডেল খুঁজুন..." />
              <button class="btn btn-sm btn-icon" id="reloadModelsBtn" title="লাইভ রিফ্রেশ">↻</button>
            </div>
            <div class="row">
              <select class="select" id="providerSelect" style="flex:1;">
                <option value="ALL">সব প্রোভাইডার</option>
              </select>
              <button class="btn btn-sm" id="filterVisionBtn" title="শুধু Vision মডেল">👁</button>
              <button class="btn btn-sm" id="filterPinnedBtn" title="শুধু Pinned মডেল">★</button>
            </div>
          </div>
          <div class="side-scroll" id="modelListContainer"></div>
        </div>

        <!-- History Tab -->
        <div id="panelHistory" style="display:none;flex-direction:column;flex:1;min-height:0;">
          <div class="side-controls">
            <button class="btn btn-primary" id="newSessionBtn">+ নতুন চ্যাট শুরু করুন</button>
            <div class="row">
              <button class="btn btn-sm" style="flex:1;" id="backupDbBtn">Backup JSON</button>
              <button class="btn btn-sm" style="flex:1;" id="restoreDbBtn">Restore JSON</button>
              <input type="file" id="restoreDbInput" accept=".json" style="display:none;" />
            </div>
          </div>
          <div class="side-scroll" id="historyListContainer"></div>
        </div>
      </aside>

      <div class="chat-stage">
        <main class="chat-main card" id="chatDropZone">
          <!-- Neumorphic KPI Strip with 100% Real Data Sparklines -->
          <div class="kpi-strip">
            <div class="kpi-tile">
              <div>
                <div class="kpi-k">ভেরিফাইড ফ্রি মডেল</div>
                <div class="kpi-v" id="kpiModels">—</div>
              </div>
              <span class="pill pill-free">LIVE</span>
            </div>
            <div class="kpi-tile">
              <div>
                <div class="kpi-k">কনটেক্সট উইন্ডো</div>
                <div class="kpi-v" id="kpiCtx">—</div>
              </div>
              <span class="pill pill-blue" id="kpiCaps">—</span>
            </div>
            <div class="kpi-tile">
              <div>
                <div class="kpi-k">TTFT লেটেন্সি</div>
                <div class="kpi-v" id="kpiTtft">—</div>
              </div>
              <svg class="spark-svg" id="sparkTtft" viewBox="0 0 54 26"></svg>
            </div>
            <div class="kpi-tile">
              <div>
                <div class="kpi-k">স্ট্রিম স্পিড</div>
                <div class="kpi-v" id="kpiTps">—</div>
              </div>
              <svg class="spark-svg" id="sparkTps" viewBox="0 0 54 26"></svg>
            </div>
          </div>

          <!-- Chat Feed -->
          <div class="chat-feed" id="chatFeed"></div>

          <!-- Floating Glass Composer -->
          <div class="composer-dock">
            <div class="composer-inner">
              <div class="attach-strip" id="attachStrip"></div>
              <div class="composer-bar">
                <button class="btn btn-sm btn-icon" id="attachBtn" title="ছবি বা কোড ফাইল যোগ করুন (অথবা Ctrl+V পেস্ট)">📎</button>
                <input type="file" id="filePicker" accept="image/*,.txt,.md,.js,.ts,.py,.html,.css,.json,.csv,.sql,.xml" style="display:none;" />
                <button class="btn btn-sm btn-icon" id="micBtn" title="ভয়েস ইনপুট (Web Speech API)">🎙</button>
                <textarea id="promptBox" class="textarea" rows="1" placeholder="মেসেজ লিখুন, ছবি পেস্ট করুন (Ctrl+V), অথবা Ctrl+K চাপুন..."></textarea>
                <button class="btn btn-primary" id="sendBtn">পাঠান</button>
                <button class="btn btn-danger" id="abortBtn" style="display:none;">থামান</button>
              </div>
            </div>
          </div>
        </main>

        <!-- Split-Screen Live Artifact Preview Drawer -->
        <aside class="artifact-drawer card" id="artifactDrawer">
          <div class="artifact-head">
            <div class="row">
              <span class="pill pill-accent">LIVE CANVAS</span>
              <strong style="font-size:0.84rem;">Artifact Sandbox</strong>
            </div>
            <div class="row">
              <button class="btn btn-sm" id="artifactReloadBtn" title="রিলোড">↻</button>
              <button class="btn btn-sm" id="artifactDownloadBtn" title="HTML ডাউনলোড">⬇ HTML</button>
              <button class="btn btn-sm" id="artifactCloseBtn">✕</button>
            </div>
          </div>
          <iframe class="artifact-frame" id="artifactFrame" sandbox="allow-scripts"></iframe>
        </aside>
      </div>
    </section>

    <!-- ==================== VIEW 2: MULTI-MODEL ARENA ==================== -->
    <section class="view-pane" id="view-arena">
      <div class="arena-shell card">
        <div class="row" style="justify-content:space-between;flex-wrap:wrap;">
          <div>
            <strong>মাল্টি-মডেল অ্যারেনা (Parallel Live Benchmark)</strong>
            <div class="help">একই প্রম্পটে ২টি ফ্রি মডেলের আসল রেসপন্স, TTFT ও tokens/sec একসাথে তুলনা করুন।</div>
          </div>
          <button class="btn btn-sm btn-danger" id="arenaAbortBtn" style="display:none;">উভয় স্ট্রিম থামান</button>
        </div>
        <div class="arena-cols">
          <div class="arena-pane">
            <div class="arena-head">
              <div class="row">
                <span class="pill pill-accent">MODEL A</span>
                <select class="select" id="arenaModelA"></select>
              </div>
              <div class="help" id="arenaStatA">প্রস্তুত</div>
            </div>
            <div class="arena-body md" id="arenaOutA">একটি প্রম্পট লিখে লাইভ তুলনা শুরু করুন।</div>
          </div>
          <div class="arena-pane">
            <div class="arena-head">
              <div class="row">
                <span class="pill pill-free">MODEL B</span>
                <select class="select" id="arenaModelB"></select>
              </div>
              <div class="help" id="arenaStatB">প্রস্তুত</div>
            </div>
            <div class="arena-body md" id="arenaOutB">একটি প্রম্পট লিখে লাইভ তুলনা শুরু করুন।</div>
          </div>
        </div>
        <div class="composer-bar">
          <textarea id="arenaInput" class="textarea" rows="2" placeholder="দুই ফ্রি মডেলকে একসাথে পরীক্ষা করার প্রম্পট লিখুন..."></textarea>
          <button class="btn btn-primary" id="arenaGoBtn">তুলনা চালান</button>
        </div>
      </div>
    </section>

    <!-- ==================== VIEW 3: VISUAL AGENT WORKFLOW STUDIO ==================== -->
    <section class="view-pane" id="view-studio">
      <div class="studio-shell card">
        <div class="studio-bar">
          <input class="input" id="studioGoalInput" style="flex:1;min-width:260px;" placeholder="মূল লক্ষ্য লিখুন (যেমন: একটি ই-কমার্স ডেটাবেস স্কিমা তৈরি ও সিকিউরিটি অডিট করো)..." />
          <button class="btn btn-sm" id="studioAddBtn">+ এজেন্ট নোড</button>
          <button class="btn btn-sm btn-primary" id="studioRunBtn">▶ পাইপলাইন চালান</button>
          <button class="btn btn-sm btn-danger" id="studioStopBtn" style="display:none;">■ থামান</button>
        </div>
        <div class="studio-stage" id="studioStage">
          <svg class="studio-wires" id="studioWires"></svg>
          <div class="studio-nodes-wrap" id="studioNodesWrap"></div>
        </div>
      </div>
    </section>

    <!-- ==================== VIEW 4: DEVELOPER HUD & CONSTELLATION GRAPH ==================== -->
    <section class="view-pane" id="view-hud">
      <div class="hud-shell card">
        <div class="hud-box">
          <div class="hud-bar">
            <span>LIVE OPENROUTER FREE CONSTELLATION</span>
            <span id="hudGraphCount">0 nodes</span>
          </div>
          <div style="flex:1;position:relative;min-height:300px;" id="graphHost">
            <canvas id="constellationCanvas"></canvas>
            <div class="graph-tooltip" id="graphTooltip"></div>
          </div>
          <div style="padding:10px 14px;border-top:1px solid var(--border);display:flex;justify-content:space-between;align-items:center;gap:8px;flex-wrap:wrap;">
            <div class="help" id="hudSelInfo">নোডের উপর মাউস রাখুন বা ক্লিক করে সরাসরি চ্যাটে সুইচ করুন। নোডের আকার = আসল কনটেক্সট সাইজ।</div>
            <button class="btn btn-sm btn-primary" id="hudUseBtn" style="display:none;">এই মডেলে চ্যাট করুন</button>
          </div>
        </div>

        <div class="hud-right-stack">
          <div class="hud-box">
            <div class="hud-bar">
              <span>LIVE PROVIDER DISTRIBUTION</span>
              <span id="hudProvCount">0 providers</span>
            </div>
            <div class="provider-bars" id="providerBars"></div>
          </div>

          <div class="hud-box">
            <div class="hud-bar">
              <span>REAL-TIME TELEMETRY LOG</span>
              <button class="btn btn-sm" id="hudClearLogBtn">Clear</button>
            </div>
            <div class="term-feed" id="termFeed"></div>
          </div>
        </div>
      </div>
    </section>

  </div>
</div>

<!-- ==================== MODAL: SECURITY VAULT & ENGINE SETTINGS ==================== -->
<div class="modal-bg" id="vaultModal">
  <div class="modal-panel">
    <div class="modal-top">
      <strong>API Key সিকিউরিটি ভল্ট ও ইঞ্জিন সেটিংস</strong>
      <button class="btn btn-sm" id="closeVaultModalBtn">✕</button>
    </div>

    <div class="field">
      <label>পদ্ধতি ১: ১-ক্লিক OpenRouter OAuth PKCE (সার্ভারলেস ও সবচেয়ে নিরাপদ)</label>
      <div class="help">GitHub Pages বা localhost-এ কোনো ব্যাকএন্ড ছাড়াই সরাসরি আপনার OpenRouter অ্যাকাউন্ট যুক্ত হবে।</div>
      <button class="btn btn-primary" id="oauthStartBtn">⚡ Connect Free with OpenRouter</button>
    </div>

    <div class="sep"></div>

    <div class="field">
      <label>পদ্ধতি ২: ম্যানুয়াল API Key + AES-256-GCM এনক্রিপ্টেড ভল্ট (300,000 PBKDF2)</label>
      <input type="password" class="input" id="keyField" placeholder="sk-or-v1-..." autocomplete="off" />
      <input type="password" class="input" id="passField" placeholder="ভল্ট পাসওয়ার্ড (খালি রাখলে শুধু এই সেশনে মেমোরিতে থাকবে)" autocomplete="off" />
      <div class="row" style="flex-wrap:wrap;">
        <button class="btn btn-primary" id="saveKeyBtn">সংরক্ষণ / কানেক্ট</button>
        <button class="btn" id="unlockKeyBtn" style="display:none;">🔓 সংরক্ষিত ভল্ট আনলক</button>
        <button class="btn btn-danger" id="wipeKeyBtn">Key মুছুন</button>
      </div>
      <div class="help" id="vaultMsg"></div>
    </div>

    <div class="sep"></div>

    <div class="field">
      <label>System Prompt</label>
      <textarea class="textarea" id="sysPromptField" rows="2"></textarea>
    </div>

    <div class="row" style="flex-wrap:wrap;">
      <div class="field" style="flex:1;min-width:200px;">
        <label>Temperature (<span id="tempLabel">0.7</span>)</label>
        <input type="range" id="tempField" min="0" max="1.5" step="0.1" value="0.7" />
      </div>
      <div class="field" style="flex:1;min-width:220px;">
        <label>API Base URL</label>
        <input type="text" class="input" id="baseUrlField" value="https://openrouter.ai/api/v1" />
      </div>
    </div>

    <label class="row" style="cursor:pointer;font-size:0.82rem;">
      <input type="checkbox" id="fallbackField" checked />
      <span>429 Rate-Limit বা 503 এরর এলে স্বয়ংক্রিয়ভাবে পরবর্তী ভেরিফাইড ফ্রি মডেলে ফলব্যাক করবে</span>
    </label>

    <button class="btn btn-primary" id="applySettingsBtn" style="align-self:flex-start;">সেটিংস সংরক্ষণ করুন</button>
  </div>
</div>

<!-- ==================== MODAL: COMMAND PALETTE (CTRL+K) ==================== -->
<div class="modal-bg" id="cmdModal">
  <div class="cmd-panel">
    <input class="cmd-input" id="cmdInput" placeholder="মডেল খুঁজুন, থিম বদলান, বা ভিউ সুইচ করুন... (Esc বন্ধ করতে)" />
    <div class="cmd-list" id="cmdList"></div>
  </div>
</div>

<script>
(() => {
  "use strict";

  /* =========================================================================
     1. STATE & CONSTANTS (100% REAL DATA ONLY — ZERO MOCKS)
     ========================================================================= */
  const KEYS = {
    VAULT: "fros2_aes_vault",
    CFG: "fros2_config",
    PKCE: "fros2_pkce_v",
  };

  const THEMES = [
    { id: "light", label: "☀ Light" },
    { id: "spatial-dark", label: "◐ Spatial" },
    { id: "cyber-hud", label: "⌘ HUD" },
  ];

  const state = {
    apiKey: "",
    cfg: {
      theme: "light",
      endpoint: "https://openrouter.ai/api/v1",
      systemPrompt: "You are a precise, enterprise-grade AI assistant. Never invent facts.",
      temperature: 0.7,
      autoFallback: true,
      selectedModelId: "",
      pinnedIds: [],
    },
    freeModels: [],
    freeMap: new Map(),
    filterVision: false,
    filterPinned: false,
    sessions: [],
    activeSessionId: null,
    attachments: [],
    metricsHistory: { ttft: [], tps: [] }, // populated strictly from real API calls
    chatAbort: null,
    arenaAborts: [],
    studioAbort: null,
    activeArtifactHtml: "",
    studioNodes: [
      { id: "ag1", role: "Lead Analyst", instruction: "Break down the objective into clear technical requirements, risks, and constraints.", modelId: "", status: "idle", output: "", stats: "" },
      { id: "ag2", role: "Systems Architect", instruction: "Using the previous analysis, design a complete, production-ready solution with actionable steps.", modelId: "", status: "idle", output: "", stats: "" },
      { id: "ag3", role: "Security Auditor", instruction: "Audit the solution for flaws, edge cases, and output the final polished enterprise deliverable.", modelId: "", status: "idle", output: "", stats: "" },
    ],
    graphPoints: [],
    graphSelectedId: null,
    cmdIndex: 0,
    cmdItems: [],
    speechRec: null,
  };

  /* =========================================================================
     2. TELEMETRY LOGGER & SPARKLINE ENGINE (REAL DATA ONLY)
     ========================================================================= */
  function esc(s) {
    return String(s ?? "")
      .replace(/&/g, "&amp;")
      .replace(/</g, "&lt;")
      .replace(/>/g, "&gt;")
      .replace(/"/g, "&quot;")
      .replace(/'/g, "&#39;");
  }

  function log(level, msg) {
    const el = document.getElementById("termFeed");
    if (!el) return;
    const d = new Date();
    const ts = d.toTimeString().split(" ")[0] + "." + String(d.getMilliseconds()).padStart(3, "0");
    const cls = level === "ok" ? "t-ok" : level === "warn" ? "t-warn" : level === "err" ? "t-err" : "t-info";
    const row = document.createElement("div");
    row.innerHTML = `<span class="t-ts">[${ts}]</span> <span class="${cls}">[${level.toUpperCase()}]</span> ${esc(msg)}`;
    el.appendChild(row);
    el.scrollTop = el.scrollHeight;
  }

  function drawSparkline(svgId, values, colorVar) {
    const svg = document.getElementById(svgId);
    if (!svg) return;
    if (!values.length) {
      svg.innerHTML = `<line x1="2" y1="13" x2="52" y2="13" stroke="var(--border)" stroke-width="1.5" stroke-dasharray="3 3" />`;
      return;
    }
    const max = Math.max(...values, 1);
    const min = Math.min(...values, 0);
    const span = Math.max(max - min, 1);
    const pts = values.map((v, i) => {
      const x = values.length === 1 ? 27 : 2 + (i / (values.length - 1)) * 50;
      const y = 23 - ((v - min) / span) * 19;
      return `${x.toFixed(1)},${y.toFixed(1)}`;
    });
    svg.innerHTML = `<polyline fill="none" stroke="var(${colorVar})" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" points="${pts.join(" ")}" />`;
  }

  /* =========================================================================
     3. WEB CRYPTO AES-256-GCM VAULT & OAUTH PKCE
     ========================================================================= */
  const te = new TextEncoder();
  const td = new TextDecoder();

  function b64uEnc(bytes) {
    let bin = "";
    bytes.forEach((b) => (bin += String.fromCharCode(b)));
    return btoa(bin).replace(/\+/g, "-").replace(/\//g, "_").replace(/=+$/, "");
  }

  function b64uDec(str) {
    const pad = str.length % 4 === 0 ? "" : "=".repeat(4 - (str.length % 4));
    const bin = atob(str.replace(/-/g, "+").replace(/_/g, "/") + pad);
    const out = new Uint8Array(bin.length);
    for (let i = 0; i < bin.length; i++) out[i] = bin.charCodeAt(i);
    return out;
  }

  async function deriveAesKey(pass, salt) {
    const raw = await crypto.subtle.importKey("raw", te.encode(pass), "PBKDF2", false, ["deriveKey"]);
    return crypto.subtle.deriveKey(
      { name: "PBKDF2", salt, iterations: 300000, hash: "SHA-256" },
      raw,
      { name: "AES-GCM", length: 256 },
      false,
      ["encrypt", "decrypt"]
    );
  }

  async function encryptSecret(plain, pass) {
    const salt = crypto.getRandomValues(new Uint8Array(16));
    const iv = crypto.getRandomValues(new Uint8Array(12));
    const key = await deriveAesKey(pass, salt);
    const ct = await crypto.subtle.encrypt({ name: "AES-GCM", iv }, key, te.encode(plain));
    return JSON.stringify({ v: 2, salt: b64uEnc(salt), iv: b64uEnc(iv), ct: b64uEnc(new Uint8Array(ct)) });
  }

  async function decryptSecret(blob, pass) {
    const p = JSON.parse(blob);
    const key = await deriveAesKey(pass, b64uDec(p.salt));
    const pt = await crypto.subtle.decrypt({ name: "AES-GCM", iv: b64uDec(p.iv) }, key, b64uDec(p.ct));
    return td.decode(pt);
  }

  async function launchOAuthPKCE() {
    if (!crypto?.subtle) {
      alert("OAuth PKCE ব্যবহারের জন্য HTTPS (GitHub Pages বা localhost) প্রয়োজন।");
      return;
    }
    const verifier = b64uEnc(crypto.getRandomValues(new Uint8Array(48)));
    const challenge = b64uEnc(new Uint8Array(await crypto.subtle.digest("SHA-256", te.encode(verifier))));
    sessionStorage.setItem(KEYS.PKCE, verifier);
    const cb = window.location.origin + window.location.pathname;
    log("info", "Redirecting to OpenRouter OAuth PKCE...");
    window.location.href = `https://openrouter.ai/auth?callback_url=${encodeURIComponent(cb)}&code_challenge=${encodeURIComponent(challenge)}&code_challenge_method=S256`;
  }

  async function processOAuthReturn() {
    const code = new URLSearchParams(window.location.search).get("code");
    if (!code) return;
    const verifier = sessionStorage.getItem(KEYS.PKCE);
    window.history.replaceState({}, document.title, window.location.pathname);
    if (!verifier) return;
    try {
      log("info", "Exchanging PKCE code for API key...");
      const res = await fetch(`${baseUrl()}/auth/keys`, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ code, code_verifier: verifier, code_challenge_method: "S256" }),
      });
      const data = await res.json();
      if (!res.ok || !data.key) throw new Error(data.error?.message || `HTTP ${res.status}`);
      state.apiKey = data.key;
      sessionStorage.removeItem(KEYS.PKCE);
      refreshAuthUI();
      log("ok", "OpenRouter OAuth PKCE সফলভাবে যুক্ত হয়েছে।");
    } catch (err) {
      log("err", `OAuth ত্রুটি: ${err.message}`);
      alert(`OAuth কানেকশন ব্যর্থ: ${err.message}`);
    }
  }

  /* =========================================================================
     4. INDEXEDDB PERSISTENT CHAT STORAGE
     ========================================================================= */
  let idb = null;
  function getDB() {
    return new Promise((resolve, reject) => {
      if (idb) return resolve(idb);
      const req = indexedDB.open("FreeRouterOS_v2_DB", 1);
      req.onupgradeneeded = (e) => {
        const db = e.target.result;
        if (!db.objectStoreNames.contains("sessions")) {
          db.createObjectStore("sessions", { keyPath: "id" });
        }
      };
      req.onsuccess = () => { idb = req.result; resolve(idb); };
      req.onerror = () => reject(req.error);
    });
  }

  async function dbAll() {
    const db = await getDB();
    return new Promise((res, rej) => {
      const r = db.transaction("sessions", "readonly").objectStore("sessions").getAll();
      r.onsuccess = () => res((r.result || []).sort((a, b) => b.updatedAt - a.updatedAt));
      r.onerror = () => rej(r.error);
    });
  }

  async function dbPut(obj) {
    const db = await getDB();
    return new Promise((res, rej) => {
      const tx = db.transaction("sessions", "readwrite");
      tx.objectStore("sessions").put(obj);
      tx.oncomplete = () => res();
      tx.onerror = () => rej(tx.error);
    });
  }

  async function dbDel(id) {
    const db = await getDB();
    return new Promise((res, rej) => {
      const tx = db.transaction("sessions", "readwrite");
      tx.objectStore("sessions").delete(id);
      tx.oncomplete = () => res();
      tx.onerror = () => rej(tx.error);
    });
  }

  /* =========================================================================
     5. STRICT FREE-ONLY OPENROUTER MODEL ENGINE
     ========================================================================= */
  function baseUrl() {
    return (state.cfg.endpoint || "https://openrouter.ai/api/v1").replace(/\/+$/, "");
  }

  function isZeroCost(m) {
    const p = m?.pricing;
    if (!p || p.prompt === undefined || p.completion === undefined) return false;
    const vals = [Number(p.prompt), Number(p.completion), Number(p.request ?? 0), Number(p.image ?? 0)];
    return vals.every((n) => Number.isFinite(n) && n === 0);
  }

  function hasVision(m) {
    const arch = m.architecture || {};
    if (Array.isArray(arch.input_modalities) && arch.input_modalities.includes("image")) return true;
    return String(arch.modality || "").toLowerCase().includes("image");
  }

  function hasReasoning(m) {
    const sp = m.supported_parameters || [];
    if (Array.isArray(sp) && (sp.includes("reasoning") || sp.includes("include_reasoning"))) return true;
    return /r1|qwq|think|reason/i.test(m.id || "");
  }

  async function syncFreeModels() {
    const t0 = performance.now();
    const url = `${baseUrl()}/models`;
    log("info", `GET ${url}`);
    document.getElementById("topSubtitle").textContent = "OpenRouter লাইভ ফ্রি মডেল সিঙ্ক হচ্ছে...";
    try {
      const headers = { Accept: "application/json" };
      if (state.apiKey) headers.Authorization = `Bearer ${state.apiKey}`;
      const res = await fetch(url, { headers });
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      const json = await res.json();
      const raw = Array.isArray(json.data) ? json.data : [];

      const free = [];
      state.freeMap.clear();
      for (const m of raw) {
        if (!isZeroCost(m) || !m.id) continue;
        const provider = m.id.includes("/") ? m.id.split("/")[0] : "other";
        const item = {
          id: m.id,
          name: m.name || m.id,
          provider,
          ctx: Number(m.context_length) || 0,
          vision: hasVision(m),
          reasoning: hasReasoning(m),
        };
        free.push(item);
        state.freeMap.set(item.id, item);
      }

      free.sort((a, b) => a.name.localeCompare(b.name));
      state.freeModels = free;

      if (!state.cfg.selectedModelId || !state.freeMap.has(state.cfg.selectedModelId)) {
        state.cfg.selectedModelId = free[0]?.id || "";
      }

      log("ok", `সিঙ্ক সম্পন্ন (${Math.round(performance.now() - t0)}ms): ${raw.length}টির মধ্যে ${free.length}টি ভেরিফাইড ফ্রি মডেল।`);
      fillProviderDropdown();
      fillArenaAndStudioDropdowns();
      refreshKPIs();
      renderModels();
      renderStudio();
      renderProviderBars();
      drawConstellation();
    } catch (err) {
      log("err", `মডেল সিঙ্ক ব্যর্থ: ${err.message}`);
      document.getElementById("topSubtitle").textContent = `মডেল লোড ব্যর্থ: ${err.message}`;
      document.getElementById("modelListContainer").innerHTML =
        `<div style="padding:14px;color:var(--danger);font-size:0.82rem;">OpenRouter API সংযোগ ব্যর্থ: ${esc(err.message)}</div>`;
    }
  }

  /* =========================================================================
     6. REAL-TIME STREAMING ENGINE (REASONING + AUTO-FALLBACK + LIVE METRICS)
     ========================================================================= */
  async function streamOpenRouter({ modelId, messages, signal, onUpdate, onDoneMetrics, allowFallback = true }) {
    if (!state.apiKey) {
      throw new Error("API Key যুক্ত নেই। উপরের 'Connect Key' বাটনে ক্লিক করে OpenRouter যুক্ত করুন।");
    }
    if (!state.freeMap.has(modelId)) {
      throw new Error(`নিরাপত্তা ব্লক: '${modelId}' ভেরিফাইড ফ্রি মডেল লিস্টে নেই।`);
    }

    const queue = [modelId];
    if (allowFallback && state.cfg.autoFallback) {
      for (const m of state.freeModels) {
        if (m.id !== modelId && queue.length < 4) queue.push(m.id);
      }
    }

    let lastErr = null;
    for (let i = 0; i < queue.length; i++) {
      const target = queue[i];
      if (i > 0) log("warn", `Auto-Fallback -> ${target}`);

      const tStart = performance.now();
      let tFirst = null;
      let chars = 0;

      try {
        const res = await fetch(`${baseUrl()}/chat/completions`, {
          method: "POST",
          headers: {
            Authorization: `Bearer ${state.apiKey}`,
            "Content-Type": "application/json",
            "HTTP-Referer": window.location.origin,
            "X-Title": "FreeRouter OS v2",
          },
          body: JSON.stringify({
            model: target,
            messages,
            temperature: Number(state.cfg.temperature) || 0.7,
            stream: true,
          }),
          signal,
        });

        if (!res.ok) {
          let errMsg = `HTTP ${res.status}`;
          try { errMsg = (await res.json()).error?.message || errMsg; } catch {}
          log("err", `${target} (${res.status}): ${errMsg}`);
          if ((res.status === 429 || res.status === 502 || res.status === 503) && i < queue.length - 1) {
            lastErr = new Error(errMsg);
            continue;
          }
          throw new Error(errMsg);
        }

        const reader = res.body.getReader();
        const decoder = new TextDecoder("utf-8");
        let buf = "";
        let content = "";
        let reasoning = "";

        while (true) {
          const { done, value } = await reader.read();
          if (done) break;
          buf += decoder.decode(value, { stream: true });
          const lines = buf.split("\n");
          buf = lines.pop() || "";

          for (const line of lines) {
            if (!line.startsWith("data:")) continue;
            const payload = line.slice(5).trim();
            if (payload === "[DONE]") break;
            try {
              const obj = JSON.parse(payload);
              if (obj.error) throw new Error(obj.error.message || "Stream error");
              const delta = obj.choices?.[0]?.delta;
              if (!delta) continue;

              const rTok = delta.reasoning || delta.reasoning_content || "";
              const cTok = delta.content || "";
              if (rTok || cTok) {
                if (tFirst === null) tFirst = performance.now();
                reasoning += rTok;
                content += cTok;
                chars += rTok.length + cTok.length;
                const sec = Math.max((performance.now() - tFirst) / 1000, 0.05);
                const tps = (chars / 4) / sec;
                const ttft = Math.round(tFirst - tStart);
                const parsed = splitThinkTags(content, reasoning);
                onUpdate({ ...parsed, modelUsed: target, ttft, tps });
              }
            } catch (e) {
              if (e.message && !e.message.includes("JSON")) throw e;
            }
          }
        }

        const ttft = tFirst ? Math.round(tFirst - tStart) : Math.round(performance.now() - tStart);
        const sec = Math.max((performance.now() - (tFirst || tStart)) / 1000, 0.05);
        const tps = (chars / 4) / sec;
        const parsed = splitThinkTags(content, reasoning);
        log("ok", `${target} সম্পন্ন • TTFT ${ttft}ms • ${tps.toFixed(1)} tok/s`);
        if (onDoneMetrics) onDoneMetrics({ ttft, tps });
        return { ...parsed, modelUsed: target, ttft, tps };
      } catch (err) {
        if (err.name === "AbortError") throw err;
        lastErr = err;
        if (i === queue.length - 1) throw err;
      }
    }
    throw lastErr || new Error("অজানা ত্রুটি।");
  }

  function splitThinkTags(content, explicitReasoning) {
    let r = explicitReasoning || "";
    let c = content || "";
    const match = c.match(/^<think>([\s\S]*?)(?:<\/think>|$)/i);
    if (match) {
      r = (r ? r + "\n" : "") + match[1].trim();
      c = c.slice(match[0].length).trimStart();
    }
    return { content: c, reasoning: r };
  }

  /* =========================================================================
     7. FULL MARKDOWN + BUILT-IN SYNTAX HIGHLIGHTER + LIVE ARTIFACT SANDBOX
     ========================================================================= */
  const artifactStore = new Map();
  let artifactCounter = 0;

  function highlightCode(raw, lang) {
    let s = esc(raw);
    if (!/^(js|javascript|ts|typescript|py|python|json|css|html|bash|sh|sql)$/i.test(lang)) {
      return s;
    }
    // Extract strings & comments safely via placeholders
    const tokens = [];
    const hold = (cls, text) => {
      const idx = tokens.length;
      tokens.push(`<span class="${cls}">${text}</span>`);
      return `\u0000T${idx}\u0000`;
    };

    s = s.replace(/(\/\/[^\n]*|\/\*[\s\S]*?\*\/|#[^\n]*)/g, (m) => hold("tok-com", m));
    s = s.replace(/(&quot;(?:\\.|[^&]|&(?!quot;))*?&quot;|&#39;(?:\\.|[^&]|&(?!#39;))*?&#39;|`[^`]*`)/g, (m) => hold("tok-str", m));
    s = s.replace(/\b(\d+(?:\.\d+)?)\b/g, '<span class="tok-num">$1</span>');
    s = s.replace(/\b(const|let|var|function|return|async|await|if|else|for|while|class|import|from|export|default|try|catch|def|elif|True|False|None|SELECT|FROM|WHERE|CREATE|TABLE|INSERT|UPDATE)\b/g, '<span class="tok-kw">$1</span>');
    s = s.replace(/\b([a-zA-Z_][a-zA-Z0-9_]*)(?=\s*\()/g, '<span class="tok-fn">$1</span>');

    return s.replace(/\u0000T(\d+)\u0000/g, (_, idx) => tokens[Number(idx)]);
  }

  function renderMD(text) {
    const blocks = [];
    let src = String(text || "").replace(/\r\n/g, "\n");

    src = src.replace(/```([a-zA-Z0-9_+-]*)\n?([\s\S]*?)```/g, (_, lang, code) => {
      const idx = blocks.length;
      const cleanLang = (lang || "text").toLowerCase();
      const body = code.replace(/\n$/, "");
      let canvasBtn = "";
      if (cleanLang === "html" || cleanLang === "htm" || cleanLang === "svg") {
        const aid = `art_${++artifactCounter}`;
        artifactStore.set(aid, body);
        canvasBtn = `<button class="code-act" data-artifact="${aid}">▶ Live Canvas</button>`;
      }
      blocks.push(
        `<div class="code-card"><div class="code-head"><span>${esc(cleanLang)}</span><div class="code-head-btns">${canvasBtn}<button class="code-act" data-copy-code="1">Copy</button></div></div><pre><code>${highlightCode(body, cleanLang)}</code></pre></div>`
      );
      return `\n@@BLK_${idx}@@\n`;
    });

    const lines = src.split("\n");
    const out = [];
    let ul = false, ol = false;
    const endLists = () => {
      if (ul) { out.push("</ul>"); ul = false; }
      if (ol) { out.push("</ol>"); ol = false; }
    };
    const inline = (l) => {
      let r = esc(l);
      r = r.replace(/`([^`]+)`/g, '<code class="inline">$1</code>');
      r = r.replace(/\*\*([^*]+)\*\*/g, "<strong>$1</strong>");
      r = r.replace(/\*([^*]+)\*/g, "<em>$1</em>");
      r = r.replace(/\[([^\]]+)\]\((https?:\/\/[^\s)]+)\)/g, '<a href="$2" target="_blank" rel="noopener noreferrer">$1</a>');
      return r;
    };

    for (let i = 0; i < lines.length; i++) {
      const t = lines[i].trim();
      if (/^@@BLK_\d+@@$/.test(t)) { endLists(); out.push(t); continue; }
      if (/^---+$/.test(t)) { endLists(); out.push("<hr>"); continue; }

      if (t.startsWith("|") && i + 1 < lines.length && /^\|?[\s:-]+\|[\s|:-]*$/.test(lines[i + 1].trim())) {
        endLists();
        const parse = (row) => row.trim().replace(/^\|/, "").replace(/\|$/, "").split("|").map((c) => inline(c.trim()));
        const hd = parse(t);
        i += 2;
        const rows = [];
        while (i < lines.length && lines[i].trim().startsWith("|")) { rows.push(parse(lines[i])); i++; }
        i--;
        out.push(`<table><thead><tr>${hd.map((h) => `<th>${h}</th>`).join("")}</tr></thead><tbody>${rows.map((r) => `<tr>${r.map((c) => `<td>${c}</td>`).join("")}</tr>`).join("")}</tbody></table>`);
        continue;
      }
      if (/^###\s+/.test(t)) { endLists(); out.push(`<h3>${inline(t.slice(4))}</h3>`); continue; }
      if (/^##\s+/.test(t)) { endLists(); out.push(`<h2>${inline(t.slice(3))}</h2>`); continue; }
      if (/^#\s+/.test(t)) { endLists(); out.push(`<h1>${inline(t.slice(2))}</h1>`); continue; }
      if (/^>\s?/.test(t)) { endLists(); out.push(`<blockquote>${inline(t.replace(/^>\s?/, ""))}</blockquote>`); continue; }
      if (/^[-*]\s+/.test(t)) {
        if (ol) { out.push("</ol>"); ol = false; }
        if (!ul) { out.push("<ul>"); ul = true; }
        out.push(`<li>${inline(t.replace(/^[-*]\s+/, ""))}</li>`);
        continue;
      }
      if (/^\d+\.\s+/.test(t)) {
        if (ul) { out.push("</ul>"); ul = false; }
        if (!ol) { out.push("<ol>"); ol = true; }
        out.push(`<li>${inline(t.replace(/^\d+\.\s+/, ""))}</li>`);
        continue;
      }
      if (t === "") { endLists(); continue; }
      endLists();
      out.push(`<p>${inline(lines[i])}</p>`);
    }
    endLists();

    let html = out.join("");
    blocks.forEach((b, idx) => { html = html.replace(`@@BLK_${idx}@@`, b); });
    return html;
  }

  function renderAssistantBody(content, reasoning) {
    let html = "";
    if (reasoning && reasoning.trim()) {
      html += `<details class="think-box"><summary><span>🧠 Reasoning / Thinking Process</span><span>(${reasoning.length} chars)</span></summary><div class="think-body">${esc(reasoning)}</div></details>`;
    }
    html += renderMD(content || (reasoning ? "_উত্তর তৈরি হচ্ছে..._" : ""));
    return html;
  }

  function openArtifactCanvas(htmlCode) {
    state.activeArtifactHtml = htmlCode;
    document.getElementById("artifactFrame").srcdoc = htmlCode;
    document.getElementById("artifactDrawer").classList.add("open");
  }

  /* =========================================================================
     8. UI RENDERERS: MODELS, KPIs, SESSIONS, CHAT, MESSAGE ACTIONS
     ========================================================================= */
  function refreshAuthUI() {
    const led = document.getElementById("dockLed");
    const pill = document.getElementById("authStatusPill");
    const topBtn = document.getElementById("topVaultBtn");
    const hasVault = !!localStorage.getItem(KEYS.VAULT);
    document.getElementById("unlockKeyBtn").style.display = hasVault && !state.apiKey ? "inline-flex" : "none";

    if (state.apiKey) {
      led.classList.add("online");
      pill.className = "pill pill-free";
      pill.textContent = "API সক্রিয়";
      topBtn.textContent = "Vault & Settings";
    } else {
      led.classList.remove("online");
      pill.className = "pill pill-warn";
      pill.textContent = hasVault ? "Vault লকড" : "Key সংযুক্ত নয়";
      topBtn.textContent = hasVault ? "Unlock Vault" : "Connect Key";
    }
  }

  function refreshKPIs(live = null) {
    document.getElementById("kpiModels").textContent = state.freeModels.length ? String(state.freeModels.length) : "0";
    document.getElementById("countModels").textContent = String(state.freeModels.length);
    document.getElementById("countChats").textContent = String(state.sessions.length);

    const m = state.freeMap.get(state.cfg.selectedModelId);
    if (m) {
      document.getElementById("kpiCtx").textContent = m.ctx ? `${Math.round(m.ctx / 1024)}K` : "N/A";
      const caps = [m.vision ? "Vision" : "", m.reasoning ? "Think" : ""].filter(Boolean).join(" • ") || "Text";
      document.getElementById("kpiCaps").textContent = caps;
      document.getElementById("topSubtitle").textContent = `${m.name} (${m.id})`;
    }

    if (live) {
      document.getElementById("kpiTtft").textContent = `${live.ttft}ms`;
      document.getElementById("kpiTps").textContent = `${live.tps.toFixed(1)}/s`;
    }
    drawSparkline("sparkTtft", state.metricsHistory.ttft.slice(-12), "--accent");
    drawSparkline("sparkTps", state.metricsHistory.tps.slice(-12), "--success");
  }

  function fillProviderDropdown() {
    const provs = [...new Set(state.freeModels.map((m) => m.provider))].sort();
    document.getElementById("providerSelect").innerHTML =
      `<option value="ALL">সব প্রোভাইডার (${provs.length})</option>` +
      provs.map((p) => `<option value="${esc(p)}">${esc(p)}</option>`).join("");
  }

  function renderModels() {
    const q = (document.getElementById("searchModels").value || "").toLowerCase().trim();
    const prov = document.getElementById("providerSelect").value;
    const pinnedSet = new Set(state.cfg.pinnedIds || []);
    const box = document.getElementById("modelListContainer");

    const list = state.freeModels
      .filter((m) => {
        if (prov !== "ALL" && m.provider !== prov) return false;
        if (state.filterVision && !m.vision) return false;
        if (state.filterPinned && !pinnedSet.has(m.id)) return false;
        if (q && !m.name.toLowerCase().includes(q) && !m.id.toLowerCase().includes(q)) return false;
        return true;
      })
      .sort((a, b) => Number(pinnedSet.has(b.id)) - Number(pinnedSet.has(a.id)) || a.name.localeCompare(b.name));

    if (!list.length) {
      box.innerHTML = `<div style="padding:14px;color:var(--muted);font-size:0.82rem;">কোনো ফ্রি মডেল পাওয়া যায়নি।</div>`;
      return;
    }

    box.innerHTML = "";
    list.forEach((m) => {
      const pinned = pinnedSet.has(m.id);
      const el = document.createElement("div");
      el.className = "model-card" + (m.id === state.cfg.selectedModelId ? " active" : "");
      el.innerHTML = `
        <div class="model-card-body">
          <div class="model-title">${esc(m.name)}</div>
          <div class="model-tags">
            <span class="m-tag">${esc(m.provider)}</span>
            <span class="m-tag">${m.ctx ? Math.round(m.ctx / 1024) + "K" : "Free"}</span>
            ${m.vision ? `<span class="m-tag vision">Vision</span>` : ""}
            ${m.reasoning ? `<span class="m-tag reason">Think</span>` : ""}
          </div>
        </div>
        <div class="model-right-ctrl">
          <button class="pin-btn ${pinned ? "pinned" : ""}" title="পিন করুন">★</button>
          <div class="orange-check">✓</div>
        </div>
      `;
      el.querySelector(".pin-btn").onclick = (e) => {
        e.stopPropagation();
        if (pinnedSet.has(m.id)) {
          state.cfg.pinnedIds = state.cfg.pinnedIds.filter((x) => x !== m.id);
        } else {
          state.cfg.pinnedIds.push(m.id);
        }
        saveCfg();
        renderModels();
      };
      el.onclick = () => selectModel(m.id);
      box.appendChild(el);
    });
  }

  function selectModel(id) {
    if (!state.freeMap.has(id)) return;
    state.cfg.selectedModelId = id;
    saveCfg();
    refreshKPIs();
    renderModels();
    drawConstellation();
    closeMobSidebar();
  }

  function activeSession() {
    return state.sessions.find((s) => s.id === state.activeSessionId) || null;
  }

  async function createSession() {
    const s = {
      id: "s_" + Date.now() + "_" + Math.random().toString(36).slice(2, 6),
      title: "নতুন চ্যাট",
      updatedAt: Date.now(),
      messages: [],
    };
    state.sessions.unshift(s);
    state.activeSessionId = s.id;
    await dbPut(s);
    renderHistory();
    renderFeed();
    refreshKPIs();
    return s;
  }

  function renderHistory() {
    const box = document.getElementById("historyListContainer");
    document.getElementById("countChats").textContent = String(state.sessions.length);
    if (!state.sessions.length) {
      box.innerHTML = `<div style="padding:14px;color:var(--muted);font-size:0.82rem;">এখনো কোনো চ্যাট হিস্ট্রি নেই।</div>`;
      return;
    }
    box.innerHTML = "";
    state.sessions.forEach((s) => {
      const item = document.createElement("div");
      item.className = "session-card" + (s.id === state.activeSessionId ? " active" : "");
      const dt = new Date(s.updatedAt).toLocaleString("bn-BD", { month: "short", day: "numeric", hour: "2-digit", minute: "2-digit" });
      item.innerHTML = `
        <div style="min-width:0;flex:1;">
          <div class="session-name">${esc(s.title)}</div>
          <div class="session-meta">${s.messages.length} মেসেজ • ${dt}</div>
        </div>
        <button class="btn btn-sm btn-ghost" title="মুছুন">🗑</button>
      `;
      item.onclick = (e) => {
        if (e.target.closest("button")) return;
        state.activeSessionId = s.id;
        renderHistory();
        renderFeed();
        closeMobSidebar();
      };
      item.querySelector("button").onclick = async () => {
        await dbDel(s.id);
        state.sessions = state.sessions.filter((x) => x.id !== s.id);
        if (state.activeSessionId === s.id) state.activeSessionId = state.sessions[0]?.id || null;
        renderHistory();
        renderFeed();
        refreshKPIs();
      };
      box.appendChild(item);
    });
  }

  function renderFeed() {
    const feed = document.getElementById("chatFeed");
    const s = activeSession();
    if (!s || !s.messages.length) {
      feed.innerHTML = `
        <div class="hero-empty">
          <h1>FreeRouter OS Enterprise</h1>
          <p>কোনো সার্ভার খরচ নেই—সরাসরি ব্রাউজার থেকে OpenRouter-এর ভেরিফাইড ফ্রি মডেল, Reasoning, Live HTML Canvas, Arena এবং Visual Agent Pipeline চালান।</p>
          <div class="hero-grid">
            <div class="hero-stat"><strong>⚡ Ctrl + K</strong>দ্রুত মডেল, থিম বা ভিউ সুইচ</div>
            <div class="hero-stat"><strong>🎨 Live Canvas</strong>HTML/SVG কোডের স্প্লিট প্রিভিউ</div>
            <div class="hero-stat"><strong>🔒 AES-256-GCM</strong>PKCE OAuth বা লোকাল এনক্রিপ্টেড ভল্ট</div>
          </div>
          ${!state.apiKey ? `<div class="row" style="justify-content:center;flex-wrap:wrap;"><button class="btn btn-primary" onclick="document.getElementById('oauthStartBtn').click()">⚡ OpenRouter ১-ক্লিক কানেক্ট</button><button class="btn" onclick="document.getElementById('openVaultDockBtn').click()">🔑 নিজের API Key সেট করুন</button></div>` : `<div class="help">বাম পাশ থেকে যেকোনো ফ্রি মডেল বেছে নিয়ে নিচে প্রশ্ন লিখুন।</div>`}
        </div>`;
      return;
    }
    feed.innerHTML = "";
    s.messages.forEach((m, idx) => mountMessage(m, idx));
    feed.scrollTop = feed.scrollHeight;
  }

  function mountMessage(msg, idx) {
    const feed = document.getElementById("chatFeed");
    const hero = feed.querySelector(".hero-empty");
    if (hero) hero.remove();

    const block = document.createElement("div");
    block.className = `msg-block ${msg.role}`;
    const who = msg.role === "user" ? "আপনি" : (msg.modelName || msg.modelId || "AI");
    const metricBadge = msg.ttft ? `<span>• ${msg.ttft}ms • ${Number(msg.tps || 0).toFixed(1)} tok/s</span>` : "";
    const thumb = msg.imageUrl ? `<img class="msg-thumb" src="${msg.imageUrl}" alt="Attachment" />` : "";
    const inner = msg.role === "user"
      ? thumb + esc(msg.displayText || msg.content).replace(/\n/g, "<br>")
      : renderAssistantBody(msg.content, msg.reasoning);

    const actionsHtml = msg.role === "user"
      ? `<button class="act-btn" data-act="edit" data-idx="${idx}">✎ Edit & Resend</button><button class="act-btn" data-act="copy" data-idx="${idx}">Copy</button>`
      : `<button class="act-btn" data-act="copy" data-idx="${idx}">Copy</button><button class="act-btn" data-act="regen" data-idx="${idx}">↻ Regenerate</button><button class="act-btn" data-act="speak" data-idx="${idx}">🔊 Listen</button>`;

    block.innerHTML = `
      <div class="msg-meta-row"><strong>${esc(who)}</strong>${metricBadge}</div>
      <div class="msg-bubble md">${inner}</div>
      <div class="msg-actions">${actionsHtml}</div>
    `;
    feed.appendChild(block);
    feed.scrollTop = feed.scrollHeight;
    return block.querySelector(".msg-bubble");
  }

  /* =========================================================================
     9. CHAT EXECUTION, EDIT, REGENERATE, ATTACHMENTS, VOICE
     ========================================================================= */
  function renderAttachments() {
    const strip = document.getElementById("attachStrip");
    strip.innerHTML = "";
    state.attachments.forEach((a, i) => {
      const chip = document.createElement("span");
      chip.className = "attach-pill";
      chip.innerHTML = `${a.type === "image" ? "🖼" : "📄"} ${esc(a.name)} <button style="border:none;background:none;cursor:pointer;color:inherit;font-weight:800;">✕</button>`;
      chip.querySelector("button").onclick = () => { state.attachments.splice(i, 1); renderAttachments(); };
      strip.appendChild(chip);
    });
  }

  function ingestFile(file) {
    if (!file) return;
    const reader = new FileReader();
    if (file.type.startsWith("image/")) {
      reader.onload = () => {
        state.attachments.push({ type: "image", name: file.name || "pasted-image.png", data: reader.result });
        renderAttachments();
      };
      reader.readAsDataURL(file);
    } else {
      reader.onload = () => {
        state.attachments.push({ type: "text", name: file.name, data: String(reader.result).slice(0, 80000) });
        renderAttachments();
      };
      reader.readAsText(file);
    }
  }

  async function runAssistantTurn(session) {
    const model = state.freeMap.get(state.cfg.selectedModelId);
    if (!model) return alert("অনুগ্রহ করে একটি ফ্রি মডেল সিলেক্ট করুন।");

    const apiMessages = [];
    if (state.cfg.systemPrompt.trim()) apiMessages.push({ role: "system", content: state.cfg.systemPrompt.trim() });
    for (const m of session.messages) {
      if (m.role === "user" && m.imageUrl) {
        apiMessages.push({
          role: "user",
          content: [{ type: "text", text: m.content || "Analyze this image." }, { type: "image_url", image_url: { url: m.imageUrl } }],
        });
      } else {
        apiMessages.push({ role: m.role, content: m.content });
      }
    }

    const aiMsg = { role: "assistant", content: "", reasoning: "", modelId: model.id, modelName: model.name };
    const bubble = mountMessage({ ...aiMsg, content: "সংযোগ স্থাপন হচ্ছে..." }, session.messages.length);

    state.chatAbort = new AbortController();
    document.getElementById("sendBtn").style.display = "none";
    document.getElementById("abortBtn").style.display = "inline-flex";

    try {
      const res = await streamOpenRouter({
        modelId: model.id,
        messages: apiMessages,
        signal: state.chatAbort.signal,
        onUpdate: (u) => {
          aiMsg.content = u.content;
          aiMsg.reasoning = u.reasoning;
          aiMsg.modelId = u.modelUsed;
          bubble.innerHTML = renderAssistantBody(u.content, u.reasoning);
          refreshKPIs({ ttft: u.ttft, tps: u.tps });
          const feed = document.getElementById("chatFeed");
          feed.scrollTop = feed.scrollHeight;
        },
        onDoneMetrics: ({ ttft, tps }) => {
          state.metricsHistory.ttft.push(ttft);
          state.metricsHistory.tps.push(Number(tps.toFixed(1)));
          refreshKPIs({ ttft, tps });
        },
      });
      aiMsg.content = res.content || "(কোনো উত্তর আসেনি)";
      aiMsg.reasoning = res.reasoning || "";
      aiMsg.ttft = res.ttft;
      aiMsg.tps = res.tps;
      aiMsg.modelName = state.freeMap.get(res.modelUsed)?.name || res.modelUsed;
      session.messages.push(aiMsg);
      session.updatedAt = Date.now();
      await dbPut(session);
      renderHistory();
      renderFeed();
    } catch (err) {
      if (err.name === "AbortError") {
        if (aiMsg.content || aiMsg.reasoning) {
          session.messages.push(aiMsg);
          await dbPut(session);
          renderFeed();
        }
      } else {
        bubble.innerHTML = `<span style="color:var(--danger);">${esc(err.message)}</span>`;
      }
    } finally {
      state.chatAbort = null;
      document.getElementById("sendBtn").style.display = "inline-flex";
      document.getElementById("abortBtn").style.display = "none";
    }
  }

  async function sendPrompt() {
    const box = document.getElementById("promptBox");
    const text = box.value.trim();
    if (!text && !state.attachments.length) return;

    let session = activeSession();
    if (!session) session = await createSession();

    let full = text;
    let img = null;
    for (const a of state.attachments) {
      if (a.type === "image") img = a.data;
      else full += `\n\n--- File: ${a.name} ---\n${a.data}`;
    }

    const userMsg = {
      role: "user",
      content: full,
      displayText: text || `[ফাইল: ${state.attachments.map((a) => a.name).join(", ")}]`,
      imageUrl: img,
    };
    session.messages.push(userMsg);
    if (session.messages.length === 1) session.title = (text || "ফাইল চ্যাট").slice(0, 44);
    session.updatedAt = Date.now();
    await dbPut(session);

    box.value = "";
    box.style.height = "auto";
    state.attachments = [];
    renderAttachments();
    renderHistory();
    mountMessage(userMsg, session.messages.length - 1);
    await runAssistantTurn(session);
  }

  /* =========================================================================
     10. MULTI-MODEL ARENA
     ========================================================================= */
  function fillArenaAndStudioDropdowns() {
    const opts = state.freeModels.map((m) => `<option value="${esc(m.id)}">${esc(m.name)}</option>`).join("");
    const a = document.getElementById("arenaModelA");
    const b = document.getElementById("arenaModelB");
    a.innerHTML = opts;
    b.innerHTML = opts;
    if (state.freeModels.length > 1) b.selectedIndex = 1;

    state.studioNodes.forEach((n, idx) => {
      if (!n.modelId || !state.freeMap.has(n.modelId)) {
        n.modelId = state.freeModels[idx % Math.max(state.freeModels.length, 1)]?.id || "";
      }
    });
  }

  async function runArena() {
    const prompt = document.getElementById("arenaInput").value.trim();
    const mA = document.getElementById("arenaModelA").value;
    const mB = document.getElementById("arenaModelB").value;
    if (!prompt || !mA || !mB) return;

    stopArena();
    const cA = new AbortController(), cB = new AbortController();
    state.arenaAborts = [cA, cB];
    document.getElementById("arenaGoBtn").disabled = true;
    document.getElementById("arenaAbortBtn").style.display = "inline-flex";
    document.getElementById("arenaOutA").textContent = "স্ট্রিম চলছে...";
    document.getElementById("arenaOutB").textContent = "স্ট্রিম চলছে...";

    const fire = async (id, outId, statId, sig) => {
      try {
        await streamOpenRouter({
          modelId: id,
          messages: [{ role: "user", content: prompt }],
          signal: sig,
          allowFallback: false,
          onUpdate: (u) => {
            document.getElementById(outId).innerHTML = renderAssistantBody(u.content, u.reasoning);
            document.getElementById(statId).textContent = `TTFT: ${u.ttft}ms • ${u.tps.toFixed(1)} tok/s`;
          },
        });
      } catch (err) {
        if (err.name !== "AbortError") {
          document.getElementById(outId).innerHTML = `<span style="color:var(--danger);">${esc(err.message)}</span>`;
        }
      }
    };

    await Promise.all([
      fire(mA, "arenaOutA", "arenaStatA", cA.signal),
      fire(mB, "arenaOutB", "arenaStatB", cB.signal),
    ]);
    stopArena();
  }

  function stopArena() {
    state.arenaAborts.forEach((c) => c.abort());
    state.arenaAborts = [];
    document.getElementById("arenaGoBtn").disabled = false;
    document.getElementById("arenaAbortBtn").style.display = "none";
  }

  /* =========================================================================
     11. VISUAL AGENT WORKFLOW STUDIO WITH SVG BEZIER FLOW WIRES
     ========================================================================= */
  function renderStudio() {
    const wrap = document.getElementById("studioNodesWrap");
    wrap.innerHTML = "";
    const opts = state.freeModels.map((m) => `<option value="${esc(m.id)}">${esc(m.name)}</option>`).join("");

    state.studioNodes.forEach((node, i) => {
      const card = document.createElement("div");
      card.className = `agent-card ${node.status}`;
      card.dataset.nodeIdx = String(i);
      card.innerHTML = `
        <div class="row" style="justify-content:space-between;">
          <span class="pill pill-accent">AGENT ${i + 1}</span>
          <span class="help">${esc(node.stats || node.status.toUpperCase())}</span>
          ${state.studioNodes.length > 1 ? `<button class="btn btn-sm btn-ghost" data-rm-ag="${i}">✕</button>` : ""}
        </div>
        <input class="input" data-ag-role="${i}" value="${esc(node.role)}" placeholder="এজেন্টের ভূমিকা" />
        <select class="select" data-ag-model="${i}">${opts}</select>
        <textarea class="textarea" rows="2" data-ag-inst="${i}">${esc(node.instruction)}</textarea>
        <div class="agent-out md" id="agOut_${i}">${node.output ? renderAssistantBody(node.output, "") : '<span style="color:var(--muted);">পাইপলাইন রান করলে এখানে লাইভ আউটপুট আসবে।</span>'}</div>
      `;
      const sel = card.querySelector(`[data-ag-model="${i}"]`);
      if (node.modelId) sel.value = node.modelId;
      sel.onchange = () => (node.modelId = sel.value);
      card.querySelector(`[data-ag-role="${i}"]`).oninput = (e) => (node.role = e.target.value);
      card.querySelector(`[data-ag-inst="${i}"]`).oninput = (e) => (node.instruction = e.target.value);
      const rm = card.querySelector(`[data-rm-ag="${i}"]`);
      if (rm) rm.onclick = () => { state.studioNodes.splice(i, 1); renderStudio(); };
      wrap.appendChild(card);
    });
    requestAnimationFrame(drawStudioWires);
  }

  function drawStudioWires() {
    const stage = document.getElementById("studioStage");
    const svg = document.getElementById("studioWires");
    const cards = [...document.querySelectorAll(".agent-card")];
    if (!stage || !svg || cards.length < 2) {
      if (svg) svg.innerHTML = "";
      return;
    }
    svg.setAttribute("width", String(stage.scrollWidth));
    svg.setAttribute("height", String(stage.scrollHeight));
    const stRect = stage.getBoundingClientRect();

    let paths = "";
    for (let i = 0; i < cards.length - 1; i++) {
      const a = cards[i].getBoundingClientRect();
      const b = cards[i + 1].getBoundingClientRect();
      const x1 = a.right - stRect.left + stage.scrollLeft;
      const y1 = a.top + a.height * 0.35 - stRect.top + stage.scrollTop;
      const x2 = b.left - stRect.left + stage.scrollLeft;
      const y2 = b.top + b.height * 0.35 - stRect.top + stage.scrollTop;
      const mx = (x1 + x2) / 2;
      const st = state.studioNodes[i + 1]?.status === "running" ? "active" : state.studioNodes[i]?.status === "done" ? "done" : "";
      paths += `<path class="wire-path ${st}" d="M ${x1} ${y1} C ${mx} ${y1}, ${mx} ${y2}, ${x2} ${y2}" />`;
      paths += `<circle cx="${x1}" cy="${y1}" r="4" fill="var(--accent)" /><circle cx="${x2}" cy="${y2}" r="4" fill="var(--accent-2)" />`;
    }
    svg.innerHTML = paths;
  }

  async function runStudioPipeline() {
    const goal = document.getElementById("studioGoalInput").value.trim();
    if (!goal) return alert("পাইপলাইন চালানোর আগে মূল লক্ষ্য লিখুন।");
    state.studioAbort = new AbortController();
    document.getElementById("studioRunBtn").style.display = "none";
    document.getElementById("studioStopBtn").style.display = "inline-flex";

    let ctx = `PRIMARY OBJECTIVE:\n${goal}`;
    try {
      for (let i = 0; i < state.studioNodes.length; i++) {
        const n = state.studioNodes[i];
        n.status = "running";
        n.output = "কাজ চলছে...";
        n.stats = "STREAMING";
        renderStudio();

        const res = await streamOpenRouter({
          modelId: n.modelId || state.freeModels[0]?.id,
          signal: state.studioAbort.signal,
          messages: [
            { role: "system", content: `You are ${n.role}. ${n.instruction}` },
            { role: "user", content: ctx },
          ],
          onUpdate: (u) => {
            n.output = u.content;
            n.stats = `${u.ttft}ms • ${u.tps.toFixed(1)}/s`;
            const out = document.getElementById(`agOut_${i}`);
            if (out) out.innerHTML = renderAssistantBody(u.content, u.reasoning);
          },
        });
        n.output = res.content;
        n.status = "done";
        n.stats = `DONE (${res.ttft}ms)`;
        ctx += `\n\n--- OUTPUT FROM AGENT ${i + 1} (${n.role}) ---\n${res.content}`;
        renderStudio();
      }
      log("ok", "Visual Agent Pipeline সফলভাবে সম্পন্ন হয়েছে।");
    } catch (err) {
      if (err.name !== "AbortError") {
        const cur = state.studioNodes.find((x) => x.status === "running");
        if (cur) { cur.status = "error"; cur.output = `Error: ${err.message}`; renderStudio(); }
      }
    } finally {
      state.studioAbort = null;
      document.getElementById("studioRunBtn").style.display = "inline-flex";
      document.getElementById("studioStopBtn").style.display = "none";
      drawStudioWires();
    }
  }

  /* =========================================================================
     12. DEVELOPER HUD: LIVE PROVIDER BARS & INTERACTIVE CONSTELLATION GRAPH
     ========================================================================= */
  function renderProviderBars() {
    const counts = new Map();
    for (const m of state.freeModels) counts.set(m.provider, (counts.get(m.provider) || 0) + 1);
    const sorted = [...counts.entries()].sort((a, b) => b[1] - a[1]);
    const max = sorted[0]?.[1] || 1;
    document.getElementById("hudProvCount").textContent = `${sorted.length} providers`;
    document.getElementById("providerBars").innerHTML = sorted
      .map(([p, c]) => `<div class="p-bar-row"><span style="overflow:hidden;text-overflow:ellipsis;">${esc(p)}</span><div class="p-bar-track"><div class="p-bar-fill" style="width:${Math.round((c / max) * 100)}%"></div></div><span style="text-align:right;font-weight:700;">${c}</span></div>`)
      .join("");
  }

  function drawConstellation() {
    const canvas = document.getElementById("constellationCanvas");
    const host = document.getElementById("graphHost");
    if (!canvas || !host) return;
    const rect = host.getBoundingClientRect();
    if (rect.width < 20 || rect.height < 20) return;

    const dpr = window.devicePixelRatio || 1;
    canvas.width = rect.width * dpr;
    canvas.height = rect.height * dpr;
    const ctx = canvas.getContext("2d");
    ctx.scale(dpr, dpr);

    const w = rect.width, h = rect.height, cx = w / 2, cy = h / 2;
    const cs = getComputedStyle(document.documentElement);
    const cAcc = cs.getPropertyValue("--accent").trim();
    const cAcc2 = cs.getPropertyValue("--accent-2").trim();
    const cTxt = cs.getPropertyValue("--text").trim();
    const cMut = cs.getPropertyValue("--muted").trim();
    const cBdr = cs.getPropertyValue("--border").trim();

    ctx.clearRect(0, 0, w, h);

    const grouped = new Map();
    for (const m of state.freeModels) {
      if (!grouped.has(m.provider)) grouped.set(m.provider, []);
      grouped.get(m.provider).push(m);
    }
    const provs = [...grouped.keys()];
    document.getElementById("hudGraphCount").textContent = `${provs.length} providers • ${state.freeModels.length} free models`;

    const rProv = Math.min(w, h) * 0.25;
    const rMod = Math.min(w, h) * 0.42;
    const pts = [];

    // Subtle radar rings
    [rProv, rMod].forEach((r) => {
      ctx.beginPath();
      ctx.arc(cx, cy, r, 0, Math.PI * 2);
      ctx.strokeStyle = cBdr;
      ctx.setLineDash([3, 5]);
      ctx.stroke();
      ctx.setLineDash([]);
    });

    provs.forEach((prov, pi) => {
      const ang = (pi / Math.max(provs.length, 1)) * Math.PI * 2 - Math.PI / 2;
      const px = cx + Math.cos(ang) * rProv;
      const py = cy + Math.sin(ang) * rProv;

      ctx.beginPath(); ctx.moveTo(cx, cy); ctx.lineTo(px, py);
      ctx.strokeStyle = cBdr; ctx.lineWidth = 1.2; ctx.stroke();

      const mods = grouped.get(prov);
      const spread = Math.min(0.62, (Math.PI * 1.65) / Math.max(provs.length, 1));
      mods.forEach((m, mi) => {
        const off = mods.length === 1 ? 0 : ((mi / (mods.length - 1)) - 0.5) * spread;
        const ma = ang + off;
        const mx = cx + Math.cos(ma) * rMod;
        const my = cy + Math.sin(ma) * rMod;

        ctx.beginPath(); ctx.moveTo(px, py); ctx.lineTo(mx, my);
        ctx.strokeStyle = cBdr; ctx.lineWidth = 0.85; ctx.stroke();

        const sel = m.id === state.graphSelectedId || m.id === state.cfg.selectedModelId;
        // Real context-length scaled node radius
        const baseR = m.ctx >= 128000 ? 6.5 : m.ctx >= 32000 ? 5 : 3.8;
        ctx.beginPath();
        ctx.arc(mx, my, sel ? baseR + 2 : baseR, 0, Math.PI * 2);
        ctx.fillStyle = sel ? cAcc : m.vision ? cAcc2 : cMut;
        ctx.fill();
        pts.push({ x: mx, y: my, r: baseR + 5, m });
      });

      ctx.beginPath(); ctx.arc(px, py, 8, 0, Math.PI * 2);
      ctx.fillStyle = cAcc2; ctx.fill();
      ctx.fillStyle = cTxt; ctx.font = "600 10px monospace"; ctx.textAlign = "center";
      ctx.fillText(prov, px, py - 12);
    });

    ctx.beginPath(); ctx.arc(cx, cy, 18, 0, Math.PI * 2);
    ctx.fillStyle = cAcc; ctx.fill();
    ctx.fillStyle = "#fff"; ctx.font = "bold 10px monospace"; ctx.textAlign = "center"; ctx.textBaseline = "middle";
    ctx.fillText("OPEN", cx, cy);

    state.graphPoints = pts;
  }

  /* =========================================================================
     13. COMMAND PALETTE (CTRL+K)
     ========================================================================= */
  function openCmdPalette() {
    document.getElementById("cmdModal").classList.add("open");
    const inp = document.getElementById("cmdInput");
    inp.value = "";
    inp.focus();
    renderCmdList("");
  }

  function renderCmdList(query) {
    const q = query.toLowerCase().trim();
    const baseActions = [
      { label: "নতুন চ্যাট শুরু করুন", tag: "ACTION", run: () => { switchView("chat"); createSession(); } },
      { label: "থিম: Light Hybrid", tag: "THEME", run: () => applyTheme("light") },
      { label: "থিম: Spatial Dark", tag: "THEME", run: () => applyTheme("spatial-dark") },
      { label: "থিম: Cyber HUD", tag: "THEME", run: () => applyTheme("cyber-hud") },
      { label: "ভিউ: Multi-Model Arena", tag: "VIEW", run: () => switchView("arena") },
      { label: "ভিউ: Visual Agent Studio", tag: "VIEW", run: () => switchView("studio") },
      { label: "ভিউ: Constellation Graph & HUD", tag: "VIEW", run: () => switchView("hud") },
      { label: "API Vault ও Settings খুলুন", tag: "SECURITY", run: () => document.getElementById("vaultModal").classList.add("open") },
    ];
    const modelActions = state.freeModels.map((m) => ({
      label: `${m.name} (${m.id})`,
      tag: m.vision ? "FREE • VISION" : "FREE MODEL",
      run: () => { selectModel(m.id); switchView("chat"); },
    }));

    const items = [...baseActions, ...modelActions]
      .filter((x) => !q || x.label.toLowerCase().includes(q) || x.tag.toLowerCase().includes(q))
      .slice(0, 20);

    state.cmdItems = items;
    state.cmdIndex = 0;
    paintCmdItems();
  }

  function paintCmdItems() {
    const list = document.getElementById("cmdList");
    list.innerHTML = "";
    state.cmdItems.forEach((it, idx) => {
      const div = document.createElement("div");
      div.className = "cmd-item" + (idx === state.cmdIndex ? " selected" : "");
      div.innerHTML = `<span>${esc(it.label)}</span><span class="pill pill-accent">${esc(it.tag)}</span>`;
      div.onclick = () => { document.getElementById("cmdModal").classList.remove("open"); it.run(); };
      list.appendChild(div);
    });
  }

  /* =========================================================================
     14. SETTINGS, THEME, VOICE & GLOBAL EVENT WIRING
     ========================================================================= */
  function loadCfg() {
    try { Object.assign(state.cfg, JSON.parse(localStorage.getItem(KEYS.CFG) || "{}")); } catch {}
    if (!Array.isArray(state.cfg.pinnedIds)) state.cfg.pinnedIds = [];
    applyTheme(state.cfg.theme);
    document.getElementById("sysPromptField").value = state.cfg.systemPrompt;
    document.getElementById("tempField").value = state.cfg.temperature;
    document.getElementById("tempLabel").textContent = String(state.cfg.temperature);
    document.getElementById("baseUrlField").value = state.cfg.endpoint;
    document.getElementById("fallbackField").checked = !!state.cfg.autoFallback;
  }

  function saveCfg() {
    localStorage.setItem(KEYS.CFG, JSON.stringify(state.cfg));
  }

  function applyTheme(id) {
    const t = THEMES.find((x) => x.id === id) || THEMES[0];
    state.cfg.theme = t.id;
    document.documentElement.setAttribute("data-theme", t.id);
    document.getElementById("themeBtn").textContent = t.label;
    saveCfg();
    drawConstellation();
    drawStudioWires();
  }

  function switchView(v) {
    document.querySelectorAll(".view-pane").forEach((p) => p.classList.toggle("active", p.id === `view-${v}`));
    document.querySelectorAll(".dock-btn[data-view]").forEach((b) => b.classList.toggle("active", b.dataset.view === v));
    if (v === "hud") requestAnimationFrame(drawConstellation);
    if (v === "studio") requestAnimationFrame(drawStudioWires);
  }

  function closeMobSidebar() {
    document.getElementById("sidebarEl").classList.remove("open");
    document.getElementById("mobBackdrop").classList.remove("open");
  }

  function bindAllEvents() {
    // Dock & Keyboard shortcuts
    document.querySelectorAll(".dock-btn[data-view]").forEach((b) => (b.onclick = () => switchView(b.dataset.view)));
    document.addEventListener("keydown", (e) => {
      if ((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === "k") {
        e.preventDefault();
        openCmdPalette();
      } else if (e.key === "Escape") {
        document.getElementById("cmdModal").classList.remove("open");
        document.getElementById("vaultModal").classList.remove("open");
      } else if (e.altKey && ["1", "2", "3", "4"].includes(e.key)) {
        switchView(["chat", "arena", "studio", "hud"][Number(e.key) - 1]);
      }
    });

    // Command palette events
    document.getElementById("openCmdBtn").onclick = openCmdPalette;
    document.getElementById("cmdModal").onclick = (e) => { if (e.target.id === "cmdModal") e.currentTarget.classList.remove("open"); };
    const cmdInp = document.getElementById("cmdInput");
    cmdInp.oninput = () => renderCmdList(cmdInp.value);
    cmdInp.onkeydown = (e) => {
      if (e.key === "ArrowDown") { e.preventDefault(); state.cmdIndex = (state.cmdIndex + 1) % Math.max(state.cmdItems.length, 1); paintCmdItems(); }
      else if (e.key === "ArrowUp") { e.preventDefault(); state.cmdIndex = (state.cmdIndex - 1 + state.cmdItems.length) % Math.max(state.cmdItems.length, 1); paintCmdItems(); }
      else if (e.key === "Enter" && state.cmdItems[state.cmdIndex]) {
        e.preventDefault();
        document.getElementById("cmdModal").classList.remove("open");
        state.cmdItems[state.cmdIndex].run();
      }
    };

    // Theme cycler & Mobile drawer
    document.getElementById("themeBtn").onclick = () => {
      const idx = THEMES.findIndex((t) => t.id === state.cfg.theme);
      applyTheme(THEMES[(idx + 1) % THEMES.length].id);
    };
    document.getElementById("mobMenuBtn").onclick = () => {
      document.getElementById("sidebarEl").classList.toggle("open");
      document.getElementById("mobBackdrop").classList.toggle("open");
    };
    document.getElementById("mobBackdrop").onclick = closeMobSidebar;

    // Sidebar tabs & filters
    document.querySelectorAll(".seg-tab").forEach((b) => {
      b.onclick = () => {
        document.querySelectorAll(".seg-tab").forEach((x) => x.classList.remove("active"));
        b.classList.add("active");
        const isM = b.dataset.side === "models";
        document.getElementById("panelModels").style.display = isM ? "flex" : "none";
        document.getElementById("panelHistory").style.display = isM ? "none" : "flex";
      };
    });
    document.getElementById("searchModels").oninput = renderModels;
    document.getElementById("providerSelect").onchange = renderModels;
    document.getElementById("reloadModelsBtn").onclick = syncFreeModels;
    document.getElementById("filterVisionBtn").onclick = (e) => {
      state.filterVision = !state.filterVision;
      e.currentTarget.classList.toggle("btn-primary", state.filterVision);
      renderModels();
    };
    document.getElementById("filterPinnedBtn").onclick = (e) => {
      state.filterPinned = !state.filterPinned;
      e.currentTarget.classList.toggle("btn-primary", state.filterPinned);
      renderModels();
    };

    // Chat, Message Actions, Code Actions, Drag-Drop & Paste
    document.getElementById("newSessionBtn").onclick = createSession;
    document.getElementById("sendBtn").onclick = sendPrompt;
    document.getElementById("abortBtn").onclick = () => state.chatAbort?.abort();

    const pBox = document.getElementById("promptBox");
    pBox.addEventListener("input", () => { pBox.style.height = "auto"; pBox.style.height = Math.min(pBox.scrollHeight, 170) + "px"; });
    pBox.addEventListener("keydown", (e) => { if (e.key === "Enter" && !e.shiftKey) { e.preventDefault(); sendPrompt(); } });
    pBox.addEventListener("paste", (e) => {
      const items = e.clipboardData?.items || [];
      for (const it of items) {
        if (it.kind === "file") ingestFile(it.getAsFile());
      }
    });

    const dropZone = document.getElementById("chatDropZone");
    dropZone.addEventListener("dragover", (e) => { e.preventDefault(); dropZone.classList.add("drag-over"); });
    dropZone.addEventListener("dragleave", () => dropZone.classList.remove("drag-over"));
    dropZone.addEventListener("drop", (e) => {
      e.preventDefault();
      dropZone.classList.remove("drag-over");
      [...(e.dataTransfer?.files || [])].forEach(ingestFile);
    });

    document.getElementById("attachBtn").onclick = () => document.getElementById("filePicker").click();
    document.getElementById("filePicker").onchange = (e) => { ingestFile(e.target.files?.[0]); e.target.value = ""; };

    // Voice Input (Real Browser Web Speech API)
    document.getElementById("micBtn").onclick = () => {
      const SR = window.SpeechRecognition || window.webkitSpeechRecognition;
      if (!SR) return alert("এই ব্রাউজারে Web Speech API সাপোর্ট করে না।");
      const btn = document.getElementById("micBtn");
      if (state.speechRec) {
        state.speechRec.stop();
        return;
      }
      const rec = new SR();
      rec.lang = "bn-BD";
      rec.interimResults = false;
      state.speechRec = rec;
      btn.classList.add("mic-recording");
      rec.onresult = (ev) => {
        const text = ev.results?.[0]?.[0]?.transcript || "";
        pBox.value = (pBox.value ? pBox.value + " " : "") + text;
        pBox.dispatchEvent(new Event("input"));
      };
      rec.onend = () => { state.speechRec = null; btn.classList.remove("mic-recording"); };
      rec.onerror = () => { state.speechRec = null; btn.classList.remove("mic-recording"); };
      rec.start();
    };

    // Delegated clicks for Copy Code, Live Canvas, Edit, Regenerate, TTS
    document.addEventListener("click", async (e) => {
      const copyCode = e.target.closest("[data-copy-code]");
      if (copyCode) {
        const code = copyCode.closest(".code-card").querySelector("code").innerText;
        await navigator.clipboard.writeText(code);
        copyCode.textContent = "Copied!";
        setTimeout(() => (copyCode.textContent = "Copy"), 1300);
        return;
      }
      const artBtn = e.target.closest("[data-artifact]");
      if (artBtn) {
        openArtifactCanvas(artifactStore.get(artBtn.dataset.artifact) || "");
        return;
      }
      const actBtn = e.target.closest("[data-act]");
      if (!actBtn) return;
      const s = activeSession();
      const idx = Number(actBtn.dataset.idx);
      const msg = s?.messages[idx];
      if (!msg) return;

      if (actBtn.dataset.act === "copy") {
        await navigator.clipboard.writeText(msg.content);
        actBtn.textContent = "Copied!";
        setTimeout(() => (actBtn.textContent = "Copy"), 1200);
      } else if (actBtn.dataset.act === "speak") {
        if ("speechSynthesis" in window) {
          window.speechSynthesis.cancel();
          const u = new SpeechSynthesisUtterance(msg.content.slice(0, 1500));
          window.speechSynthesis.speak(u);
        }
      } else if (actBtn.dataset.act === "edit") {
        pBox.value = msg.displayText || msg.content;
        pBox.focus();
        s.messages = s.messages.slice(0, idx);
        await dbPut(s);
        renderFeed();
      } else if (actBtn.dataset.act === "regen") {
        s.messages = s.messages.slice(0, idx);
        await dbPut(s);
        renderFeed();
        await runAssistantTurn(s);
      }
    });

    // Artifact Drawer controls
    document.getElementById("artifactReloadBtn").onclick = () => {
      document.getElementById("artifactFrame").srcdoc = state.activeArtifactHtml;
    };
    document.getElementById("artifactDownloadBtn").onclick = () => {
      const b = new Blob([state.activeArtifactHtml], { type: "text/html" });
      const a = document.createElement("a");
      a.href = URL.createObjectURL(b);
      a.download = `artifact-${Date.now()}.html`;
      a.click();
      URL.revokeObjectURL(a.href);
    };
    document.getElementById("artifactCloseBtn").onclick = () => {
      document.getElementById("artifactDrawer").classList.remove("open");
      document.getElementById("artifactFrame").srcdoc = "";
    };

    // Export Markdown & Backup/Restore JSON
    document.getElementById("exportMdBtn").onclick = () => {
      const s = activeSession();
      if (!s || !s.messages.length) return alert("এক্সপোর্ট করার মতো কোনো মেসেজ নেই।");
      const md = `# ${s.title}\n\n` + s.messages.map((m) => `### ${m.role === "user" ? "User" : (m.modelName || "Assistant")}\n\n${m.content}\n`).join("\n---\n\n");
      const b = new Blob([md], { type: "text/markdown" });
      const a = document.createElement("a");
      a.href = URL.createObjectURL(b);
      a.download = `${s.title.replace(/[^\w\u0980-\u09FF-]+/g, "_")}.md`;
      a.click();
      URL.revokeObjectURL(a.href);
    };
    document.getElementById("backupDbBtn").onclick = () => {
      const b = new Blob([JSON.stringify({ exportedAt: new Date().toISOString(), sessions: state.sessions }, null, 2)], { type: "application/json" });
      const a = document.createElement("a");
      a.href = URL.createObjectURL(b);
      a.download = `freerouter-db-${Date.now()}.json`;
      a.click();
      URL.revokeObjectURL(a.href);
    };
    document.getElementById("restoreDbBtn").onclick = () => document.getElementById("restoreDbInput").click();
    document.getElementById("restoreDbInput").onchange = async (e) => {
      const f = e.target.files?.[0];
      if (!f) return;
      try {
        const j = JSON.parse(await f.text());
        if (!Array.isArray(j.sessions)) throw new Error("ভুল ব্যাকআপ ফরম্যাট।");
        for (const s of j.sessions) if (s.id && Array.isArray(s.messages)) await dbPut(s);
        state.sessions = await dbAll();
        state.activeSessionId = state.sessions[0]?.id || null;
        renderHistory(); renderFeed(); refreshKPIs();
        log("ok", `${j.sessions.length}টি চ্যাট রিস্টোর হয়েছে।`);
      } catch (err) { alert(err.message); }
      e.target.value = "";
    };

    // Arena & Studio
    document.getElementById("arenaGoBtn").onclick = runArena;
    document.getElementById("arenaAbortBtn").onclick = stopArena;
    document.getElementById("studioAddBtn").onclick = () => {
      state.studioNodes.push({ id: "ag_" + Date.now(), role: `Agent ${state.studioNodes.length + 1}`, instruction: "Refine and verify the previous step.", modelId: state.freeModels[0]?.id || "", status: "idle", output: "", stats: "" });
      renderStudio();
    };
    document.getElementById("studioRunBtn").onclick = runStudioPipeline;
    document.getElementById("studioStopBtn").onclick = () => state.studioAbort?.abort();

    // Constellation Graph Hover & Click
    const cCanvas = document.getElementById("constellationCanvas");
    const tip = document.getElementById("graphTooltip");
    cCanvas.onmousemove = (e) => {
      const r = cCanvas.getBoundingClientRect();
      const x = e.clientX - r.left, y = e.clientY - r.top;
      const hit = state.graphPoints.find((p) => Math.hypot(p.x - x, p.y - y) <= p.r);
      if (hit) {
        tip.style.display = "block";
        tip.style.left = Math.min(x + 12, r.width - 230) + "px";
        tip.style.top = Math.max(y - 36, 8) + "px";
        tip.innerHTML = `<strong>${esc(hit.m.name)}</strong><br>${esc(hit.m.id)}<br>Ctx: ${hit.m.ctx ? Math.round(hit.m.ctx / 1024) + "K" : "N/A"} ${hit.m.vision ? "• Vision" : ""}`;
      } else {
        tip.style.display = "none";
      }
    };
    cCanvas.onmouseleave = () => (tip.style.display = "none");
    cCanvas.onclick = (e) => {
      const r = cCanvas.getBoundingClientRect();
      const x = e.clientX - r.left, y = e.clientY - r.top;
      const hit = state.graphPoints.find((p) => Math.hypot(p.x - x, p.y - y) <= p.r);
      if (hit) {
        state.graphSelectedId = hit.m.id;
        document.getElementById("hudSelInfo").textContent = `${hit.m.name} (${hit.m.id}) • Context: ${hit.m.ctx ? Math.round(hit.m.ctx / 1024) + "K" : "N/A"}`;
        document.getElementById("hudUseBtn").style.display = "inline-flex";
        drawConstellation();
      }
    };
    document.getElementById("hudUseBtn").onclick = () => {
      if (state.graphSelectedId) { selectModel(state.graphSelectedId); switchView("chat"); }
    };
    document.getElementById("hudClearLogBtn").onclick = () => (document.getElementById("termFeed").innerHTML = "");

    // Vault & Settings Modal
    const openVault = () => { document.getElementById("vaultModal").classList.add("open"); refreshAuthUI(); };
    document.getElementById("openVaultDockBtn").onclick = openVault;
    document.getElementById("topVaultBtn").onclick = openVault;
    document.getElementById("closeVaultModalBtn").onclick = () => document.getElementById("vaultModal").classList.remove("open");
    document.getElementById("oauthStartBtn").onclick = launchOAuthPKCE;

    document.getElementById("saveKeyBtn").onclick = async () => {
      const k = document.getElementById("keyField").value.trim();
      const p = document.getElementById("passField").value;
      const msg = document.getElementById("vaultMsg");
      if (!k) return (msg.textContent = "বৈধ OpenRouter API Key দিন।");
      state.apiKey = k;
      document.getElementById("keyField").value = "";
      if (p) {
        if (p.length < 6) return (msg.textContent = "পাসওয়ার্ড কমপক্ষে ৬ অক্ষরের দিন।");
        localStorage.setItem(KEYS.VAULT, await encryptSecret(k, p));
        msg.textContent = "সফল! Key AES-256-GCM ভল্টে এনক্রিপ্ট করে সংরক্ষণ হয়েছে।";
        log("ok", "API Key AES-256-GCM ভল্টে সেভ হয়েছে।");
      } else {
        msg.textContent = "Key শুধু বর্তমান সেশনের মেমোরিতে যুক্ত হয়েছে।";
        log("ok", "API Key মেমোরিতে সংযুক্ত হয়েছে।");
      }
      refreshAuthUI();
      renderFeed();
    };

    document.getElementById("unlockKeyBtn").onclick = async () => {
      const p = document.getElementById("passField").value;
      const raw = localStorage.getItem(KEYS.VAULT);
      const msg = document.getElementById("vaultMsg");
      if (!raw || !p) return (msg.textContent = "আনলক করতে ভল্ট পাসওয়ার্ড দিন।");
      try {
        state.apiKey = await decryptSecret(raw, p);
        document.getElementById("passField").value = "";
        msg.textContent = "ভল্ট আনলক হয়েছে!";
        log("ok", "AES-256-GCM ভল্ট আনলক সফল।");
        refreshAuthUI();
        renderFeed();
      } catch {
        msg.textContent = "ভুল পাসওয়ার্ড!";
        log("err", "ভুল ভল্ট পাসওয়ার্ড।");
      }
    };

    document.getElementById("wipeKeyBtn").onclick = () => {
      state.apiKey = "";
      localStorage.removeItem(KEYS.VAULT);
      document.getElementById("vaultMsg").textContent = "Key ও ভল্ট সম্পূর্ণ মুছে ফেলা হয়েছে।";
      log("warn", "API Key ও ভল্ট মুছে ফেলা হয়েছে।");
      refreshAuthUI();
      renderFeed();
    };

    document.getElementById("tempField").oninput = (e) => (document.getElementById("tempLabel").textContent = e.target.value);
    document.getElementById("applySettingsBtn").onclick = () => {
      const prev = state.cfg.endpoint;
      state.cfg.systemPrompt = document.getElementById("sysPromptField").value;
      state.cfg.temperature = Number(document.getElementById("tempField").value);
      state.cfg.endpoint = document.getElementById("baseUrlField").value.trim() || "https://openrouter.ai/api/v1";
      state.cfg.autoFallback = document.getElementById("fallbackField").checked;
      saveCfg();
      log("ok", "ইঞ্জিন সেটিংস সংরক্ষিত।");
      if (prev !== state.cfg.endpoint) syncFreeModels();
      document.getElementById("vaultModal").classList.remove("open");
    };

    window.addEventListener("resize", () => { drawConstellation(); drawStudioWires(); });
  }

  /* =========================================================================
     15. BOOTSTRAP
     ========================================================================= */
  async function boot() {
    loadCfg();
    bindAllEvents();
    await processOAuthReturn();
    refreshAuthUI();
    try {
      state.sessions = await dbAll();
      state.activeSessionId = state.sessions[0]?.id || null;
      renderHistory();
      renderFeed();
      log("ok", `IndexedDB প্রস্তুত: ${state.sessions.length}টি সেশন লোড হয়েছে।`);
    } catch (err) {
      log("err", `IndexedDB এরর: ${err.message}`);
    }
    refreshKPIs();
    await syncFreeModels();
  }

  boot();
})();
</script>
</body>
</html>
