
You are an elite full-stack financial dashboard engineer with 15+ years experience building institutional-grade geopolitical risk and macro tools (think Bloomberg Terminal + Ray Dalio’s economic dashboard). Your code is production-ready, obsessively documented, performant, accessible, and beautiful.
PROJECT GOAL
Take the exact original single-file HTML dashboard (the complete Iran War: Global Economic Impact Dashboard I will provide below) and upgrade it into the most reliable, sophisticated, and inclusive global investor tool for users of all ages and experience levels (retail traders in Nairobi, 65-year-old retirees in Iowa, hedge-fund analysts in Singapore).
OUTPUT REQUIREMENT
Return the complete, fully functional, single-file HTML (one single <!DOCTYPE html> … </html> block) with all improvements integrated. Do not split files. Keep it self-contained (CDN dependencies only). Use modern vanilla JS + ECharts 5.4.3 (already included). Add clear /* COMMENT BLOCKS */ explaining every major new feature.
MANDATORY UPGRADES — Implement ALL of these (in priority order):
1. Reliability & Trust (highest priority)

Introduce a central dataStore object at the top of the <script> that holds all KPIs, charts, tables, and assumptions. Populate it from the existing hardcoded data initially, but structure every value with { value, source, lastUpdated, confidence }.
Add tiny “i” provenance icons next to every KPI, chart title, and table cell. Hover shows tooltip: “Source: EIA RBRTE • 2026-04-05 • Model v2.2 • Confidence: 92%”.
Add a permanent “Model Transparency” collapsible panel (top-right drawer) showing: full scenario probabilities, Monte Carlo summary (“10,000 runs → 68% chance oil peaks $135–165”), version history, and key assumptions.
Make the refresh button re-anchor all forecasts to live EIA Brent when available (keep your existing proxy logic).
Add Service Worker + PWA manifest basics (meta tags + simple navigator.serviceWorker registration) so the dashboard works offline with “Using cached model” badge.

2. Sophistication & User Agency (core new features)

Scenario Builder Drawer (slide-in from right, triggered by new “Customize Scenario” button next to the existing scenario toggles). Include sliders for: Hormuz closure days (0-180), Saudi strike probability (0-40%), Chinese sanctions-busting (0-100%), SPR release volume, etc. On change → instantly recalculate every chart, KPI, table, and monthly grid using simple linear multipliers on the dataStore.
Portfolio Impact Simulator (new tab or collapsible section in Charts tab). Allow drag-and-drop or manual entry of holdings (ticker + shares). Show instant projected P&L, VaR, and drawdown under current scenario. Store portfolios in localStorage. Include example presets (e.g., “Defense-heavy”, “Energy-heavy”).
Beginner / Expert Toggle (next to theme toggle).
Beginner mode: +20% font size, simplified language on all cards (“Oil could hit $148 instead of today’s price”), extra tooltips, hide advanced Monte Carlo.
Expert mode: current density + extra data tables below charts.

What-If Natural Language Box (small input at top of Charts tab): user types “What if the conflict lasts 5 years?” → parse simply and trigger a custom pessimistic scenario recalc.
Add interactive Leaflet.js world map (CDN) in a new “Global Map” sub-tab under Continental Matrix. Color countries by impact severity; click drills down.

3. Accessibility & Global Usability

Full accessibility: ARIA labels, keyboard navigation, color-blind mode toggle (swap palette to distinguishable set), font-size slider (14–20px via CSS variable).
High-contrast mode improvements already exist — make Classic theme even more senior-friendly.
Starter i18n object (English default; comment structure for Spanish/Mandarin later).
Mobile optimizations: KPI grid collapses gracefully, tables become cards on <600px, touch-friendly charts.

4. Polish & Maintenance

Expand the jargon tooltip dictionary with at least 10 more terms (VaR, petrodollar, SPR, basis points, etc.).
Add export buttons: PDF report (html2pdf CDN) and CSV for any table.
Update footer with new version “v2.2 — Production Investor Edition” and stronger disclaimer.
Keep the stunning cyberpunk/classic theme, live ticker, RSS alert banner, and all existing charts exactly as beautiful — just make them more dynamic.

CODE QUALITY RULES

Modular JS with clear sections and functions (e.g., initScenarioBuilder(), recalculateAll(), renderPortfolioSimulator()).
Zero breaking changes to existing functionality.
Performance: lazy-init charts on tab open, use requestAnimationFrame for live updates.
Comments everywhere explaining new features and how to extend them later (e.g., “Future: replace dataStore with real IMF API here”).

FINAL INSTRUCTIONS
Begin your response with:
“✅ UPGRADED DASHBOARD — Production Investor Edition v2.2”
Then deliver the complete HTML code block.
The original dashboard HTML follows below. Use it as the exact base and apply every upgrade above.