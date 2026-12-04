# Content editing guide
> Understand how the site is setup and how to make changes as a non-developer

## How the website is set up

### Platforms

- **Pages CMS** is the editing interface. Sign in at [Pages CMS](https://pagescms.org/) using an account that has access to the site. This platform is free to use and collabators can be added.
- **GitHub** stores the website's content and code - basically the content is stored in Markdown and HTML and rendered using Jekyll as a static site generator, there's no database (this gives us fast site performance and no risk of database hacking). When you save an edit in Pages CMS, it is saved to the site's GitHub repository. The GitHub repository is free but more for software engineers.
- **Netlify** builds and publishes the website automatically from GitHub. The site is served there as static HTML and media files. Netlify is used for configurating the build and publishing flow and debugging errors in logs if something goes wrong, so you can't edit content there. This service is free.
- **Afrihost** provides the friendly `thebuckfeverunderground.co.za` domain. All it does is point visitors to the website hosted on Netlify. This has a yearly and monthly cost, billed to a credit card. Toast has an account here and only configuration changes were needed initially (pointing it at Netlify) so you can't edit content here.

You do need permission to edit the site in Pages CMS. You do **not** need to sign into the others.

Note for analytics and SEO, we also have Google Analytics and Google Search Console setup through Google and you can be added there.

## Overview of making content

### Editing

1. Open [Pages CMS](https://pagescms.org/) and sign in.
1. Select the Buckfever Underground project.
1. Open the appropriate section:
   - **Pages**: existing pages such as About, Contact, Music, Merch, Shows, and Press.
   - **Posts**: news and articles.
   - **Shows**: individual upcoming or past show listings.
   - **Music**: albums and tracks.
   - **Press**: press coverage and reviews.
   - **Settings**: site-wide details such as the contact email and social media names. Be careful when changing settings.
1. Choose an existing item to update it, or use the option to add a new item in that section.
1. Enter or update the information. Fill in the available fields, such as the title, date, and main text. For a new item, use a clear title and check that the date is correct.
1. **Save** the changes in Pages CMS.
1. Wait a few minutes while Netlify builds and publishes the update. You can leave Pages CMS after saving.

### Testing published changes

1. After saving, wait a few minutes for the automatic publish to finish.
1. Open [the website](https://thebuckfeverunderground.co.za/) in a new browser tab.
1. Go to the page or section you changed. For a new post or show, check the relevant list as well as the item itself.
1. Confirm the text, title, date, and any image look right. If you do not see the change, refresh the page and wait a little longer.

If the change still is **not visible** after several minutes, check that it was saved in Pages CMS and contact Mike. They can check the Netlify deploy for an error.

## Adding images

When an image field is available, use it to choose or upload the image through Pages CMS. You can upload a large image and it will be resized before displayed to the user, if you use the approach below.

### Referencing images

Reference images like this:

```liquid
{% include image-resize.html path='/assets/images/albums/Liewe Heiden cover.jpeg' %}
```
The part at the start `/assets/images/` is fixed, the last part depends on the specific image.

By default, the image will link to the full size image. For albums, it is recommended to link to album on bandcamp. e.g.

```liquid
{% include image-resize.html path='/assets/images/albums/Liewe Heiden cover.jpeg' target='https://buckfeverunderground.bandcamp.com/album/liewe-heiden'
%}
```

## Referencing the site email

The contact email is stored in **Settings**. Reference the email like this:

```liquid
Email us at <{{ site.email }}>.
```

If editing in rich-text format, switch to Source first then edit it and switch back to rich-text.

## Adding shows

### Adding a phone number to a show listing

Format like this:

```markdown
Call John on [012 345 6789](tel:+27123456789).
```

## Adding music

> Editing existing albums works fine, but creating a new album is trickier so best to ask Mike.

Create folder first.

Create album with `Filename` as `index.md`.

Fill in Bandcamp info as:

1. Open the album page on Bandcamp.
1. choose **Share/Embed** to view the embed code.
1. Click the medium size format.
1. Copy the code and paste it in a text document somewhere.
1. Fill in the fields:

   | Field   | Description                                                         | Example                                     |
   | ------- | ------------------------------------------------------------------- | ------------------------------------------- |
   | `id`    | Number after `album=` in the embed URL.                             | `2013979744`                                |
   | `type`  | If it is a single album, enter `track`, otherwise leave this empty. | `track`                                     |
   | `name`  | Final part of the album URL after `/album/`.                        | `liewe-heiden`                              |
   | `title` | Album title and artist name from the embed link text.               | `Liewe Heiden by THE BUCKFEVER UNDERGROUND` |

For `production`, use a double empty line between paragraphs if you want it to be an empty line rather than just a new paragraph. This is just something specific to this field, not the rest of the site.

Create song with Filename like format `01-song-title.md`. Make sure to add the track number so it is sorted correctly.
