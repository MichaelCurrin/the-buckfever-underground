# Editing site content

This guide is for updating the website without editing code.

## How the website is set up

- **Pages CMS** is the editing interface. Sign in at [Pages CMS](https://pagescms.org/) using an account that has access to the site. This platform is free to use and collabators can be added.
- **GitHub** stores the website's content and code - basically the content is stored in Markdown and HTML and rendered using Jekyll as a static site generator, there's no database (this gives us fast site performance and no risk of database hacking). When you save an edit in Pages CMS, it is saved to the site's GitHub repository. The GitHub repository is free but more for software engineers.
- **Netlify** builds and publishes the website automatically from GitHub. The site is served there as static HTML and media files. Netlify is used for configurating the build and publishing flow and debugging errors in logs if something goes wrong, so you can't edit content there. This service is free.
- **Afrihost** provides the friendly `thebuckfeverunderground.co.za` domain. All it does is point visitors to the website hosted on Netlify. This has a yearly and monthly cost, billed to a credit card. Toast has an account here and only configuration changes were needed initially (pointing it at Netlify) so you can't edit content here.

You do need permission to edit the site in Pages CMS. You do **not** need to sign into the others.

Note for analytics and SEO, we also have Google Analytics and Google Search Console setup through Google and you can be added there.

## Edit or add content

1. Open [Pages CMS](https://pagescms.org/) and sign in.
1. Select the Buckfever Underground site/repository.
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

## Check that the change is live

1. After saving, wait a few minutes for the automatic publish to finish.
1. Open [the website](https://thebuckfeverunderground.co.za/) in a new browser tab.
1. Go to the page or section you changed. For a new post or show, check the relevant list as well as the item itself.
1. Confirm the text, title, date, and any image look right. If you do not see the change, refresh the page and wait a little longer.

If the change still is not visible after several minutes, check that it was saved in Pages CMS and contact the person who manages the website. They can check the Netlify deploy for an error.

## If a change does not publish: check Netlify

Netlify builds the site whenever changes are saved. If a build fails, the new content will not appear on the live website. Further changes will not go live until the build problem is fixed and a later build succeeds.

1. If you have access to the site's Netlify account, open the site and check its **Deploys** or **Builds** list for the latest deploy.
1. Look for a failed deploy and open its build log or details. The error message may point to the problem.
1. A common cause is content that the site cannot process, for example a broken or incorrectly formatted link or image in the text.
1. If you do not have Netlify access, ask someone who does to check the failed deploy and share the error with the person who can correct the content.
1. After the problem is corrected, check Netlify again and confirm that a new deploy succeeds. Then check the live website.

## Adding images

When an image field is available, use it to choose or upload the image through Pages CMS. Use an image you have permission to publish, and give it a useful filename if prompted. Images managed through Pages CMS are stored with the site and appear under its images folder.

## Adding music

Create folder first.

Create album with Filename `index.md`.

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

Create song with Filename like format `01-song-title.md`. Make sure to add the track number so it is sorted correctly.


<iframe style="border: 0; width: 100%; height: 120px;" src="https://bandcamp.com/EmbeddedPlayer/album=2013979744/size=large/bgcol=ffffff/linkcol=0687f5/tracklist=false/artwork=small/transparent=true/" seamless><a href="https://buckfeverunderground.bandcamp.com/album/liewe-heiden">Liewe Heiden by THE BUCKFEVER UNDERGROUND</a></iframe>

## A few things to keep in mind

- Saving publishes the change to the live website after Netlify finishes its automatic build; there is no separate publish button in this process.
- You can make several changes in a row and save, they will just be queued up. Verify that the updated pages look as you intended and fix them up if need.
