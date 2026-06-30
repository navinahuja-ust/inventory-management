---
name: redesign-ui
description: Redesign a Vue 3 application's top navigation bar into a modern SaaS-style vertical sidebar layout with consistent spacing and polished styling.
---

# UI Redesign — Vertical Sidebar

This skill converts any top-nav-bar layout in a Vue 3 app into a modern SaaS-style interface: vertical sidebar on the left, sticky filter bar at the top of the content area, and a clean content pane on the right.

## Process

1. **Audit** — read `App.vue` (nav items, components used, events) and `main.js` (routes)
2. **Delegate** — pass the full redesign brief below to the **vue-expert** agent
3. **Verify** — confirm the result renders correctly in the browser

**MANDATORY:** All changes to `.vue` files MUST be delegated to the vue-expert subagent. Do not edit `.vue` files directly from the main agent.

---

## Target Layout

```
┌──────────────────────────────────────────────────────┐
│ Sidebar (240px, fixed)  │  Content area (flex: 1)    │
│ ─────────────────────── │ ─────────────────────────  │
│  [Brand / Logo]         │  [FilterBar — sticky]      │
│                         │  ─────────────────────     │
│  [Nav Item — active]    │  [router-view — scrolls]   │
│  [Nav Item]             │                            │
│  [Nav Item]             │                            │
│  [Nav Item]             │                            │
│  [Nav Item]             │                            │
│  [Nav Item]             │                            │
│  [Nav Item]             │                            │
│                         │                            │
│  ── (spacer) ──         │                            │
│  [LanguageSwitcher]     │                            │
│  [ProfileMenu]          │                            │
└──────────────────────────────────────────────────────┘
```

---

## Design Tokens

Apply these exact values. Do not invent new colors.

| Token | Value | Usage |
|---|---|---|
| `--sidebar-bg` | `#0f172a` | Sidebar background |
| `--sidebar-width` | `240px` | Fixed sidebar width |
| `--sidebar-border` | `rgba(255,255,255,0.07)` | Sidebar right border |
| `--nav-item-color` | `rgba(255,255,255,0.65)` | Inactive nav label |
| `--nav-item-hover-bg` | `rgba(255,255,255,0.07)` | Nav item hover state |
| `--nav-item-active-bg` | `rgba(37,99,235,0.25)` | Active nav background |
| `--nav-item-active-color` | `#ffffff` | Active nav label |
| `--nav-item-active-border` | `#2563eb` | Active left-border accent |
| `--content-bg` | `#f1f5f9` | Main content background |
| `--filterbar-bg` | `#ffffff` | FilterBar background |
| `--filterbar-border` | `#e2e8f0` | FilterBar bottom border |

---

## App.vue — New Structure

Replace the existing `<header class="top-nav">` block and layout with this pattern:

```html
<template>
  <div class="app-shell">

    <!-- Sidebar -->
    <aside class="sidebar">
      <div class="sidebar-brand">
        <span class="brand-name">{{ t('nav.companyName') }}</span>
        <span class="brand-sub">{{ t('nav.subtitle') }}</span>
      </div>

      <nav class="sidebar-nav">
        <!-- One <router-link> per route -->
        <router-link to="/" class="nav-item" :class="{ active: $route.path === '/' }">
          <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round">
            <!-- Dashboard icon: 4 squares grid -->
            <rect x="3" y="3" width="7" height="7" rx="1"/><rect x="14" y="3" width="7" height="7" rx="1"/>
            <rect x="3" y="14" width="7" height="7" rx="1"/><rect x="14" y="14" width="7" height="7" rx="1"/>
          </svg>
          <span class="nav-label">{{ t('nav.overview') }}</span>
        </router-link>

        <router-link to="/inventory" class="nav-item" :class="{ active: $route.path === '/inventory' }">
          <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round">
            <!-- Box/package icon -->
            <path d="M21 8V16a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8"/>
            <path d="M3 8l9-5 9 5"/>
            <path d="M12 3v18"/>
          </svg>
          <span class="nav-label">{{ t('nav.inventory') }}</span>
        </router-link>

        <router-link to="/orders" class="nav-item" :class="{ active: $route.path === '/orders' }">
          <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round">
            <!-- List/clipboard icon -->
            <path d="M9 5H7a2 2 0 0 0-2 2v12a2 2 0 0 0 2 2h10a2 2 0 0 0 2-2V7a2 2 0 0 0-2-2h-2"/>
            <rect x="9" y="3" width="6" height="4" rx="1"/>
            <line x1="9" y1="12" x2="15" y2="12"/>
            <line x1="9" y1="16" x2="13" y2="16"/>
          </svg>
          <span class="nav-label">{{ t('nav.orders') }}</span>
        </router-link>

        <router-link to="/spending" class="nav-item" :class="{ active: $route.path === '/spending' }">
          <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round">
            <!-- Bar chart icon -->
            <line x1="18" y1="20" x2="18" y2="10"/>
            <line x1="12" y1="20" x2="12" y2="4"/>
            <line x1="6"  y1="20" x2="6"  y2="14"/>
            <line x1="2"  y1="20" x2="22" y2="20"/>
          </svg>
          <span class="nav-label">{{ t('nav.finance') }}</span>
        </router-link>

        <router-link to="/demand" class="nav-item" :class="{ active: $route.path === '/demand' }">
          <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round">
            <!-- Trend line icon -->
            <polyline points="22 7 13.5 15.5 8.5 10.5 2 17"/>
            <polyline points="16 7 22 7 22 13"/>
          </svg>
          <span class="nav-label">{{ t('nav.demandForecast') }}</span>
        </router-link>

        <router-link to="/reports" class="nav-item" :class="{ active: $route.path === '/reports' }">
          <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round">
            <!-- Document lines icon -->
            <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/>
            <polyline points="14 2 14 8 20 8"/>
            <line x1="8" y1="13" x2="16" y2="13"/>
            <line x1="8" y1="17" x2="16" y2="17"/>
          </svg>
          <span class="nav-label">Reports</span>
        </router-link>

        <router-link to="/restocking" class="nav-item" :class="{ active: $route.path === '/restocking' }">
          <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round">
            <!-- Refresh/restock arrows icon -->
            <path d="M23 4v6h-6"/>
            <path d="M1 20v-6h6"/>
            <path d="M3.51 9a9 9 0 0 1 14.85-3.36L23 10"/>
            <path d="M20.49 15a9 9 0 0 1-14.85 3.36L1 14"/>
          </svg>
          <span class="nav-label">Restocking</span>
        </router-link>
      </nav>

      <!-- Bottom utilities -->
      <div class="sidebar-footer">
        <LanguageSwitcher />
        <ProfileMenu
          @show-profile-details="showProfileDetails = true"
          @show-tasks="showTasks = true"
        />
      </div>
    </aside>

    <!-- Content pane -->
    <div class="content-pane">
      <div class="content-topbar">
        <FilterBar />
      </div>
      <main class="main-content">
        <router-view />
      </main>
    </div>

    <!-- Modals (unchanged) -->
    <ProfileDetailsModal :is-open="showProfileDetails" @close="showProfileDetails = false" />
    <TasksModal
      :is-open="showTasks"
      :tasks="tasks"
      @close="showTasks = false"
      @add-task="addTask"
      @delete-task="deleteTask"
      @toggle-task="toggleTask"
    />

  </div>
</template>
```

---

## App.vue — CSS to Apply (replace top-nav styles, keep global card/badge/table styles)

Add these as **global** (non-scoped) styles at the top of the `<style>` block:

```css
/* ── Shell ── */
.app-shell {
  display: flex;
  min-height: 100vh;
  background: #f1f5f9;
}

/* ── Sidebar ── */
.sidebar {
  width: 240px;
  min-width: 240px;
  background: #0f172a;
  border-right: 1px solid rgba(255,255,255,0.07);
  display: flex;
  flex-direction: column;
  position: fixed;
  top: 0;
  left: 0;
  height: 100vh;
  z-index: 100;
  overflow-y: auto;
}

.sidebar-brand {
  padding: 1.5rem 1.25rem 1.25rem;
  border-bottom: 1px solid rgba(255,255,255,0.07);
  flex-shrink: 0;
}

.brand-name {
  display: block;
  font-size: 0.9rem;
  font-weight: 700;
  color: #ffffff;
  letter-spacing: -0.01em;
}

.brand-sub {
  display: block;
  font-size: 0.7rem;
  color: rgba(255,255,255,0.4);
  margin-top: 0.2rem;
}

/* ── Nav items ── */
.sidebar-nav {
  padding: 0.75rem 0.75rem;
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 0.125rem;
}

.nav-item {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.625rem 0.875rem;
  border-radius: 6px;
  color: rgba(255,255,255,0.6);
  text-decoration: none;
  font-size: 0.85rem;
  font-weight: 500;
  transition: background 0.15s, color 0.15s;
  border-left: 2px solid transparent;
}

.nav-item:hover {
  background: rgba(255,255,255,0.07);
  color: rgba(255,255,255,0.9);
}

.nav-item.active {
  background: rgba(37,99,235,0.22);
  color: #ffffff;
  border-left-color: #2563eb;
}

.nav-icon {
  width: 18px;
  height: 18px;
  flex-shrink: 0;
  opacity: 0.85;
}

.nav-item.active .nav-icon {
  opacity: 1;
}

/* ── Sidebar footer ── */
.sidebar-footer {
  padding: 0.875rem 0.875rem;
  border-top: 1px solid rgba(255,255,255,0.07);
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-shrink: 0;
}

/* ── Content pane ── */
.content-pane {
  margin-left: 240px;
  flex: 1;
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  min-width: 0;
}

/* ── Filter bar topbar ── */
.content-topbar {
  position: sticky;
  top: 0;
  z-index: 50;
  background: #ffffff;
  border-bottom: 1px solid #e2e8f0;
}

/* ── Main scrolling area ── */
.main-content {
  padding: 1.75rem 2rem;
  flex: 1;
}
```

### FilterBar component — remove its own background/border if it has them
If `FilterBar.vue` has a top-level `background` or `border-bottom` style that duplicates the topbar styles, remove those from the component so the `content-topbar` wrapper controls them instead.

---

## LanguageSwitcher in Sidebar Footer

The `LanguageSwitcher` component will appear in the sidebar footer (dark background). Ensure its text/icon colors work on a dark background. If the component uses hardcoded light colors, pass a `dark` prop or update its scoped styles to use `color: rgba(255,255,255,0.65)` with `hover: rgba(255,255,255,0.9)`.

---

## ProfileMenu in Sidebar Footer

The `ProfileMenu` component renders inside the dark sidebar footer. Ensure its trigger button (avatar/initials) uses a contrasting background — e.g., `#1e293b` with white text — rather than its current light-mode styles.

---

## What NOT to change

- Do not modify any view files (`views/*.vue`)
- Do not modify any composables or API logic
- Do not change global card, badge, table, or status color styles — only the layout shell styles
- Do not modify backend files

---

## Verification Checklist

After implementing, use Playwright to verify:

1. Navigate to `http://localhost:3000` — sidebar is visible on the left, no top nav bar
2. Click each nav item — active state highlights with blue left-border accent
3. Navigate to `/inventory`, `/orders`, `/spending`, `/demand`, `/reports`, `/restocking` — all routes work
4. FilterBar appears at the top of the content area (sticky, white background)
5. Page content scrolls independently (sidebar stays fixed)
6. LanguageSwitcher and ProfileMenu are visible and functional in the sidebar footer
7. No horizontal overflow or layout breaks at 1280px width

---

## Common Pitfalls

- **Sidebar scroll**: Use `overflow-y: auto` on `.sidebar` so nav items are scrollable on small screens
- **Content overlap**: `margin-left: 240px` on `.content-pane` must match `width: 240px` on `.sidebar` exactly
- **FilterBar double-border**: If FilterBar has its own `border-bottom`, it will stack with `.content-topbar`'s — remove one
- **Modal z-index**: Modals use `position: fixed` and should already clear the sidebar's `z-index: 100`; if not, set modal z-index to 200+
- **Router-link active class**: Vue Router injects `.router-link-active` on partial matches and `.router-link-exact-active` on exact matches. For `/` (root), use exact-match logic or set `exact` prop to avoid Dashboard being always-active
