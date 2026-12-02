# nia-web: niapower.org

Source of NIA's public website (Jekyll on GitHub Pages). **This repo is PUBLIC.**

## Rules
- Only content that is already public, or approved for the site, goes here. No finance, no
  donor data, no unpublished student material. Published student stories (with consent) are fine.
- No secrets, internal notes or plans in commits, commit messages or file names.
- This is NIA's repo, not Drumbeat's.

## How the site is built
- Pages mirror the former Squarespace site: `_layouts/mirror.html` with
  `_includes/mirror-header.html` and `_includes/mirror-footer.html`; styles in `assets/css/mirror.css`;
  menu in `_data/navigation.yml`.
- Block positions are `grid-area` values in each page's inline `<style>`, set separately for
  phones (max-width 767px) and desktop (min-width 768px). Moving or removing a block means
  adjusting both, and the grid's row count.
- Links have **no leading slash** (the layout sets `<base href>`).
- Check every change at phone and desktop width before pushing; then confirm the Pages build
  at https://sigaramendrum.github.io/nia-web/.

Planning and review notes live in the private NIA repo (`~/code/nia/20_marketing/website/`).
