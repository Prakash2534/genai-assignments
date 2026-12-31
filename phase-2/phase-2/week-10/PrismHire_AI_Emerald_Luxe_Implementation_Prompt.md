# PrismHire AI – Emerald Luxe Brand Theme Implementation

## 1. Official Brand Identity

- **Product name:** PrismHire AI
- **Brand owner:** Prakash S
- **Product category:** AI Talent Intelligence Platform
- **Tagline:** “Find the right talent. Powered by intelligence.”

**Brand personality:** Premium, professional, intelligent, modern, trustworthy, and enterprise-grade.

## 2. Official Brand Colour Palette – Emerald Luxe

These colours are finalized. Do not substitute them with another palette.

| Token | Colour | Hex | Purpose |
|---|---|---|---|
| Primary background | Deep Forest | `#101C19` | Main application background |
| Primary brand | Emerald | `#159B79` | Primary buttons and actions |
| Secondary brand | Mint | `#54C7A5` | Highlights and active states |
| Premium accent | Gold | `#D6AE62` | Premium accents |
| Surface | Forest Surface | `#1B2B25` | Cards and panels |
| Primary text | Soft Ivory | `#F2F8F3` | Main text |
| Muted text | Muted Green | `#A8B9B0` | Secondary text |
| Border | Forest Border | `#30443B` | Dividers and borders |
| Hover | Hover Emerald | `#117D63` | Hover states |
| Error | Error Red | `#E05260` | Error states |

Additional supporting tokens:

- Input background: `#162720`
- Disabled background: `#26352E`
- Disabled text: `#819188`

## 3. Design System Implementation

Create a centralized theme/design token system.

If the project uses CSS, implement reusable CSS variables, adapting the names and structure to the existing styling architecture:

```css
:root {
  --color-background: #101C19;
  --color-primary: #159B79;
  --color-secondary: #54C7A5;
  --color-accent: #D6AE62;
  --color-surface: #1B2B25;
  --color-text: #F2F8F3;
  --color-muted: #A8B9B0;
  --color-border: #30443B;
  --color-hover: #117D63;
  --color-error: #E05260;
  --color-input: #162720;
  --color-disabled-bg: #26352E;
  --color-disabled-text: #819188;
}
```

Use centralized theme tokens throughout the application. Avoid duplicating colour definitions across components.

## 4. Logo and Branding

Create an original PrismHire AI logo.

**Logo concept:**
- Geometric letter P as the primary mark.
- Emerald green as the primary colour.
- Mint green highlights.
- Subtle gold detail.
- Optional interconnected AI nodes or candidate-discovery symbol.
- Modern, minimal, and recognizable.
- Must work on the dark background.

Create:
1. Main horizontal logo.
2. Icon-only logo.
3. SVG version.
4. Favicon.

Use the same branding consistently in the sidebar, application header, welcome screen, browser favicon, footer, and loading screen. Avoid generic robot graphics.

## 5. Application Layout

Transform the existing application into a premium enterprise recruitment dashboard.

**Sidebar:**
- PrismHire AI logo.
- Search Candidates.
- Resume Ingestion.
- Existing navigation options.
- Brand owner: Prakash S.

**Main area:**
- Professional application header.
- Candidate search interface.
- Search mode selector.
- Candidate result cards.
- Ranking information.
- Profile summaries.
- Candidate detail modal.

Keep the layout clean and uncluttered. Preserve existing search behaviour and interactions.

## 6. Search Interface

Use Emerald Luxe styling for:
- Search input.
- Search button.
- Suggestion chips.
- Search mode selectors.
- Active search indicators.

Search modes should be described as:
- **Vector Search:** Semantic similarity.
- **BM25 Search:** Keyword relevance.
- **Hybrid Search:** Combined search.

Use emerald highlights for active selections. Do not change the existing search implementation.

## 7. Candidate Result Cards

Use forest-surface backgrounds, subtle borders, clear typography, emerald ranking indicators, mint skill tags, and restrained gold highlights.

Display existing candidate information where available:
- Candidate name.
- Designation.
- Company.
- Location.
- Similarity score.
- Reranking score.
- Final rank.
- Match explanation.
- Profile summary.

Do not invent candidate information or change existing result data structures incompatibly.

## 8. Loading, Success, Warning, and Error States

Use the official palette for feedback components.

- **Loading:** Emerald spinner, subtle skeleton cards, and clear loading messages.
- **Success:** Emerald success indicators.
- **Warning:** Gold warning indicators.
- **Error:** Red error indicators.

Use professional toast notifications. Prevent duplicate search submissions. Provide retry options where appropriate. Never show a success notification before the operation actually succeeds.

## 9. Resume Ingestion Page

Apply Emerald Luxe branding to the existing `/ingestion` page.

Include:
- Drag-and-drop upload area.
- Upload button.
- Upload progress.
- Processing status.
- Success and error messages.
- Uploaded file information.

Use supported file formats and size limits from the existing backend. Maintain the existing ingestion workflow and API integration.

## 10. Responsive Design

Ensure compatibility with:
- Desktop.
- Laptop.
- Tablet.
- Mobile.

Preserve the existing mobile sidebar drawer. Check navigation, search input, candidate cards, modals, upload area, buttons, and text readability. Avoid horizontal scrolling and layout overflow.

## 11. Strict Backward Compatibility

**This requirement is mandatory.** The following existing features must continue working:

1. Welcome message and suggestion chips.
2. Vector Search.
3. BM25 Search.
4. Hybrid Search.
5. Candidate result modal.
6. Escape-key modal close.
7. Clear chat reset.
8. Mobile sidebar drawer.
9. Resume ingestion at `/ingestion`.
10. Search after ingestion.
11. Reranking.
12. Profile summarization.

Rules:
- Do not rewrite the application.
- Do not modify backend business logic.
- Do not change API endpoints.
- Do not modify database schemas.
- Do not replace existing search algorithms.
- Do not remove existing components.
- Do not break existing state management.
- Do not break keyboard functionality.
- Do not break mobile functionality.
- Do not introduce unnecessary dependencies.

If an existing component needs changes, extend it without changing its current behaviour.

## 12. Implementation Phases

1. Inspect the existing project structure.
2. Identify the frontend framework and styling architecture.
3. Implement centralized Emerald Luxe design tokens.
4. Create PrismHire AI logo and branding assets.
5. Update sidebar and application header.
6. Update search interface and candidate result cards.
7. Update ingestion page and feedback components.
8. Improve responsive layouts.
9. Execute regression testing.

Implement incrementally. Do not modify unrelated files.

## 13. Final Validation and Deliverables

After implementation, provide:
- Files created.
- Files modified.
- Logo asset locations.
- Theme implementation details.
- Screens or components updated.
- Regression test results.
- Any remaining issues.

## Final Acceptance Criteria

The entire application must consistently use the official Emerald Luxe brand theme.

PrismHire AI must look like a premium enterprise AI recruitment platform.

All 12 existing features must continue functioning exactly as before.

Do not rebuild. Do not break. Only enhance.

**Inspect first. Plan second. Implement incrementally. Test everything.**
