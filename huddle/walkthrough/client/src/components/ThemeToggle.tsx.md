# `client/src/components/ThemeToggle.tsx`: the 🌙/☀️ button

Reads the theme with `useAppSelector`, dispatches `themeToggled()` on click. It does **not** touch
the DOM: the store listener (`app/store.ts`) applies the class and saves the choice. The component
only expresses intent.

The accessible name says what the click **will do** ("Switch to dark mode"), because an emoji alone
means nothing to a screen reader; the emoji is `aria-hidden`. `title` gives sighted mouse users the
same hint as a tooltip.
