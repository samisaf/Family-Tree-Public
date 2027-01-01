# Family Tree

Turn a photo of a family tree, or what you know about your family, into an interactive tree that you can explore, edit and share.

**[Open the site](https://samisaf.github.io/Family-Tree-Public/)**. There is nothing to install and no account to make. Choose **Try the example family** to look around first.

![The example family's tree: 47 invented people across eight generations](example-tree.webp)

## What you can do

- **Start from a photo or from scratch.** An AI reads the names in a photo and how people are related, and the tree is there at once. You then check each name beside its place in the photo. Until you have, a dashed line around the person shows it. Or type one name, and add parents, partners and children from there.
- **Explore.** Zoom, drag, and find anyone by any version of their name.
- **Show someone's line.** Play an animation that climbs to their oldest known ancestor, and save it as a video or a web page.
- **Make a film with music.** Choose **Film with music** to tell the same line in one of six Arabic and Western styles: Damascene, Andalusian tiles, Astrolabe sky, Art Deco, Watercolor garden or Stained glass. Download it as an MP4 video, or as a small HTML page that plays in a browser. To emphasize others in the tree, mark them as important on their page, or add them in the film's options. The film then stops at them too.
- **Share one line.** Choose **Share Lineage**, then a person, to save their line as a video or a web page.
- **Share the family.** Choose **Share Family** to save the whole tree as one web page for relatives. Details about people who may be living are left out unless you choose otherwise.
- **Take it elsewhere.** Save GEDCOM for other genealogy programs, or JSON.

The site works in English and Arabic, and has several styles to choose from.

## Before you start

**Your work is deleted unless you download it.** The site has no server, so your family is kept only in your own browser and goes when the browser clears its data. Choose **Download** after you make changes. To continue later or in another browser, choose **Open file…** and open the file you downloaded.

**Your family stays with you.** Nothing is uploaded, unless you have an AI read a photo. That photo then goes straight from your browser to Claude, Gemini or ChatGPT, with an API key of your own that the page forgets when it closes. The company bills your account there.

## How it works

Everything in the large box happens inside your browser.

```mermaid
flowchart TD
  photo[Photo of a family tree]
  typed[What you know,<br>typed in]

  subgraph browser[" "]
    rules[Checks every change,<br>and can undo it]
    db[(family.db)]
    tree[Places everyone<br>and draws the tree]
    check{You check each name<br>beside the photo}
  end

  ai[Claude, Gemini<br>or ChatGPT]
  zip[Zip file on your device]
  out[Video, film or web page<br>for relatives]
  other[GEDCOM or JSON]

  photo -->|With your API key| ai
  ai -->|Names and links,<br>not checked yet| rules
  typed --> rules
  rules --> db
  db --> tree
  tree --> check
  check -->|Accept, correct or reject| rules
  tree --> out
  db --> other
  db <-->|Download,<br>or Open file…| zip
```

The app itself does what a server usually would: it runs the SQLite database in the page, and saves it in the browser's storage after each change.

## The database file

The download is a zip file with your photos and `family.db`, an SQLite database that holds one family. Any SQLite program can open it. These are its tables:

| Table | One row for each | Main columns |
| --- | --- | --- |
| `family_profile` | Family tree, so only one | `title`, `other_spellings`, `origin_place`, `languages`, `history`, `notes` |
| `person` | Person | `name`, `sex`, `birth_date`, `birth_place`, `death_date`, `death_place`, `notes`, `details`, `important` |
| `person_name` | Other version of someone's name | `person_id`, `name`, `kind`, `language` |
| `family` | Couple, or single known parent | `kind`, `start_date`, `end_date` |
| `family_partner` | Partner in a couple | `family_id`, `person_id` |
| `family_child` | Child of a couple | `family_id`, `person_id`, `link`, `birth_order` |
| `photo` | Photo | `title`, `original_file`, `work_file`, `width`, `height` |
| `reading` | Name or link that was read from a photo | `photo_id`, `kind`, `original_text`, `data`, `certainty`, `status`, `person_id` |
| `change_set` | Change you made | `at`, `summary`, `undone` |
| `change_log` | Table row that a change touched | `change_set_id`, `table_name`, `row_id`, `before`, `after` |

- A person appears once, even as a child in one couple and a parent in another. `family_partner` and `family_child` make those links.
- `link` says whether a child is `birth`, `adopted`, `step`, `foster` or `unknown`.
- Dates stay as you wrote them, such as `abt 1890`. Columns ending in `_earliest` and `_latest` hold the days they could mean, for sorting.
- One more table, `change_current`, is only used while a change is being saved.

You can also make a database yourself and open it here to look at. That needs only `person`, `family`, `family_partner` and `family_child`. **Guide** on the site has the commands that create them.

## Where the site comes from

This repository has only the finished site. It is built from a separate, private repository, which has:

- the source code, written in TypeScript with SvelteKit, and its tests
- a version that runs on your own computer, and keeps your families there as ordinary files instead of in a browser
- a version that runs as a Claude artifact
- a description of the family database, and instructions for having other AI agents read a photo

## Get in touch

If you are interested in the source code or the private repository, or have a question or an idea, [open an issue](https://github.com/samisaf/Family-Tree-Public/issues/new) or find me on GitHub as [@samisaf](https://github.com/samisaf). Issues are public, so please leave out details about your family.

<!-- The other files here are made by `npm run build:pages` in the private repository, so changes to them are lost with the next update. That build has no README.md or example-tree.webp, so an update that copies its files over these leaves both as they are. -->
