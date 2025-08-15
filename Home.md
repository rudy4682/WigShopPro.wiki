# WigShopPro Theme Wiki

Welcome to the official documentation for **WigShopPro**, a modular, audit-friendly Shopify theme.

## 🔧 Getting Started

- Installation steps
- Upload instructions
- Naming conventions

## ⚙️ Theme Settings

All settings live in `config/settings_schema.json`. Each feature is toggleable and documented.

## 🧩 Feature Toggles

| Feature | Key | Default | Notes |
|--------|-----|---------|-------|
| Product Zoom | `enable_product_zoom` | `true` | Mobile-first stores may disable |
| Legacy Icons | `use_legacy_icons` | `false` | Deprecated in v1.0.0 |

## 🧾 Audit Trail

- Architectural decisions logged in `docs/decision-log.md`
- Semantic versioning: `MAJOR.MINOR.PATCH`
- Labels: `onboarding`, `refactor`, `audit`

## 🧪 Compliance

- Linted via [Theme Check](https://github.com/Shopify/theme-check)
- Accessibility verified