# Family Tree

Turn a photo of a family tree, or what you know about your family, into an interactive tree that you can explore, edit and share.

**[Open the site](https://samisaf.github.io/Family-Tree-Public/)**. There is nothing to install and no account to make. Choose **Try the example family** to look around first.

![The example family's tree: 47 invented people across eight generations](example-tree.webp)

## What you can do

- **Start from a photo or from scratch.** An AI proposes the names in a photo and how people are related. You check each one beside its place in the photo before it joins the family. Or type one name, and add parents, partners and children from there.
- **Explore.** Zoom, drag, and find anyone by any version of their name.
- **Show someone's line.** Play an animation that climbs to their oldest known ancestor, and save it as a video or a web page.
- **Share.** Save the whole tree as one web page for relatives. Details about people who may be living are left out unless you choose otherwise.
- **Take it elsewhere.** Save GEDCOM for other genealogy programs, or JSON.

The site works in English and Arabic, and has several styles to choose from.

## Before you start

**Your work is deleted unless you download it.** The site has no server, so your family is kept only in your own browser and goes when the browser clears its data. Choose **Download** after you make changes. To continue later or in another browser, choose **Open file…** and open the file you downloaded.

**Your family stays with you.** Nothing is uploaded, unless you have an AI read a photo. That photo then goes straight from your browser to Claude, Gemini or ChatGPT, with an API key of your own that the page forgets when it closes. The company bills your account there.

## Where the site comes from

This repository has only the finished site. It is built from a separate, private repository, which has:

- the source code, written in TypeScript with SvelteKit, and its tests
- a version that runs on your own computer, and keeps your families there as ordinary files instead of in a browser
- a version that runs as a Claude artifact
- a description of the family database, and instructions for having other AI agents read a photo

## Get in touch

If you are interested in the source code or the private repository, or have a question or an idea, [open an issue](https://github.com/samisaf/Family-Tree-Public/issues/new) or find me on GitHub as [@samisaf](https://github.com/samisaf). Issues are public, so please leave out details about your family.

<!-- The other files here are made by `npm run build:pages` in the private repository, so changes to them are lost with the next update. That build has no README.md or example-tree.webp, so an update that copies its files over these leaves both as they are. -->
