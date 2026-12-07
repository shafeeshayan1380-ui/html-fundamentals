# Exercise 07 – Colors and Text

- Colors are defined in `:root` using hex, `hsl()`, `rgb()` with opacity, and the named color `white`.
- The color palette and font-size scale are defined as CSS variables in `:root`.
- The rest of the CSS uses `var()` to access these variables.
- The Google Font is **Inter**, with Arial and sans-serif as fallbacks.
- Font sizes and spacing use `rem`; `px` is used only for borders.
- Links have a simple hover transition.

## Color Change

I changed the `--color-accent` variable in `:root` from `#0f766e` (teal) to `#2563eb` (blue).

The headings, links, hover background, photo border, and text selection color changed automatically.

This happens because all these elements use `var(--color-accent)`. I only needed to change one variable instead of changing each CSS rule separately.