# Open Items

Feature ideas for the [landing page](https://julvol.github.io/). The projects themselves have their own lists ([discgolfstats](https://github.com/julvol/discgolfstats/blob/main/docs/OPEN-ITEMS.md), [rezepte](https://github.com/julvol/rezepte/blob/main/docs/OPEN-ITEMS.md)). Tick an item off once it's done, and remove items that are no longer wanted.

Each item has a fixed number that stays the same when other items are added or removed. New items get the next free number (currently #5); numbers of removed items are not reused.

## Page

- [x] **#1 Favicon:** the dreifachpunkt logo (yellow with three purple squares) as the icon in the browser tab and on the home screen (iOS).
- [x] **#2 Project icons:** the app icon of each project in front of its name in the list, loaded from the project's own site so it stays up to date.
- [x] **#3 Link previews:** Open Graph tags (title, description, image), so a shared link to https://julvol.github.io/ shows a proper preview in messengers. The image (`icons/og-image.png`, 1200×630) shows the GitHub profile picture and the project icons; it is a static copy and has to be redrawn if they change.

## Site

- [x] **#4 Custom 404 page:** a `404.html` in the style of the landing page, with a link back to it and to the projects, for addresses on julvol.github.io that don't exist. Wrong addresses below /discgolfstats/ and /rezepte/ are not covered (GitHub's default page there).
