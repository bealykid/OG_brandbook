# Openly Gray — Brand Book v0.1

A working draft of the visual and verbal system for Openly Gray, a strategy practice that helps brands measure and improve their effectiveness with the 50+ audience.

## What's here

```
openly_gray_brand_book/
├── index.html            ← redirect to preview/index.html
├── README.md
├── assets/
│   ├── tokens.css        ← design tokens (color, type, spacing, radii)
│   └── preview.css       ← shared chrome for spec cards
└── preview/
    ├── index.html        ← cover + table of contents (start here)
    ├── typography.html   ← typography system (Red Hat Display + JetBrains Mono)
    ├── color.html        ← palette anchored on Sage #5B8A72, with Clay accent
    ├── voice.html        ← do/don't, vocabulary, format rules
    ├── illustration.html ← watercolor metaphors, no people, no stock
    ├── spacing.html      ← 4pt scale, hairline rules, restrained radii
    ├── status.html       ← Gray Effectiveness Score taxonomy (5 rungs)
    └── wordmarks.html    ← three directions for the wordmark
```

Open `index.html` to navigate.

## Design principles, condensed

1. **Editorial, not corporate.** The brand reads like a publication. Type does the work; chrome stays out of the way.
2. **One anchor, one accent.** Sage carries trust. Clay carries the uncomfortable truth. Everything else is paper, ink, and bone.
3. **Hairlines, not boxes.** Division by line, not by container. No drop shadows, no "elevated" cards.
4. **No people.** Illustration stays metaphorical. The audience is referenced through what they see, not how they look. Stock photography of gray-haired models is the cliché the brand was built to refuse.
5. **No em dashes.** And no exclamation points, no "let's", no "leverage". The voice is bold and conversational, never AI-default.

## Tokens

All design tokens live in `assets/tokens.css` as CSS custom properties under the `--og-` namespace. The brand book pages and any future product surfaces should import this file rather than redefining values.

## Status

This is a v0.1 working draft. Open questions:

- Wordmark: three directions are presented in `preview/wordmarks.html`. The recommendation is Direction 01 as the primary mark, 02 as masthead, 03 as monogram — but the call is yours.
- Illustration: the metaphor library has six entries. Production needs a single illustrator commissioned for consistent feel.
- Status taxonomy: the five-rung naming (Undefended → Intentional) and the no-red color rule are firm. The exact mid-rung label ("Aware") may shift with user testing.

## Outside this brand book

Things the brand book does not yet cover but should:
- Charts and data visualization style (in progress)
- Email and document templates
- Slide deck master
- Product UI components (assessment flow, results page)
