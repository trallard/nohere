# no here 📍

A one-page site that explains why “here” makes terrible link text, using a friend who’s lost at a festival. Send [nohere.link](https://nohere.link/) to someone who writes “click here”, and they’ll get the problem and the fix without a lecture.

[![Preview of no here. The tagline says: please don’t use “here” as your link text. In a chat, one person asks “Where are you?”, Sam replies “I’m here!”, and they ask “Where?”](./og.png)](https://nohere.link/)

- **Practical:** before and after examples, plus three quick checks for your own links.
- **Honest about the rules:** it explains when a “here” link can still pass WCAG 2.4.4, and why it’s worth fixing anyway.
- **Light:** about 80 KB gzipped, including the font and illustrations.
- **Simple:** plain HTML and CSS, with no JavaScript, dependencies or build step.

## The fix, in short ✏️

Make the link text name the place it goes to:

```diff
- For the festival line-up, click [here](/line-up).
+ See the [festival line-up](/line-up).
```

## Preview it 👀

```sh
git clone https://github.com/trallard/nohere.git
cd nohere
python3 -m http.server
```

Then open <http://localhost:8000>. If you don’t have Python, open `index.html` in a browser instead.

## Contribute 💬

Spotted a mistake, or have a better example? [Open an issue on the no here repository](https://github.com/trallard/nohere/issues/new/choose).

The site should practise what it preaches, so before merging a change:

- **Try it out** with the keyboard, a screen reader and 400% zoom.
- **Check contrast** in both light and dark themes.
- **Keep example links as text** (`.eg`), so nobody lands on a link that goes nowhere.

## Deploy it 🚀

GitHub Pages serves the site from the root folder of the `main` branch, so pushing to `main` deploys it.
Ω
The `CNAME` file sets the custom domain. Keep it in the root folder.

## Credits 🎨
ΩΩ
- **Inspiration:** [no hello](https://nohello.net/en/), the site about not saying just “hello” in chat.
- **Colours:** [Purple Fro by DECODE](https://www.behance.net/gallery/244431961/PURPLE-FRO-TELEGRAM-MOBILE-APP).

## Licence 📄

- **Code:** [MIT License](./LICENSE).
- **Content and images:** [Creative Commons Attribution 4.0 (CC BY 4.0)](./LICENSE-CONTENT), credited to Tania Allard.
- **Font:** [Schibsted Grotesk](https://github.com/schibsted/schibsted-grotesk), under the [SIL Open Font License](./fonts/OFL.txt).
