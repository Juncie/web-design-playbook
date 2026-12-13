# Accessibility

Target [WCAG 2.2 Level AA](https://www.w3.org/TR/WCAG22/) across the journey. Identify any contractual or jurisdiction-specific standard separately. A checklist or automated result alone cannot establish conformance or ADA compliance. For US work, consult [DOJ guidance](https://www.ada.gov/resources/web-guidance/) and identify the applicable obligations.

## Design the path

- Use meaningful headings, landmarks and source order. Provide a way to skip repeated navigation. Use links for navigation, buttons for actions and native fields for input. Give icon controls accessible names and match visible labels.
- Write alternatives that convey the image's purpose. Give decorative images empty alt text. Provide captions for meaningful recorded speech and describe important visual information. Give charts a readable summary and equivalent data.
- Target at least 4.5:1 text contrast, 3:1 for qualifying large text and 3:1 for required visual control boundaries and state indicators against adjacent colors. Test overlays at their worst frame. Pair color with a label, shape or icon.
- Aim for comfortable 44 by 44 CSS pixel tap areas for frequent actions. At AA check the [24 CSS pixel target criterion and exceptions](https://www.w3.org/TR/WCAG22/#target-size-minimum), including spacing. Check reach near device edges.
- Honor reduced motion, keep essential information available without animation, avoid flashing and provide controls for persistent movement. Avoid time pressure where possible.

## Operate without a mouse

| Pattern | Acceptance check |
| --- | --- |
| Navigation | Tab and Shift+Tab follow reading order. Focus stays visible and clear of sticky UI. Current location and expanded state are conveyed. |
| Modal dialog | Move focus inside, contain it while modal, allow an obvious exit and return focus to a logical control on close. Background controls stay inactive. |
| Dropdown | Use a native select for simple choices. For searchable options follow the [combobox pattern](https://www.w3.org/WAI/ARIA/apg/patterns/combobox/). Verify arrows, Enter, Escape, Tab, announced selection and text editing. |
| Drag, swipe or hover | Offer a tap and keyboard alternative such as move buttons. Make additional content dismissible and reachable. |
| Dynamic result | Announce meaningful changes without moving focus unexpectedly. Preserve context on failure. Check [form feedback](forms.md#give-feedback-at-the-right-moment) where applicable. |

## Verify the changed path

Run an automated scan where available, then use the keyboard. Check text at 200% and reflow at 320 CSS pixels. Keep essential two-dimensional content such as a large table scrollable inside its own region. Check portrait and landscape, high contrast and reduced motion when relevant.

For a new interaction pattern, test with a screen reader on a named browser and device where available. Listen for name, role, state and feedback through completion and recovery. Report specific failures, unavailable checks and retest evidence. Ask before expanding to a full audit.
