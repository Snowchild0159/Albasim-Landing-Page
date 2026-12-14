# شركة الباسم للسياحة والسفر

This Arabic landing page works without a build step. Open `index.html` in a browser to preview it.

## Add the page to GitHub

1. Create your repository at [github.com/new](https://github.com/new).
2. Extract this ZIP. Upload the contents to the root of the repository. Keep the `assets` folder intact beside `index.html` and `styles.css`.
3. Commit to `main`. If your branch has a different name, use it in the settings below.

## Publish the booking page from GitHub

[GitHub Pages limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits) restrict free hosting for sites focused on commercial transactions. This page directs visitors to WhatsApp for bookings. You can keep the code on GitHub and publish it through Cloudflare Pages.

1. Open [Cloudflare Workers & Pages](https://dash.cloudflare.com/). Choose **Create application** and continue to **Pages**.
2. Import your existing GitHub repository. Select the repository that contains this page.
3. Choose the settings below and deploy.

| Setting | Value |
|---|---|
| Production branch | `main` |
| Framework | None |
| Build command | `exit 0` |
| Build output directory | `.` (the repository root) |

After deployment, open the public address on your phone. Tap the orange button and check the WhatsApp business name and phone number. You can close the chat without sending a message. Changes you commit to the production branch will publish automatically.

[Cloudflare's static HTML guide](https://developers.cloudflare.com/pages/framework-guides/deploy-anything/) explains the setup.

## Update the page

- Edit the Arabic text and winter prices in `index.html`. Keep the prices in the accessible labels in sync. The original winter offers are USD 25 per person for Bursa and USD 20 per person for Sapanca and Maşukiye. Check availability and prices before each campaign.
- All contact links point to [WhatsApp](https://wa.me/message/FK5TT72LSDV6H1). To change the destination, replace every occurrence of the URL in `index.html`. Update the phone number in the header, footer and accessible label separately. The script uses the main booking link for taps elsewhere.
- When your public URL is known, use the full address of the hosted cover photo in `og:image` for social link previews.
- Change the colours, spacing and responsive layout in `styles.css`. The Alexandria font files and their SIL Open Font License are included in `assets`.
- The travel and vehicle images are illustrations generated for this page. Replace them with photos of your own tours or fleet using the same filenames if desired.
