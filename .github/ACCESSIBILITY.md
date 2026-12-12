# Accessibility

I want everyone preparing for AZ-305 to be able to read and get around this deep dive, including people who use a keyboard instead of a mouse, a screen reader, screen magnification, high zoom or any other assistive technology. This statement covers what the site does today, how it was last checked, where it still falls short, and how to tell me about a barrier.

> [!NOTE]
> **Target: [WCAG 2.2 Level AA](https://www.w3.org/TR/WCAG22/).** This is the goal that guides the work, not a claim of conformance. I've checked the site against it myself, as described under [Latest Check](#-latest-check). It hasn't been audited by a third party.

---

## ✅ What's in Place

- **Keyboard:** every link and control works from the keyboard and shows a clear focus outline. A **Skip to main content** link comes first on every page, and the links in the closed navigation menu can't take focus. Wide tables that scroll sideways, and code blocks, can take keyboard focus, so you can scroll them with the arrow keys.
- **Search:** results appear as you type, the arrow keys move through them and **Enter** opens the selected one. A screen reader announces how many results there are, or that there are none, and which result is selected.
- **Screen readers:** each page declares its language and uses landmarks for the header, navigation, search, main content and footer. The sidebar, the top-right links and the previous/next links sit in labelled navigation regions, and each code block is a numbered region. Headings follow in order without skipping levels.
- **Images and diagrams:** the site logo has alt text. Each of the 11 Mermaid diagrams has a caption under it that sums up what it shows, and a screen reader announces that caption as the diagram's name. If JavaScript is off, you see the diagram's text definition instead.
- **Colour and contrast:** all text, including code highlighting, search results and diagram labels, meets the WCAG AA contrast ratio of 4.5:1 in the site's single dark theme. The lines and arrows in diagrams meet 3:1. Links in running text are underlined, so colour is never the only signal.
- **Zoom and small screens:** the layout reflows down to 320 pixels wide (the equivalent of 400% zoom) without the page scrolling sideways, and the sidebar folds into a menu.
- **Print:** printing leaves out the sidebar, header, footer, **Back to Home** button and previous/next links, so only the notes print.

## 🔍 Latest Check

**December 10, 2026.** This is the first check of the site against the target.

I checked all nine pages with [axe-core](https://github.com/dequelabs/axe-core) 4.14.1 against the WCAG 2.0, 2.1 and 2.2 Level A and AA rules and axe's best-practice rules, at desktop width (1,280 pixels) and at 320 pixels. I loaded each page fresh and waited for every diagram to draw before scanning it. The site has only a dark theme, so that's the one theme checked. I also ran axe on the open navigation menu at 320 pixels, and on search at both widths with results showing, after moving through them with **Arrow Down**, and with no results.

axe can't measure text on gradients, in generated content or inside diagrams, so I measured those separately against their real backgrounds: the home page's **Start Studying** button at 320, 1,280 and 1,600 pixels, the numbers in numbered steps, the bullets in the exam-caveat boxes, the search results, and the labels and lines in every diagram. By hand, I also checked **Tab** and **Shift+Tab** from the top of each page and through search, the focus outlines, that nothing hidden takes focus, reflow at 320 pixels, heading order, landmarks and alt text.

It found these WCAG failures:

- **Contrast (1.4.3):** the **Start Studying** button's text on its blue gradient, and the page name above each search result
- **Non-text contrast (1.4.11):** the lines and arrowheads in all 11 diagrams, against the page background
- **Keyboard (2.1.1):** at 320 pixels, 12 wide tables on six pages scrolled sideways but couldn't take keyboard focus
- **Status messages (4.1.3):** the number of search results, and **No results found**, weren't announced to screen readers

It also found these best-practice issues: the search result selected with the arrow keys wasn't exposed to screen readers, the diagrams and code blocks had no accessible name, and the bullets in the exam-caveat boxes were just under 4.5:1.

All of them were fixed. A re-check of the same pages, widths and states, with the fixes applied to the live pages in the browser before they were published, found no violations. Every measured text now reaches at least 4.5:1, and the diagram lines reach 3.8:1.

Automated tools catch only part of what matters, so treat this as a self-assessment, not a guarantee.

## 💻 Supported Environments

The site is built for current versions of Microsoft Edge, Google Chrome, Mozilla Firefox and Apple Safari, on desktop and mobile. If something doesn't work with NVDA, JAWS, Narrator, VoiceOver, TalkBack or another assistive technology, treat it as a bug and report it.

## ⚠️ Known Limitations

- **Not yet tested by a screen-reader user.** The checks above are automated or done by keyboard. Nobody has yet worked through the notes with NVDA, JAWS or VoiceOver.
- **No automated check runs when the site is built,** so a later change could introduce a problem that stays until the next manual check.
- **Diagrams are drawn as images.** A screen reader gets each diagram's name from its caption, plus the explanation in the text around it, but it may not be able to follow the diagram's structure box by box. On narrow screens, diagrams shrink to fit, so their labels get small; zooming in helps.
- **Wide tables scroll sideways** on narrow screens rather than shrinking the text. You can scroll them with the keyboard, but it can still be awkward with a screen magnifier.
- **Dark theme only.** There's no light theme or theme switch. If you need dark text on a light background, your browser's reader view or your operating system's contrast settings are the way for now.
- **English only.** The notes follow the English version of the exam and Microsoft's English documentation.

## 🐞 Reporting a Barrier

If something gets in your way, please [open an issue](https://github.com/marcogrimaldi29/az-305-bcdr/issues/new?template=ISSUE_TEMPLATE.md), choose **Site bug** (or **Device issue** if it only happens on one device), and start the title with **"Accessibility:"**.

It helps to include:

- What you were trying to do, and what got in the way
- A link to the page or section
- Your device, operating system and browser
- Any assistive technology you use, with its version if you know it
- A screenshot or recording, only if you're comfortable sharing one

You never need to share anything about your own functional diversity, only what went wrong. If you can't use GitHub, send me a private message on [LinkedIn](https://www.linkedin.com/in/marco-grimaldi29/) instead, starting it with **"Accessibility: AZ-305 BCDR Deep Dive"**.

## 🔄 What Happens Next

Barriers that stop you reading or moving around the notes come first, ahead of other site bugs and content suggestions. I maintain the site on my own, so fixes are best effort, as the [contributing guide](https://github.com/marcogrimaldi29/az-305-bcdr/blob/main/.github/CONTRIBUTING.md) explains. If a fix will take a while, I'll suggest a workaround on the issue where there is one.

---

*Last reviewed: December 10, 2026.*
