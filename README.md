# Branching Narrative Site Theme (Source)

The default theme for [Ghost](http://github.com/tryghost/ghost/) edited for [branchingnarrative.co](https://branchingnarrative.co).

## Setup

Assuming no previous attempt to launch a ghost site, you will need to do the following to edit the theme locally.

### Prerequisites

> [!warning]
> Even if you have these installed, they may need to be updated. Ghost doesn't always fail gracefully and might leave artifacts from a failed run!

#### 1. [Install node.js](https://nodejs.org/en/download)

- Open the [Terminal](https://code.visualstudio.com/docs/terminal/basics). All commands will be run here. Any time there is `text that looks like this` it should be run in the terminal.
- Ensure the dropdowns have v26.15.1 LTS and your current operating system. Run the commands as listed.

> [!note]
> Sometimes you will run a command and it will fail. Generally, the error messages will give you a command to run that will fix the problem.

#### 2. Install pnpm: `npx get-pnpm`

### [Install Ghost CLI](https://docs.ghost.org/install/local): `npm install ghost-cli@latest -g`

Once installed, you can always run `ghost help` to see a list of available commands.

### Create the Root folder

1. Create a folder for Branching Narrative. The path to this folder will be referred to as **ROOT** but it will probably be more like /blah/branching-narrative/.
2. `cd ROOT`.

All commands should be executed from **ROOT**, unless otherwise noted.

### Create Local Ghost Site

1. `mkdir local-ghost`
2. `ghost install local --dir local-ghost`
3. Open http://localhost:2368/ghost in the browser.
4. Enter whatever you want into the sign-up form. (It's only on your computer anyways.)
5. You should then be able to see the site at `http://localhost:2368`

### Clone this theme

1. Click the green button that says **Code** on the top of this page.
2. In the dropdown, click **Open with Github Desktop**. This will open a new webpage.
3. Click the green download button on the new page and follow the instructions.
4. Return to this page when finished and click the **Code** button again to open the repo in Github Desktop.
5. Follow the prompts in the application.

The local path of the clone should be the path of the **ROOT** folder.

### Link theme and local Ghost install

The "true version" of the theme is in Source-BN, but the website only knows to render what's in local-ghost. Therefore, we need to create a symbolic link to bridge the two folders.

1. Ensure you are in the **ROOT** folder.
2. `ln -s Source-BN local-ghost/content/themes && ghost restart`.
3. Refresh `http://localhost:2368` to see the theme.

### Edit theme values

`code Source-BN/assets/css/screen.css`

Basic theme values are in the Variables section.

## Starting & Stopping Ghost

Ghost runs in a separate background process and remains running until you stop it or restart your computer. So you may find these commands useful for taming it:

    ghost stop to stop Ghost
    ghost start to start Ghost
    ghost log views logs
    ghost ls to list all running Ghost blogs

Run ghost help for a list of available commands, or explore the full Ghost-CLI documentation.

# Source

Ghost uses a simple templating language called [Handlebars](http://handlebarsjs.com/) for its themes.

This theme has lots of code comments to help explain what's going on just by reading the code. Once you feel comfortable with how everything works, we also have full [theme API documentation](https://ghost.org/docs/themes/) which explains every possible Handlebars helper and template.

**The main files are:**

- `default.hbs` - The parent template file, which includes your global header/footer
- `home.hbs` - The homepage
- `index.hbs` - The main template to generate a list of posts
- `post.hbs` - The template used to render individual posts
- `page.hbs` - Used for individual pages
- `tag.hbs` - Used for tag archives, eg. "all posts tagged with `news`"
- `author.hbs` - Used for author archives, eg. "all posts written by Jamie"

One neat trick is that you can also create custom one-off templates by adding the slug of a page to a template file. For example:

- `page-about.hbs` - Custom template for an `/about/` page
- `tag-news.hbs` - Custom template for `/tag/news/` archive
- `author-ali.hbs` - Custom template for `/author/ali/` archive

# Development

Source styles are compiled using Gulp/PostCSS to polyfill future CSS spec. You'll need [Node](https://nodejs.org/) and [pnpm](https://pnpm.io/). After that, from the theme's root directory:

```bash
# install dependencies
pnpm install

# run development server
pnpm dev
```

Now you can edit `/assets/css/` files, which will be compiled to `/assets/built/` automatically.

The `zip` Gulp task packages the theme files into `dist/<theme-name>.zip`, which you can then upload to your site.

```bash
# create .zip file
pnpm zip
```

# Publishing a release

Releases are shipped from an up-to-date, clean `main` branch in two steps. Before starting, configure `GST_TOKEN` with a GitHub token that can create releases in `TryGhost/Source`.

First bump the version. This updates `package.json`, then creates a commit and annotated `v<version>` git tag:

```bash
# pick one of: patch | minor | major (or an explicit version, e.g. 1.8.0)
pnpm version minor
```

Then run `ship`:

```bash
pnpm ship
```

`pnpm ship`:

1. Builds the theme zip and runs GScan.
2. Refuses to continue if the working tree is not clean after the build.
3. Pushes the version commit and tag.
4. Prompts for the minimum compatible Ghost version and creates a draft GitHub release with the generated changelog.

Review and publish the draft GitHub release after the command completes. The pushed theme tag, rather than the GitHub release, is what the next Ghost release uses when updating its bundled Source theme.

> [!NOTE]
> `pnpm version` requires an explicit version or bump type. Run it before `pnpm ship`; the ship command does not perform the bump itself.

# PostCSS Features Used

- Autoprefixer - Don't worry about writing browser prefixes of any kind, it's all done automatically with support for the latest 2 major versions of every browser.

# SVG Icons

Source uses inline SVG icons, included via Handlebars partials. You can find all icons inside `/partials/icons`. To use an icon just include the name of the relevant file, eg. To include the SVG icon in `/partials/icons/rss.hbs` - use `{{> "icons/rss"}}`.

You can add your own SVG icons in the same manner.

# Translations

Please see [@TryGhost/Themes/theme-translations/README.md](https://github.com/TryGhost/Themes/blob/main/packages/theme-translations/README.md) for how to build, edit, or contribute translations.

# Copyright & License

Copyright (c) 2013-2026 Ghost Foundation - Released under the [MIT license](LICENSE).
