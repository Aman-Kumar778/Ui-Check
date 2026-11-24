# Multiplyy Client App — Deep UI Audit Report
> **Goal:** Freeze the Home screen's premium design system, then catalog every inconsistency across Portfolio, Profile, Explore & Invest so changes can be applied systematically.

---

## Part 1 — The Home Screen Design System (The Gold Standard)

Everything here is **correct and must be replicated everywhere else**.

### 1.1 Background / Canvas
| Token | Value | Used In |
|---|---|---|
| `AppColors.background` | `#F8F9FB` (soft gray-blue) | Scaffold canvas for all tab screens |
| `AppColors.surface` | `#FFFFFF` | White elevated cards |
| `AppColors.surfaceVariant` | `#F9FAFB` | Subtle variant wells |

### 1.2 Typography — `HomeTypography` (the premium standard)
All Home text goes through `GoogleFonts.poppins(...)` with these exact roles:

| Role | Size | Weight | Color |
|---|---|---|---|
| `greeting` | 24px | w600 | `textPrimary` |
| `greetingSubline` | 14px | w400 | `textPrimary` |
| `wordmark` | 19px | w800 | `textPrimary` |
| `heroTitle` ("My Portfolio") | 16px | w600 | `#FFFFFF` |
| `heroLabel` ("Holdings", "Invested") | 11px | w500 | `#949A9D` |
| `heroStatPrimary` (big value) | 22px | w700 | `#FFFFFF` |
| `heroMetricValue` (bottom metrics) | 14px | w700 | `#FFFFFF` |
| `heroGainSuffix` / `heroMetricSub` | 12px | w500 | `#01CE83` (gain green) |
| `sectionTitle` ("Explore & Invest") | 16px | w600 | `textPrimary` |
| `cardTitle` | 14px | w700 | `textPrimary` |
| `cardBody` | 11.5px | w500 | `textSecondary` |
| `tileLabel` (icon grid labels) | 9.5px | w600 | `textPrimary` |
| `compareTitle` | 17px | w800 | `textPrimary` |
| `ctaButton` | 12px | w700 | — |

**Key principle:** `letterSpacing: -0.02 * fontSize` applied to all display/heading sizes — gives that tight, premium, modern look.

### 1.3 Hero Card Gradient
```dart
LinearGradient(
  begin: Alignment.topRight,
  end: Alignment.bottomLeft,
  colors: [Color(0xFF0068FF), Color(0xFF00067A), Color(0xFF00256D)],
  stops: [0.0, 0.49, 0.98],
)
```
- **Background texture:** `assets/icons/home_v2/hero_bg.svg` overlaid full-bleed
- **Radius:** `AppRadius.borderHero` = 20px
- **Padding:** 20px all sides

### 1.4 Section Title Pattern
```
Padding(16px top, 20px H, 20px H, 12px bottom)
  → Text(sectionTitle style)
AppSectionContainer (the card/grid below it)
```

### 1.5 Icon Grid (Explore & Invest)
- White card with `AppRadius.borderXl` (16px), `border: colors.border`
- Inner padding: `EdgeInsets.symmetric(horizontal: 16, vertical: 16)`
- Each tile: 40×40 SVG icon + 5px gap + 11px w500 center label
- Rows separated by 20px gap

### 1.6 Quick Action Chips
- `BorderRadius.circular(999)` pill shape
- `colors.surface` fill + `colors.border` outline
- Label: `AppTypography.labelMedium` (12px w500) + `FontWeight.w700` override
- Padding: 12px H × 8px V

### 1.7 Spacing System
| Token | Value |
|---|---|
| `screenHorizontal` | 20px |
| `stackGap` / `cardStackGap` | 14px |
| `sectionTitleGap` | 12px |
| `cardPadding` | 18px |
| `heroPadding` | 24px |

### 1.8 Radius System
| Token | Value | Use |
|---|---|---|
| `AppRadius.sm` | 8px | small chips |
| `AppRadius.md` | 12px | buttons, inputs |
| `AppRadius.lg` | 14px | inner containers |
| `AppRadius.xl` | 16px | cards |
| `AppRadius.xxl` | 18px | main cards (`.card`) |
| `AppRadius.hero` | 20px | hero card, full-screen cards |
| `AppRadius.full` | 999px | pills |

### 1.9 Color Semantic Palette
| Token | Hex | Use |
|---|---|---|
| `primary` | `#277AF2` | buttons, active nav, links |
| `secondary` | `#1E3A8A` | — |
| `textPrimary` | `#001B44` | all headings, main text |
| `textSecondary` | `#6B7280` | labels, captions |
| `textTertiary` | `#94A3B8` | muted hints |
| `positive` | `#16A34A` | gain green |
| `negative` | `#EF4444` | loss red |
| `success` on gradient | `#01CE83` | hero gain |
| `border` | `#E5E7EB` | card borders |
| `navActive` | `#277AF2` | nav icon active |
| `navInactive` | `#94A3B8` | nav icon inactive |

---

## Part 2 — Inconsistency Audit

### 🔴 CRITICAL — Typography Chaos

#### Issue 1: Three Competing Font Systems
The app uses **three different ways** to load Poppins, and they don't match:

| System | Method | Where Used |
|---|---|---|
| **A** | `GoogleFonts.poppins(...)` | Home (`HomeTypography`) — The Gold Standard |
| **B** | `GoogleFonts.poppins(...)` | Portfolio (`HoldingsTypography`) — Looks right but different token sizes |
| **C** | `const TextStyle(fontFamily: 'Poppins', ...)` | `AppTypography` (design system) |
| **D** | `const TextStyle(fontSize: X, ...)` *(no fontFamily!)* | Profile screen, BrowseFunds, logout modal |

**System D is the worst offender.** In `profile_v2_screen.dart` (logout modal):
```dart
// ❌ No fontFamily — falls back to system default font!
style: const TextStyle(
  fontSize: 20,
  fontWeight: FontWeight.w600,
  color: Color(0xFF0F172A),
  letterSpacing: -0.4,
),
```
And:
```dart
// ❌ No fontFamily, no color token
style: const TextStyle(
  fontSize: 14.5,
  fontWeight: FontWeight.normal,
  color: Color(0xFF64748B),
  height: 1.45,
),
```

**In `fund_card.dart` (Browse Funds / Invest / Watchlist):**
```dart
// ❌ No fontFamily, no AppTypography token
style: const TextStyle(
  fontSize: 16,
  fontWeight: FontWeight.w700,
  color: Color(0xFF1E293B),
  height: 1.25,
),
```

#### Issue 2: `HoldingsTypography.ctaLabel()` Uses `GoogleFonts.inter`!
```dart
// ❌ WRONG FONT — Inter instead of Poppins
static TextStyle ctaLabel({required bool filled}) => GoogleFonts.inter(
  fontSize: 16,
  fontWeight: FontWeight.w500,
  ...
);
```
**File:** `holdings_typography.dart` line 210. This makes CTA buttons in Portfolio use a different font than everywhere else.

#### Issue 3: `PortfolioFigmaTokens.canvas` is different from `AppColors.background`
```dart
// Portfolio canvas (holds screens):
static const Color canvas = Color(0xFFF2F2F2); // Neutral gray

// Home/App canvas:
static const Color background = Color(0xFFF8F9FB); // Soft blue-gray
```
The Portfolio screen feels visually heavier because its background is a warmer, more saturated gray. **User perceives it as a different app.**

---

### 🔴 CRITICAL — Hardcoded Colors Everywhere (Not Using Tokens)

#### `BrowseFundsScreen` (Invest tab entry) — Massive hardcoded color debt:
| Element | Hardcoded Color | Should Be |
|---|---|---|
| NFO "Active NFOs" title | `Color(0xFF1E293B)` | `colors.textPrimary` or `AppColors.textPrimary` |
| Sort button text | `Color(0xFF1E293B)` | `colors.textPrimary` |
| NFO sort button container | `Colors.white` border `Color(0xFFE2E8F0)` | `colors.surface`, `colors.border` |
| NFO Open/Upcoming toggle | `Color(0xFF277AF2)` / `Color(0xFF475569)` | `colors.primary` / `colors.textSecondary` |
| NFO toggle container radius | `BorderRadius.circular(16)` / `12` | `AppRadius.xl` / `AppRadius.lg` |
| Returns value color | `Color(0xFF00A86B)` | `AppColors.positive` or `PortfolioFigmaTokens.success` |
| Loss color | `Color(0xFFDC2626)` | `AppColors.negative` |
| FundCard title | `Color(0xFF1E293B)` | `colors.textPrimary` |
| FundCard subtitle | `Color(0xFF64748B)` | `colors.textSecondary` |
| FundCard inner metrics box | `Color(0xFFEDF1F7)` | `colors.surfaceVariant` or similar |
| FundCard CTA button | `Color(0xFF277AF2)` | `colors.primary` |
| FundCard CTA shadow | `Color(0x33277AF2)` | Should use `AppShadows` |

#### `ProfileV2Screen` — logout modal:
| Element | Hardcoded | Should Be |
|---|---|---|
| Sheet background | `Colors.white` | `colors.surface` |
| Sheet radius | `BorderRadius.circular(24)` | `AppRadius.sheetRadius` or `AppRadius.hero` |
| Drag handle | `Color(0xFFE2E8F0)` | `colors.border` |
| Title color | `Color(0xFF0F172A)` | `colors.textPrimary` |
| Body text color | `Color(0xFF64748B)` | `colors.textSecondary` |
| Close button well | `Color(0xFFF1F5F9)` | `colors.surfaceVariant` |
| Close icon | `Color(0xFF94A3B8)` | `colors.textTertiary` |
| Profile screen background | `Color(0xFFF2F2F2)` | `AppColors.background` (#F8F9FB) |

#### `PortfolioFigmaTokens` — Duplicates `AppColors` (the real issue):
`PortfolioFigmaTokens` has 50+ standalone color constants that **duplicate** semantic tokens already in `AppColors`. This makes the Portfolio module a visual island. Examples:
- `PortfolioFigmaTokens.primary` = `#277AF2` ← duplicate of `AppColors.primary`
- `PortfolioFigmaTokens.success` = `#29B17F` ← **slightly different green** than `AppColors.positive` = `#16A34A`
- `PortfolioFigmaTokens.danger` = `#CB2A2A` ← **different red** than `AppColors.negative` = `#EF4444`
- `PortfolioFigmaTokens.canvas` = `#F2F2F2` ← **different background** than app's `#F8F9FB`

> [!CAUTION]
> This means portfolio gain/loss colors are visually different from home screen gain/loss colors. Users will notice inconsistency.

---

### 🟠 HIGH — Card Layout & Radius Inconsistency

| Screen | Card Radius | Should Be |
|---|---|---|
| Home hero card | 20px (`AppRadius.hero`) | ✅ Correct |
| Home holdings preview card | 18px (`AppRadius.card`) | ✅ Correct |
| **FundCard (Browse/Invest)** | `BorderRadius.circular(20)` hardcoded | Should use `AppRadius.hero` |
| **FundCard inner metrics box** | `BorderRadius.circular(14)` hardcoded | Should use `AppRadius.lg` = 14px (token match, but hardcoded) |
| **HoldingCard (Portfolio)** | `PortfolioFigmaTokens.holdingCardRadius` = 15px | Closest is `AppRadius.hero` = 20px or `AppRadius.xl` = 16px — **15px is an orphan value** |
| **NFO status toggle** | `BorderRadius.circular(16)` / inner `12` | Should use tokens |
| Profile header card | `AppRadius.borderXl` = 16px | ✅ Uses token |
| Logout modal | `BorderRadius.circular(24)` hardcoded | Should use `AppRadius.sheetRadius` |

---

### 🟠 HIGH — Padding & Spacing Inconsistency

| Location | Actual Padding | Expected |
|---|---|---|
| **FundCard** (Invest / Watchlist) | `padding: const EdgeInsets.all(16)` | Should be `AppSpacing.cardPadding` = 18px |
| **FundCard** bottom spacing | `EdgeInsets.only(bottom: 12)` | `AppSpacing.stackGap` = 14px |
| **HoldingCard** | `EdgeInsets.fromLTRB(13, 17, 15, 14)` | No token alignment — 13/15 are orphan values |
| **PortfolioHoldingsHeader** | `EdgeInsets.fromLTRB(20, 27, 20, 0)` | 27px top is arbitrary (should be from `AppLayout`) |
| **Portfolio list bottom** | `EdgeInsets.only(bottom: AppSpacing.xxl)` = 24px | ✅ Uses token (but left/right = 0, card has own horizontal padding) |
| **Profile list row** | `padding: horizontal: 16, vertical: 16` | ✅ Uses `AppSpacing.lg` token |
| **Logout modal** | `EdgeInsets.symmetric(horizontal: 24, vertical: 20)` | Should use `AppSpacing.heroPadding` / `xxl` |
| **importing banner** | `EdgeInsets.fromLTRB(16, 8, 16, 0)` | Hardcoded — should use tokens |
| `const TextStyle(fontSize: 12)` text in importing banner | No weight, no color, no fontFamily | Completely unstyled |

---

### 🟠 HIGH — Font Size/Weight Inconsistency for Same Semantic Role

The same semantic concept uses different sizes across screens:

| Concept | Home | Portfolio | Invest/Browse | Profile |
|---|---|---|---|---|
| Screen/Section Title | 16px w600 | 24px w600 (`screenTitle`) | varies | — |
| Card Title | 14px w700 | 12px w600 | 16px w700 | — |
| Metric label | 11px w500 | 10px w500 | 11.5px w500 | — |
| Metric value | 14px w700 | 12px w700 | 14px w700 | — |
| Body text | 14px w400 | 10–13px | 13px w500 | 16px w500 |
| Caption / badge | 11px | 10–12px | 10–12px | 10px w500 |

> [!WARNING]
> The Portfolio header title (`screenTitle()`) is **24px** while the Home section title is **16px**. This makes Portfolio feel like a completely different app.

---

### 🟡 MEDIUM — Icon Inconsistency

| Location | Icon Type | Size | Color |
|---|---|---|---|
| Home top bar (bell, cart) | Custom SVG via `assets/icons/home_v2/` | 20×20 | `colors.textPrimary` via `ColorFilter` |
| Portfolio header (back, search) | `Icons.*` Material | 24px | `PortfolioFigmaTokens.dark` = `#334155` |
| Profile list rows (custom icons) | `Image.asset(.png)` | 20×20 | No tint possible |
| Profile "Language" row | `Icons.language_rounded` Material | 20px | `colors.primary` |
| Profile "Pending approval" row | `Icons.assignment_outlined` Material | 20px | `colors.primary` |
| FundCard lock-in chip | `Icons.lock_outline` Material | 11px | `Color(0xFF64748B)` hardcoded |
| HoldingCard chevron | `Icons.chevron_right` Material | 18px | `PortfolioFigmaTokens.slateMuted` |

**Problems:**
1. Home uses **SVG assets** for icons. Rest of the app mixes PNG assets + Material icons.
2. PNG assets cannot be tinted to adapt to themes. They're locked to their baked-in color.
3. Material icon sizes vary: 11px, 14px, 16px, 18px, 20px, 24px — no consistent icon scale.
4. Home icon size is 20px consistently. Portfolio header uses 24px. Fund card lock icon is 11px.

---

### 🟡 MEDIUM — Profile Screen Issues

#### Background Color
```dart
// ❌ Profile uses a different gray, not the app's canvas
backgroundColor: const Color(0xFFF2F2F2),
```
App canvas = `#F8F9FB`. Profile canvas = `#F2F2F2`. Visually, Profile looks warmer/heavier.

#### `ProfileSectionLabel` — Uses `AppTypography.fontFamily` but raw `TextStyle`
```dart
style: TextStyle(
  fontFamily: AppTypography.fontFamily, // ← references token
  fontSize: fontSize,                   // ← raw (15px default)
  fontWeight: FontWeight.w600,
  ...
)
```
This is half-baked. It references the font family token but doesn't use a typography role.

#### `ProfileHeaderCard` — Raw TextStyle without fontFamily
```dart
// ❌ No fontFamily specified — falls to system default
style: TextStyle(
  fontSize: 18,
  fontWeight: FontWeight.w700,
  height: 1.44,
  color: colors.onPrimary,
),
```

#### No "My Account" header top bar uses `AppTypography`
The `ProfileMyAccountHeader` likely also uses raw TextStyles — needs audit.

---

### 🟡 MEDIUM — Invest / Browse Funds Screen Issues

#### Screen has no consistent app bar pattern
The `BrowseFundsScreen` uses `ShellAppBar` which uses a different title style from the Portfolio header which uses `HoldingsTypography.screenTitle()`.

#### NFO toggle tab is completely custom-built inline
The Open/Upcoming toggle inside `BrowseFundsScreen` is built inline with:
- Hardcoded colors
- Hardcoded radii  
- No reuse of `AppRadius`, `AppColors`, or `AppTypography`
This should be using the same segmented control pattern as `PortfolioFigmaTokens.sipOverviewGradient` area's tab style.

#### FundCard CTA button is NOT `AppPrimaryButton`
The Invest button inside `FundCard` is a manually-built `Container → Material → InkWell` instead of using the design system's `AppPrimaryButton`. This means:
- Different shadow (`Color(0x33277AF2)` vs design system shadow)
- Different border radius (14px hardcoded vs `AppRadius.button` = 12px)
- Different letter spacing (0.2 vs design system's 0.1)
- FontFamily not set

---

### 🟡 MEDIUM — Portfolio Specific Issues

#### `PortfolioHoldingsHeader` tab alignment is off
```dart
// ❌ Arbitrary padding - left: 41, NOT aligned to screenHorizontal (20px)
padding: const EdgeInsets.only(left: 41, right: 26, top: 15),
```
The 41px left padding has no token basis. With `screenHorizontal` = 20px + icon (24px) + 8px gap, it would naturally be ~52px — but 41px is an arbitrary guess.

#### Chip font sizes change when selected (unusual UX)
```dart
// ❌ Font size changes on selection — creates layout shift
static TextStyle chipLabel({required bool selected}) => GoogleFonts.poppins(
  fontSize: selected ? 10 : 12, // ← SIZE CHANGES on selection!
  ...
);
```
This causes the chip to visually "jump" when selected. Font weight should change, not size.

#### `sourceBadge()` font size is 12px but it displays very small
In the HoldingCard, the badge says "On Multiplyy" or "External" but has `fontSize: 12` with `FontWeight.w600`. Given the badge container padding is only `horizontal: 7, vertical: 4`, this feels cramped and hard to read.

---

### 🟡 MEDIUM — `importing_your_portfolio` Banner (Portfolio Screen)
```dart
// ❌ Completely unstyled text
Text(
  'Importing your portfolio',
  style: const TextStyle(fontSize: 12), // No weight, color, fontFamily!
),
```

---

### 🟢 LOW — Visual Polish Items

1. **Quick Action chips on Home** use `AppSpacing.sm` (8px) gap. FundCard uses `SizedBox(height: 14)` gaps. No consistent "gap between like items" token.

2. **FundCard returns** value uses `FontWeight.w800` — heavier than any other metric in the app (home uses w700 max). Creates a jarring optical weight.

3. **NFO countdown value** uses `Color(0xFF00A86B)` (a custom green) — not matching the app's `positive` (#16A34A) or the home hero's `#01CE83`. Three different "positive" greens in one app.

4. **`_buildVerticalDivider()`** in FundCard uses `Color(0xFFD6DFEB)` — not a token. Should be `colors.border`.

5. **`BrowseCategoryChips`** — not read yet, likely has similar hardcoded color issues.

6. **Empty states** (`AppEmptyState`) use `Icons.search_off`, `Icons.account_balance_wallet_outlined` etc. — Material icons, no color styling. They look plain and don't match the brand's premium feel.

7. **`CircularProgressIndicator`** at bottom of fund list uses Flutter's default blue — should use `colors.primary`.

---

## Part 3 — Summary Priority Table

| Priority | Area | Issue | Files to Fix |
|---|---|---|---|
| 🔴 P0 | Font System | `HoldingsTypography.ctaLabel()` uses `GoogleFonts.inter` | `holdings_typography.dart` L210 |
| 🔴 P0 | Font System | Profile, FundCard TextStyles have no `fontFamily` | `profile_v2_screen.dart`, `profile_header_card.dart`, `fund_card.dart` |
| 🔴 P0 | Colors | Portfolio `canvas` ≠ App `background` | `portfolio_figma_tokens.dart` → `portfolio_holdings_screen.dart` |
| 🔴 P0 | Colors | 3 different gain-green colors across the app | `portfolio_figma_tokens.dart`, `fund_card.dart`, standardize to `AppColors.positive` |
| 🟠 P1 | Typography | Portfolio `screenTitle` = 24px vs App sectionTitle = 16px | `holdings_typography.dart`, `portfolio_holdings_header.dart` |
| 🟠 P1 | Hardcoded colors | Entire `fund_card.dart` has ~20 hardcoded colors | `fund_card.dart` |
| 🟠 P1 | Hardcoded colors | Logout modal has ~8 hardcoded colors | `profile_v2_screen.dart` |
| 🟠 P1 | Card radius | FundCard uses `20px` hardcoded, HoldingCard uses `15px` orphan | `fund_card.dart`, `holding_card.dart` |
| 🟠 P1 | Padding | FundCard padding `16px` ≠ design system `cardPadding 18px` | `fund_card.dart` |
| 🟠 P1 | Font weights | FundCard returns uses `w800` — no other component uses w800 | `fund_card.dart` |
| 🟡 P2 | Icons | Profile uses `.png` assets (no tint), Home uses `.svg` | Profile icon assets |
| 🟡 P2 | Icons | Icon sizes inconsistent: 11/14/16/18/20/24px | Multiple files |
| 🟡 P2 | Portfolio | Chip font size changes on select (layout shift) | `holdings_typography.dart` `chipLabel()` |
| 🟡 P2 | Portfolio | Tab alignment `left: 41` is not token-aligned | `portfolio_holdings_header.dart` |
| 🟡 P2 | Invest | NFO toggle built inline with all hardcoded values | `browse_funds_screen.dart` |
| 🟡 P2 | Profile | Profile background `#F2F2F2` ≠ app canvas `#F8F9FB` | `profile_v2_screen.dart` |
| 🟡 P2 | Invest | FundCard CTA is not `AppPrimaryButton` | `fund_card.dart` |
| 🟢 P3 | Polish | Empty states unstyled | `app_empty_state.dart` |
| 🟢 P3 | Polish | `CircularProgressIndicator` default color (not `primary`) | `browse_funds_screen.dart` |
| 🟢 P3 | Polish | Importing banner text has `TextStyle(fontSize: 12)` only | `portfolio_holdings_screen.dart` |

---

## Part 4 — The Fix Strategy (When You're Ready)

### Step 1 — Unify the Canvas
Change `PortfolioFigmaTokens.canvas` to reference `AppColors.background` or change the constant to `#F8F9FB`. Same for `ProfileV2Screen`.

### Step 2 — Unify Colors
Replace all hardcoded colors in `fund_card.dart`, `browse_funds_screen.dart`, `profile_v2_screen.dart` with `colors.*` tokens from `AppColors`.

### Step 3 — Fix the Font
Add `fontFamily: AppTypography.fontFamily` to every raw `TextStyle(...)` call that's missing it. Or better: replace them with `AppTypography.*` calls.

### Step 4 — Fix `HoldingsTypography.ctaLabel()`
Change `GoogleFonts.inter(...)` → `GoogleFonts.poppins(...)`.

### Step 5 — Unify Gain Colors
Create a single source: `AppColors.positive` = `#16A34A` (or align to `#01CE83` as used in Home hero). Remove `PortfolioFigmaTokens.success`, `successAlt`, `successBright` — replace all usages.

### Step 6 — Align Card Radii
- Main cards: `AppRadius.hero` = 20px (or `AppRadius.card` = 18px)
- Inner containers/chips: `AppRadius.lg` = 14px
- Badges/pills: `AppRadius.full` = 999px

### Step 7 — Replace FundCard CTA with `AppPrimaryButton`

### Step 8 — Align Typography Roles
Decide: should Portfolio `screenTitle` be 16px (matching home) or 20px (a mid-tier)? Currently it's 24px which is too big.

---

* analysis of `multiplyy_client_app_aman_verification`*
