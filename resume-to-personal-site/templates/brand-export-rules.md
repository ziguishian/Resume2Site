# Lingju Huijing Brand And PDF Export Rules

Every generated website must include a bottom-right floating control for Lingju Huijing / 灵矩绘境 and one-click PDF export.

## Assets

Use these bundled references:

```txt
assets/brand/lingju-huijing-logo.svg
assets/brand/matrixinspire_logo_16x9_golden_exact.html
```

Use the SVG as the visual mark. Do not redraw or simplify it unless the output format requires a tiny monochrome adaptation. Keep the original asset in the project.

## UI Placement

Create a fixed bottom-right control:

```txt
position: fixed
right: 20px
bottom: 20px
z-index: high enough for page UI, below modal overlays
```

It must include:

- Lingju Huijing mark
- Compact label: `灵矩绘境` or `Lingju Huijing`
- Button: `导出 PDF` / `Export PDF`

Keep it visible but unobtrusive. It should not block core text on mobile; stack or shrink it on narrow screens.

## React Component

Default component file:

```txt
src/components/FloatingBrandExport.tsx
```

The component should:

1. Render the brand mark.
2. Provide an accessible button with `aria-label`.
3. Export the page to PDF with `html2canvas + jsPDF`, `html-to-image + jsPDF`, or a robust `window.print()` fallback when dependency installation is not possible.
4. Avoid exporting the floating control itself when using canvas capture, unless the user explicitly wants a watermark.
5. Show a loading/exporting state.
6. Handle errors without crashing the page.

## Print / PDF CSS

Add print styles:

```css
@media print {
  .floating-brand-export { display: none !important; }
  body { background: #fff; }
  section { break-after: page; min-height: 100vh; }
}
```

When using hidden scrollbars, make sure print/PDF export still captures full content.