_This wiki is a Work In Progress and does not represent final functionality._

***

This wiki aims to be a comprehensive guide on how to use the Sheezy.Art website, but may not cover everything. If you'd like to contribute, please feel free to open a new [Documentation Update Issue](https://github.com/Sheezy-Art/sheezy-hub/issues/new?assignees=&labels=documentation&projects=&template=documentation-update.md&title=%5BDOCS%5D+Documentation+Update...).

# Index
- [Search](#search)
- [Content Editing](#content-editing)
- [Profile Blocks](#profile-blocks)
  - [Custom Content](#custom-content)
  - [Embed](#embed)

# Search

Sheezy's search engine utilises some common text patterns to make searching for data quick and painless. You can use the following formats to filter data:

| Format | Example | Effect |
|-|-|-|
| `<3` or `❤️` | | Will only show items that you have liked
| `@<username>` | `@dorfde` | Will show search items from this user. Can be used multiple times per search |
| `@<username>$<persona>` | `@thiccmurg$seth` | Will show search items from this persona. Can be used multiple times per search |
| `#<tag>` | `#cat` | Will show search items matching this tag. Can be used multiple times per search |

All of these formats can be negated by adding a `-` at the start of your search term.

For example - adding `-@nocaps` to your search will **exclude** items created by user 'nocaps'.

Likewise, adding `-<3` or `-❤️` will **exclude** items you have liked. A handy way to find new artwork!

# Content Editing

TODO

#### BBCode

Sheezy utilises a few familiar BBCode shortcuts in Markdown and HTML editors to make embedding key pieces of information easier. Supported tags are as follows:

| BBCode Tag | Example | Effect |
|-|-|-|
| `[<artwork-link>]` | `[https://sheezy.art/voidspacer/gallery/old-cerumo]` | Displays the linked artwork's thumbnail |
| `[@<username>$<persona>]` | `[@thiccmurg$larry]` | Displays a clickable profile photo linking to the specified user's persona, if it exists |
| `[@<username>]` | `[@DaxDoodles]` | Displays a clickable profile photo linking to the user's account, if it exists |

# Profile Blocks

Profile Blocks allow you to customise your profile by organising it into a grid of small containers that display various elements such as artwork thumbnails, user profile photos, awards, and even custom HTML.

Below is a list of all available profile block types.

### Custom Content

Custom Content Blocks allow you to create your own mini-site inside a block on your profile. They utilise a basic, sanitised version of HTML. JavaScript, form inputs and CSS Stylesheets are automatically removed upon save - though elements with the `style` attribute are still fully supported. You can also utilise [Tailwind CSS](https://tailwindcss.com) for styling if you like.

These blocks also support the [BBCode](#bbcode) shortcut format discussed in [Content Editing](#content-editing).

### Embed

The **Embed Block** allows you to embed content from other websites into a block on your profile. Typically embed blocks will support services that offer [oEmbed](https://oembed.com) functionality, though there are a few notable exceptions.

Currently supported services are as follows:
* [YouTube](https://youtube.com/)