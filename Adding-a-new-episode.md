## Before you get started
* Make sure the new episode is set up on Buzzsprout.
* If you're adding a new video, make sure it's set up on YouTube.

## Updating the home page
### Podcast
1. Go to the episode page on Buzzsprout.
1. Press the _Embed this ONE episode_ link and then copy the embed code using the button.
1. Go to [_includes/podcast-embed.html](https://github.com/pglevy/mm4t-site/blob/master/_includes/podcast-embed.html) on GitHub.
1. Press the _Edit_ button (the pencil icon) to enter edit mode.
1. Replace all the existing embed code with the new embed by pasting it.
1. Add a short message (like _Updated to episode 20_) in the first text field in the _Commit changes_ section.
1. Press the _Commit changes_ button.

After a few minutes, you should be able to refresh the live Home page and see the new episode in the _Latest episode_ section.

### YouTube
1. Go to the episode page on YouTube.
1. Press the _Share_ button and then the _Embed_ button.
1. Copy the embed code using the button.
1. Go to [_includes/youtube-embed.html](https://github.com/pglevy/mm4t-site/blob/master/_includes/youtube-embed.html) on GitHub.
1. Press the _Edit_ button to enter edit mode.
1. Replace all the existing embed code with the new embed by pasting it.
1. Add a short message (like _Updated to episode 20_) in the first text field in the _Commit changes_ section.
1. Press the _Commit changes_ button.

After a few minutes, you should be able to refresh the live Home page and see the new episode in the _Latest video_ section.

### Updating the descriptions
1. Go to the [index file](https://github.com/pglevy/mm4t-site/blob/master/index.md).
1. Press the _Edit_ button.
1. Copy and paste the descriptions into the relevant _front matter_ sections. (Be sure to paste the content inside the double quotes.)
1. Save your changes.

## Updating the episodes page

1. Go to the [_posts](https://github.com/pglevy/mm4t-site/tree/master/_posts) folder.
1. Press the _Edit_ button for an existing episode and copy all the content.
1. Go back to _posts, click the _Add File_ button, and select _Create new file_.
1. Name the new file with just the date first, for example `2020-09-29.md`. (_Remember to include the .md file extension._)
1. Paste the content from the old file into the new file.
1. Replace the following content items with information from the new episode:
- Title
- External-url
- Date
- Description
- Embed code (This is the same embed code used on the home page.)
7. Copy the episode name "slug" from the embed code URL and add it to the file name. (You should end up with something like this: `2020-09-03-16-why-you-should-start-your-business-as-a-teen-pt-2.md`. Note the dash between the end of the date and the beginning of the episode name.)
1. Press the _Commit new file_ button.

After a few minutes, you should be able to refresh the live Episodes page and see the new episode at the top.

Note that if the episode date is in the future, the site will not display it by default.
