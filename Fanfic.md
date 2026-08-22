# Fanfic

Apogee treats a fic EPUB (an Archive of Our Own download, or one made with FanFicFare) like any other ebook, plus a few things fic needs that novels don't. Everything here works from build 278.

## Adding a fic

Share the EPUB from Safari, Files or Mail and choose Apogee, or use Add Book in the Library. The confirm screen shows the title, author, series and summary from the file. See [[Importing books|Importing-books]] for the basics.

A fic with no cover gets a generated one: the title and author in the app's warm brown and gold, the chapter count along the bottom, and a folded corner when the fic isn't finished yet. The count and the corner come from the "Chapters: 14/20" line in the file.

## Updating a fic with new chapters

Share a newer download of a fic you already have and Apogee offers to update it in place instead of making a duplicate. The update card shows a bar with the chapters you have and the chapters the new file adds.

Update carries over your reading position, highlights, bookmarks, shelves, rating, tags, reading status and personal note, and your custom fields (below). You can keep your current cover or take the new one, side by side. When it's done, Continue reading opens at the first new chapter. If the old copy was downloaded, the app drops it and downloads the new file so you're never reading the stale one.

## Source URL, fandom and chapters as fields

BookOrbit lets you define your own metadata fields (Custom metadata, on the server). Apogee shows them in a Details section on the book page and lets you edit them in Edit Metadata. A URL field is tappable and opens in the app's browser, and the book's ••• menu gets an "Open Source URL" shortcut when there's one link.

When you import or update a fic, Apogee reads the fic's preface and fills three fields if your library has them:

| Field name on the server | Type | What goes in |
|---|---|---|
| Source URL | URL | The work's archiveofourown.org address |
| Fandom | Text | The fandom list, as the fic names it |
| Chapters | Text | The chapter count the way AO3 writes it: 14/20, or 15/? for a work in progress |

Create those three fields on your BookOrbit server with exactly those names and enable them for the library that holds your fic. The app only fills fields that already exist; it never creates any. Libraries without them see no change.

A Fandom with several names shows one per line on the book page.

## Series

A fic series shows up under Browse, then Series, and on the series page you'll see how many of its works you've read (Read 4 of 12). Where the server knows a series is missing numbered entries it lists them as greyed placeholders, if you turn on Settings, then Library, then Show books the server is missing.

## Read Aloud

Read Aloud works on fic like any ebook, and flows between paragraphs without pausing. See [[Reading ebooks|Reading-ebooks]].
