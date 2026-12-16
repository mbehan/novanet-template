# NovaNet

Share everyday thoughts, photos, longer stories, links, videos, and code on a website you control. NovaNet brings the easy posting feel of social media to your own space on the web. Friends can visit your site or follow along in their favourite RSS reader.

**[Get the iOS app · Join the public beta](https://testflight.apple.com/join/9RnSC4ZP)** · **[Create your website](https://github.com/mbehan/novanet-template/generate)**

See NovaNet in the wild: **[mbehan.com](https://mbehan.com)** is Michael Behan's personal website, powered by NovaNet.

![A colourful NovaNet sample website with a personal profile, pastel post cards, a landscape photo, and a code snippet](.github/images/website-colourful.png)

## From an idea to your own website

The easiest way to get started is with the **NovaNet app for iPhone and iPad**. You'll need a GitHub account to store your website files; the app helps you create the site and publish it.

1. **[Join the public beta on TestFlight](https://testflight.apple.com/join/9RnSC4ZP)** and install NovaNet.
2. **Sign in to GitHub in the app**, then choose **Create on GitHub** to create your own repository from this template. Choose **GitHub Pages** for publishing to let the app set up hosting.
3. **Make it yours.** Add your name, bio, and profile photo, then choose colours and fonts to give your site its own personality.
4. **Write your first post.** Add your words and photos, preview, and publish. Share your website address with friends. GitHub Pages can take a little time to publish changes.

Prefer to create the repository here first? Choose **[Use this template → Create a new repository](https://github.com/mbehan/novanet-template/generate)**, then select that repository in the app. You can arrange hosting yourself using the guidance below.

<p align="center">
  <img src=".github/images/app-compose.png" width="32%" alt="Writing a new post in the NovaNet iPhone app, with preview and Post controls">
  &nbsp;&nbsp;
  <img src=".github/images/app-theme.png" width="32%" alt="NovaNet's theme editor, with a theme description and editable website colours">
</p>

*Write a post. Find your colours. Make the space feel like you. App screens show fictional sample content; beta features may evolve.*

## Room for whatever you want to share

- **A quick thought or a longer story.** Publish short updates, keep writing, or continue a thought in a thread.
- **Photos, videos, links, and code.** The website supports a mix of content, with captions and descriptions for media.
- **Your own look.** Change colours, fonts, post backgrounds, corners, interface wording, and profile details.
- **Easy to follow.** RSS and JSON feeds let readers keep up without creating an account on your website.
- **Files you own.** Your posts, pictures, and settings live in your repository. You can keep a copy, change hosts, or use another editor.

The website's content formats are broader than any one editor; the beta app may not edit every format.

<details>
<summary><strong>Prefer something quieter? See another look.</strong></summary>

![A quieter NovaNet sample website with neutral backgrounds, smaller corners, a photo gallery, and a link preview](.github/images/website-quiet.png)

*An earlier sample design using fictional content. The same configurable website can feel colourful and playful or light and quiet. Sample content and media are illustrative; your template starts with an empty feed.*

</details>

## Your site, wherever you want it

NovaNet is a complete static website: HTML, CSS, JavaScript, and your content. Host it with GitHub Pages, Cloudflare Pages, Netlify, your own server, or another static host. You can use your own domain.

For this template, publish the **repository root**, with **no build command**. Keep the website files and asset licence credits together. Set `site.url` in `config.json` to your public address, including any subpath, and prepare metadata and feeds whenever you change content or settings.

The app currently edits websites stored on **GitHub**. Those repositories can be deployed by another host; hosting elsewhere does not require using a different website format. The app does not currently open arbitrary hosted URLs or local folders for editing.

**You can use NovaNet without the app.** Use another compatible client or work directly with the files. Your published website runs independently of the app.

## Bring your own ideas, editor, or website

Want a different design altogether? You can build your own NovaNet-compatible website and use the app to manage its content, provided it meets the file contracts and a version the app supports. The current app also needs the complete website at a GitHub repository's root or in `site/`.

You can build another client too, including with help from a coding agent. Start with the **[versioned client specification](https://github.com/mbehan/NovaNet/blob/v0.9.0/CLIENT_APPLICATION_SPEC.md)** and **[configuration reference](https://github.com/mbehan/NovaNet/blob/v0.9.0/docs/configuration-reference.md)**. These describe posts, settings, media, metadata, feeds, and the website shell a compatible implementation needs to preserve. Give your agent those contracts and your website's `VERSION`, so its changes fit your site.

NovaNet's website format is independent of any particular app or hosting provider. Check the [app's compatibility guidance](https://github.com/mbehan/NovaNet-iOS#website-compatibility) before connecting a custom site.

## Updates and working with files

Your installed implementation version is in [`VERSION`](VERSION). Read the [release notes](https://github.com/mbehan/NovaNet/blob/main/CHANGELOG.md) and [update guide](https://github.com/mbehan/NovaNet/blob/main/UPDATING.md) before adopting a newer release. Preserve your posts, settings, media, and customised HTML, and complete any listed migrations.

Sites created with **Use this template** have their own Git history and use copy-based updates. Existing forks can keep their fork update workflow.

For developers and people who enjoy editing files:

- Edit `config.json` for settings and `posts.json` for ordered post content; keep personal media under `assets/site/`.
- Follow the [manual editing guide](https://github.com/mbehan/NovaNet/blob/v0.9.0/MANUAL_EDITING.md) to prepare metadata and feeds. Its `site/` paths refer to this repository's root.
- The optional Python helper lives in the [product repository](https://github.com/mbehan/NovaNet/tree/v0.9.0/scripts), rather than this template. From a matching product checkout, run `python3 scripts/update-site.py --site-dir /absolute/path/to/your-website` after editing content or settings.
- Preview locally with `python3 -m http.server 8000` from your website folder, then open `http://localhost:8000`.
- Shared website development, demos, and detailed documentation live in **[NovaNet](https://github.com/mbehan/NovaNet)**. Fork or clone that repository to work on the product itself.

## Credits

The NovaNet template is open source; see [LICENSE](LICENSE). Emoji artwork is by [OpenMoji](https://openmoji.org/), licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
