# Vendored btop themes

The 41 `.theme` files in this directory come unmodified from the `themes/` directory of
[btop](https://github.com/aristocratos/btop) by Aristocratos. btop is licensed under the
Apache License 2.0, and a copy of that license is in [`LICENSE`](LICENSE).

They were vendored on 2026-08-06 in commit `26a2e47f` (bt-o6xx1). Which upstream btop commit
they came from was not recorded. bt reads them at load time through `pkg/ui/btop_theme.go`,
which embeds only `*.theme`.
