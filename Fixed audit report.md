# UI Consistency Audit — Multiplyy Client App

> **Scope:** Pages worked on — Home (portfolio hero), Profile, Transaction History, Calculators, Track External (CAS), Notifications.  
> **Goal:** Document what patterns we follow so new pages match the vibe consistently.

---

## 1. Design System Foundation

### Font Family — Single Source: `Poppins`

```dart
// AppTypography (app_typography.dart)
static const String fontFamily = 'Poppins';
```

**Two ways it's used in the codebase:**

| Method | Where used | Notes |
|--------|-----------|-------|
| `AppTypography.xxxStyle(colors)` → `TextStyle(fontFamily: 'Poppins', ...)` | Design system primitives, `AppText`, `ShellAppBar` | Pure Dart, no package call |
| `GoogleFonts.poppins(...)` | Home, Profile, Transactions, Calculators, CAS screens | Loads from `google_fonts` package |

Both resolve to **the same Poppins glyphs**. The design system tries to stay on `AppTypography` but most feature screens use `GoogleFonts.poppins()` directly because it's ergonomic to write inline.

---

## 2. Color Palette Tokens

All colors live in `AppColors` and are accessed via `context.appColors`. No hardcoded hex values should be used except for a few intentional gradient stops.

### Core Semantic Tokens

| Token | Light value | Usage |
|-------|------------|-------|
| `background` | `#F8F9FB` | Scaffold canvas |
| `surface` | `#FFFFFF` | Cards, App Bars |
| `surfaceVariant` | `#F9FAFB` | Chip backgrounds, secondary wells |
| `textPrimary` | `#001B44` | Headings, labels |
| `textSecondary` | `#6B7280` | Subtitles, metadata |
| `textTertiary` | `#94A3B8` | Chevrons, placeholder icons |
| `border` | `#E5E7EB` | Card borders |
| `borderStrong` | `#E2E8F0` | Input borders, dividers |
| `primary` | `#277AF2` | Actions, links, chips |
| `positive` | `#16A34A` | Gains (green) |
| `negative` | `#EF4444` | Losses (red) |

### Hero Gradient (used everywhere on gradient cards)

```dart
const LinearGradient(
  begin: Alignment.topRight,
  end: Alignment.bottomLeft,
  colors: [Color(0xFF0068FF), Color(0xFF00067A), Color(0xFF00256D)],
  stops: [0.0, 0.49, 0.98],
)
```
Used in: Portfolio Hero (home), Calculator Summary Card. **This is the brand gradient.**

---

## 3. Background Color Convention

> [!IMPORTANT]
> **Every worked-on screen uses `Color(0xFFF3F5F8)` as the scaffold background**, not the theme's `colors.background` (`#F8F9FB`). This slightly blue-gray tone is the established page canvas.

| Screen | Background set |
|--------|---------------|
| Transaction Feed | `Color(0xFFF3F5F8)` (hardcoded) |
| Calculators | `Color(0xFFF3F5F8)` (hardcoded) |
| Profile | `Color(0xFFF3F5F8)` (hardcoded) |
| Home | `colors.background` via `AppSafeScaffold` |
| CAS Transaction History | Default Scaffold (not yet updated) |

Cards and content blocks sit on **white (`Colors.white`)** surfaces above this canvas, creating the layered "floating card" effect.

---

## 4. Typography Scale in Practice

### Screen / Page Titles

The "Unified Header" pattern on worked screens:

```dart
// Pattern used in: Transactions, Calculators, Profile (My Account Header)
Text(
  'Screen Title',
  style: GoogleFonts.poppins(
    fontSize: 18,         // ← Always 18px
    fontWeight: FontWeight.w700,
    color: colors.textPrimary,
    letterSpacing: -0.3,  // slight tightening
  ),
)
```

**Profile screen uses a richer two-line variant:**
```dart
// "My Account" title (20px) + "Profile overview" subtitle (13px)
fontSize: 20, fontWeight: FontWeight.w700, letterSpacing: -0.02 * 20
fontSize: 13, fontWeight: FontWeight.w400, color: textSecondary
```

**ShellAppBar** (used in CAS Transaction History, Settings, etc.) uses the design system:
```dart
style: context.appTextTheme.titleLarge  // → AppTypography.screenTitle → 18px w700
```

### Section / Group Labels

```dart
// Transaction screen date group labels, Calculator section labels
GoogleFonts.poppins(fontSize: 14, fontWeight: FontWeight.w600, letterSpacing: -0.2, color: textPrimary)
```

```dart
// Profile section labels ("Accounts", "More")
ProfileSectionLabel → GoogleFonts.poppins(fontSize: 12, fontWeight: FontWeight.w600, color: textSecondary)
```

### Body / Row Labels

```dart
// Profile list rows
GoogleFonts.poppins(fontSize: 12, fontWeight: FontWeight.w500, color: textPrimary)

// Calculator slider row titles
GoogleFonts.poppins(fontSize: 14, fontWeight: FontWeight.w500, color: Color(0xFF475569))

// Transaction sort/filter labels
GoogleFonts.poppins(fontSize: 13.5, fontWeight: FontWeight.w500/w600, color: textPrimary)
```

### Numeric / Financial Values

```dart
// Hero corpus value (home gradient card)
GoogleFonts.poppins(fontSize: 22, fontWeight: FontWeight.w700, fontFeatures: [tabularFigures])

// Calculator corpus at maturity
GoogleFonts.poppins(fontSize: 22, fontWeight: FontWeight.w800)

// Calculator invested / gains values
GoogleFonts.poppins(fontSize: 18, fontWeight: FontWeight.w700)

// AppTypography.amountLarge (design system role)
fontSize: 32, fontWeight: FontWeight.w600, fontFeatures: [tabularFigures]
```

> [!TIP]
> `FontFeature.tabularFigures()` is applied on **all numeric financial values** in `AppTypography` but sometimes missed in inline `GoogleFonts.poppins()` calls. Worth adding it consistently for numbers so digits don't shift width.

### Captions / Metadata

```dart
// AppTypography.caption → used by AppText(role: caption)
fontSize: 11, fontWeight: FontWeight.w400, color: textSecondary

// Home typography grid
GoogleFonts.poppins(fontSize: 11, fontWeight: FontWeight.w500, color: textSecondary/Color(0xFF949A9D))
```

---

## 5. Layout & Spacing Conventions

### Screen Horizontal Padding

```dart
AppSpacing.screenHorizontal   // = 16px
// Used as padding for all content in Transactions, Profile, Calculators
```

### Header Pattern (Unified across worked screens)

```
SafeArea
  └─ Padding(fromLTRB(screenH, 12, screenH, 10))
       └─ Row
            ├─ AppBackButton()     ← always a rounded back chip
            ├─ SizedBox(width: 14)
            └─ Text(title)         ← 18px w700 Poppins
  └─ Divider(height:1, color: Color(0xFFE2E8F0))   ← always present
```

This exact structure appears in: **Transaction Feed, Calculators, Profile My Account Header** (slight variant).

### Cards

```dart
Container(
  decoration: BoxDecoration(
    color: Colors.white,
    borderRadius: BorderRadius.circular(18-20),  // 18 for profile, 20 for calc
    border: Border.all(color: Color(0xFFE2E8F0)),
    boxShadow: [BoxShadow(color: Color(0x0F0F172A), blurRadius: 10, offset: Offset(0,3))],
  ),
  clipBehavior: Clip.antiAlias,
)
```

### Bottom Sheets (Filter / Sort / Logout dialogs)

```dart
showModalBottomSheet(
  backgroundColor: Colors.white,
  shape: RoundedRectangleBorder(borderRadius: BorderRadius.vertical(top: Radius.circular(24))),
)
// Always has: drag handle (38×4 container, Color(0xFFCBD5E1)), 
//             close X button (28×28 circle, surfaceVariant bg)
```

---

## 6. Component Conventions

### Back Button
`AppBackButton` — always used, never a raw `IconButton`. It renders as a rounded chip.

### App Bar (for sub-screens navigated via push)
Two variants both in use:
- `ShellAppBar(title: '...')` — uses design system `titleLarge` style, white bg
- **Custom inline header** — `BackButton + Text(18px w700 Poppins) + Divider` — matches home's visual language more closely

### Dividers
```dart
const Divider(height: 1, thickness: 1, color: Color(0xFFE2E8F0))
// or inside cards:
const Divider(height: 24, thickness: 1, color: Color(0xFFF1F5F9))
```

### Chips (Filter / type selector)
```dart
ChoiceChip(
  selectedColor: colors.primary,
  backgroundColor: Colors.white,
  labelStyle: GoogleFonts.poppins(fontSize: 12, fontWeight: FontWeight.w600),
  side: BorderSide(color: isSelected ? colors.primary : Color(0xFFE2E8F0)),
  shape: RoundedRectangleBorder(borderRadius: AppRadius.borderFull),
  showCheckmark: false,
)
```

---

## 7. Screen-by-Screen Summary

### Home (Portfolio Hero Section)
- Gradient card: `0xFF0068FF → 0xFF00067A → 0xFF00256D`
- Background: hero SVG texture overlay
- Typography: `HomeTypography` class (all `GoogleFonts.poppins()`)
- Numbers: tabular figures, white on gradient
- Uses `AppSafeScaffold` with `tabRoot` mode

### Profile
- Background: `Color(0xFFF3F5F8)`
- Header: custom two-line title (`My Account` 20px w700 + subtitle 13px w400)
- Content: white rounded cards (r=18) with shadow
- List rows: 44px height, 32×32 icon well, 12px w500 label
- Section labels: 12px w600 secondary text
- Uses `AppScrollableLayout` (not Scaffold directly)

### Transaction History
- Background: `Color(0xFFF3F5F8)`
- Header: unified inline header (18px w700, back button, divider)
- Group labels: 14px w600 Poppins, letterSpacing -0.2
- Filter/Sort: bottom sheets with drag handle + close X pattern
- Chips: `ChoiceChip` with `showCheckmark: false`

### Calculators
- Background: `Color(0xFFF3F5F8)`
- Header: unified inline header (18px w700, back button, divider)
- Input card: white, r=20, borderColor `0xFFE2E8F0`
- Summary card: hero gradient + SVG texture (matches Home!)
- Numbers: 22px w800 (corpus), 18px w700 (invested/gains)

### Track External (CAS)
- **Mixed state** — most screens use `ShellAppBar` (design system AppBar)
- `CasTransactionHistoryScreen`: uses `ShellAppBar` → theme-driven title style
- `MfcTransactionDetailsScreen`: uses `AppBackButton` + custom header
- Background: default scaffold (not yet aligned to `0xFFF3F5F8`)

### Notifications
- File: `notifications_screen.dart` — not found in module (may be at root or not yet worked on)

---

## 8. Known Inconsistencies

| Issue | Location | Recommended Fix |
|-------|----------|----------------|
| Background color not `0xFFF3F5F8` | CAS screens | Add `backgroundColor: const Color(0xFFF3F5F8)` |
| `ShellAppBar` vs custom inline header | CAS vs Transactions | Standardize on one pattern |
| `GoogleFonts.poppins()` vs `AppTypography` | All feature screens | Both are OK — just use consistently |
| `tabularFigures` missing on some numeric texts | Inline `GoogleFonts.poppins()` calls | Add `fontFeatures: const [FontFeature.tabularFigures()]` |
| Hardcoded `Colors.white` for card bg | Profile, Transactions | Could use `colors.surface` token |

---

## 9. Font Experiment — How to Test a New Font with Minimal Changes

### The Setup

The entire app font flows through **one single point**:

```dart
// lib/design_system/tokens/app_typography.dart  line 8
static const String fontFamily = 'Poppins';

// lib/design_system/theme/app_theme.dart  line 38
fontFamily: AppTypography.fontFamily,   // ← ThemeData global default
```

### Strategy: 2 Changes Only

**Step 1 — Change the constant in `app_typography.dart`:**
```dart
static const String fontFamily = 'DM Sans';   // or 'Inter', 'Plus Jakarta Sans', etc.
```

**Step 2 — Add the font to `pubspec.yaml` fonts section** (or use `google_fonts` package):
```yaml
# Option A — Google Fonts (easiest, already installed)
# Just call GoogleFonts.dmSans() in one place to test, or use TextTheme
```

**OR the cleanest 1-line test using `google_fonts` package (already in pubspec):**

In `app_theme.dart`, temporarily:
```dart
import 'package:google_fonts/google_fonts.dart';

// Change:
fontFamily: AppTypography.fontFamily,
// To:
textTheme: GoogleFonts.dmSansTextTheme(textTheme),  // swaps theme-driven text
fontFamily: 'DM Sans',
```

> [!NOTE]
> This will NOT change screens that call `GoogleFonts.poppins()` directly (most feature screens). Those are hardcoded. So you'll see a **split effect** — the design system-driven texts change, but feature screens stay Poppins.

### For a Clean Full Test (covering both AppTypography and GoogleFonts calls)

Do a **project-wide find & replace**:
- Find: `GoogleFonts.poppins(`
- Replace: `GoogleFonts.dmSans(`  (or whichever font)

Then also change `app_typography.dart` line 8.

This is ~2 files + a mass replace — fully reversible with git.

### Font Candidates to Try

| Font | Character | Good for |
|------|-----------|----------|
| **DM Sans** | Geometric, clean, modern fintech feel | Body text — very legible at small sizes |
| **Plus Jakarta Sans** | Friendly + professional | General UI — close to Poppins style |
| **Inter** | Super readable, tech/data feel | Numbers, dense data screens |
| **Nunito** | Rounded, warmer | Less "fintech", more friendly |
| **Outfit** | Geometric, premium | Headlines — might need pairing |

### Two-Font Experiment (text + numbers separately)

For a split test where **UI text uses one font** and **financial numbers use another**:

```dart
// In AppTypography, override just the numeric styles:
static const String fontFamily = 'Plus Jakarta Sans';    // UI text
static const String numericFontFamily = 'DM Mono';       // numbers

static TextStyle amountLarge(AppColors colors) => TextStyle(
  fontFamily: numericFontFamily,   // ← only here
  fontSize: 32,
  fontWeight: FontWeight.w600,
  fontFeatures: const [FontFeature.tabularFigures()],
  color: colors.textPrimary,
);
// Same for balanceHero, heroGainValue, heroMetricValue, amountMedium
```

Monospace or tabular fonts for numbers (`DM Mono`, `Roboto Mono`, `JetBrains Mono`) give a very clean financial look for amounts.

> [!TIP]
> `google_fonts` package is already in `pubspec.yaml` — you don't need to add any assets. Any Google Font is available via `GoogleFonts.fontName()`. Hot-reload works for font changes.
