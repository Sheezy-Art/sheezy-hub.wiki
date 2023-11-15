_This wiki is a Work In Progress and does not represent final functionality._

***

This wiki aims to be a comprehensive guide on how to use the Sheezy.Art website, but may not cover everything. If you'd like to contribute, please feel free to open a new [Documentation Update Issue](https://github.com/Sheezy-Art/sheezy-hub/issues/new?assignees=&labels=documentation&projects=&template=documentation-update.md&title=%5BDOCS%5D+Documentation+Update...).

# Index
- [Profile Blocks](#profile-blocks)
  - [Custom Content](#custom-content)
  - [Embed](#embed)

# Profile Blocks

Profile Blocks allow you to customise your profile by organising it into a grid of small containers that display various elements such as artwork thumbnails, user profile photos, awards, and even custom HTML.

Below is a list of all available profile block types.

### Custom Content

Custom Content Blocks allow you to create your own mini-site inside a block on your profile. They utilise a basic, sanitised version of HTML. JavaScript, form inputs and CSS Stylesheets are automatically removed upon save - though elements with the `style` attribute are still fully supported. You can also utilise [Tailwind CSS](https://tailwindcss.com) for styling if you like.

### Embed

The **Embed Block** allows you to embed content from other websites into a block on your profile. Typically embed blocks will support services that offer [oEmbed](https://oembed.com) functionality, though there are a few notable exceptions.

Currently supported services are as follows:
* [YouTube](https://youtube.com/)