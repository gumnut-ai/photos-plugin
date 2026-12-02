---
name: make-photo-book
description: Make a digital photo book, scrapbook, or keepsake page from a Gumnut Photos event, such as a trip, a birthday weekend, a wedding, or a reunion, with chapters for each part of the event and videos that play. Use when the user wants photos and videos from an event laid out as something to look through and share, rather than only gathered into an album.
---

# Make a photo book from an event

A photo book is an album with a story and an audience. The people who were
there will look for themselves, notice a repeated moment, and remember the
details. Most corrections users make come from three things: near-repeats,
missing or misnamed people, and captions that guess. Plan for those from the
start.

Find the event's photos with the build-event-album skill and judge individual
frames with the choose-best-photos skill. This skill covers what a book adds.

## Settle the audience and the scope

- **Who will see it.** A book shared with the guests has to represent every
  guest, uses first names by default, and leaves out anything only the family
  should see. Children's surnames are often uncertain (shared with one parent,
  both, or neither), so do not print full names unless the user asks.
- **What counts as the event.** Ask whether travel to and from belongs. Users
  often want it in the album but not in the book.

## Fill in what the event's photos are missing

A book places photos by time, scene, and people, so photos without that
information end up in the wrong chapter or nowhere at all. Photos shared by
other guests are the usual gap: messaging apps, screenshots, and some
exports remove the capture time and location, and the library then dates the
photo by when it arrived. Some of these land after the event and fall
outside a tight date window.

- **Find them.** Widen the date window well past the event, and look for
  photos with no camera details or location, file names from messaging apps,
  or capture times that sit on midnight or match the upload time.
- **Place them by what they share with the user's own photos.** The same
  people, clothes, and scenery are strong evidence of when and where a photo
  was taken. `search_assets` with `asset_id` finds look-alikes. A date in the
  file name is usually when the photo was received, so treat it as the
  latest possible capture date, not the capture date.
- **Write back what you can support, and say how sure you are.** Set capture
  time and location with `bulk_update_assets` when the evidence is good, and
  name the faces of people you can identify (see the tidy-people-and-faces
  skill). Tell the user which values are estimates. Never overwrite a value
  that came from the camera.
- **Ask before writing.** Changing dates, places, or names changes the
  library, not just the book, so confirm the scope of what to change.

## Shape the chapters around what happened

Split the event into chapters by activity, such as meals, outings, games, and
the evening, rather than by hour. Read the photos' descriptions and look at a
sample to find where one activity ends and the next begins. Fold a chapter of
only one to three photos into its neighbor unless it is a moment on its own.
Lead each chapter with its strongest photo and keep the rest in time order.

## Choose photos that each add something

- **One frame per moment, across the whole book.** Stacks catch bursts, but
  users also notice the same people in the same pose a minute later, a portrait
  of one child next to a group shot of the same scene, and two takes of a
  posed photo. Group candidates by capture time and the people in them, look
  at close calls side by side (`view_asset`), and keep one. Check the cover
  against the chapters too.
- **When suggesting additions, compare against what is already in the book**,
  not just against the same asset IDs. A different file of the same moment is
  not an addition.
- **Prefer video where photos struggle.** At night, indoors, or during fast
  action such as dancing, photos are often blurry and videos are sharp. Look
  at the event's videos before settling on blurry stills.

## Represent everyone

- **Count each person's appearances in the book, not the event.** List the
  chosen assets with `include=people` and compare the counts with the whole
  event. Guests who only appear in a group photo show up as zero or one.
- **Put the group photo in a place of honor**, often the cover, since it may
  be the only photo of some guests.
- **Show unnamed faces before building.** `list_people` with
  `name_filter=unnamed` and `album_id` shows faces Gumnut has not named. A face
  that keeps appearing in private settings, such as the rental, the campsite,
  or the evening gathering, is probably a guest. A face seen once at a public
  attraction is probably a stranger. Offer the user the recurring ones to name,
  then refresh the people counts.
- **Treat tags on videos and on distant figures with caution.** A child in a
  costume or a figure in the dark can carry the wrong name. Look before
  writing a name into a caption.

## Write captions from what the photos show

- **Read visible text.** T-shirts, game boxes, signs, cards, and menus name
  things exactly. "Granny Pants" from a game box beats "stretchy costumes"
  made up from the picture.
- **Do not add details the photos do not show**, such as where dinner was or
  what the children were looking for. Mark anything inferred and ask the user
  to confirm it, or leave it out.
- **Name a person only when you have checked the tag.** "One brave grown-up"
  is safe; a wrong name is not.

## Lay it out so nothing important gets cut

- **Never crop photos of people.** Fixed tiles with cover-style cropping cut
  off heads at some screen widths. Lay photos out in rows at their true aspect
  ratio and recompute the rows when the width changes. Keep sparse chapters to
  a few photos per row so a lone portrait photo does not fill the page.
- **Show the cover photo whole**, and put the title above or beside it rather
  than over faces.
- **Give every photo a stable reference** in its caption, such as chapter,
  time, and a short number. Users ask for changes by describing a photo, and
  chapter, time, and names alone can match two photos.

## Handle media for the host

Pages and documents often cannot load images from other sites. Download the
renditions you need from `asset_urls` (request `include=variants`) and ship
them with the book. A preview rendition of about 1200 pixels is plenty for a
screen.

Phone videos are large. Before embedding one, convert it to a widely playable
format at about 720 pixels on the short side, trim long clips to their best
20 to 30 seconds (look at frames from across the clip to choose), take a still
for the thumbnail, and load the video only when it is played. Say how long
each trimmed clip is so the user can ask for a different section.

## Keep the library in step

- When the user drops photos from the book as repeats or misses, offer to move
  them to trash with `trash_assets`, which can be undone with `restore_assets`.
  Do not trash photos you dropped on your own judgment without asking.
- When the user names people while reviewing, the book's names and counts
  change. Refresh them from the library rather than editing by hand.
