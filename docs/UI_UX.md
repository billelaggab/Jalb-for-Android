# UI and user experience

## Screens
1. **Home:** link field, paste button, recent downloads.
2. **Analysis sheet:** thumbnail, title, type and quality or gallery item selection, download button.
3. **Downloads:** "Active" and "Completed" tabs.
4. **Settings:** folder, default quality, language, theme, engines, cookies.
5. **About:** versions, licenses, disclaimer.

## Rules
- Material 3 with dynamic color where available.
- Arabic and RTL are first-class: use `EdgeInsetsDirectional` and never assume left-to-right.
- URLs and file names render LTR inside the RTL UI.
- Every screen has loading, empty, and error states.
- Touch targets of at least 48dp, TalkBack support, and font scaling.
- Adaptive layout for large screens.
- Never read the clipboard without a user action.
