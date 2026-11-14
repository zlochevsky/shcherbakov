[Русская версия](CONTRIBUTING.ru.md)

# Contributing

Short working rules for the site: what to do and in what order. Why it is so and how it works is in the README
and in `docs/` (links at the items; most of `docs/` is in Russian). Who edits what and where is in the README,
"Who updates the site and how".

First what applies to everyone, then sections by subject (announcements, concerts, texts), and code and maintenance
at the end. A subject gets its section when it gets rules of its own.

## For everyone

- **No passwords, tokens or keys** in files, commands, letters or commit messages. The admin token comes only from
  an environment variable (`DIRECTUS_ADMIN_TOKEN=…`). The public build token (`config/_default/params.json.example`)
  is the exception: it is read-only and published on purpose.
- **When a change reaches the site.** Changes in Directus: with the scheduled build (twice a day), or right after
  running the workflow by hand (the Actions tab on GitHub, "Run workflow"). Changes in the repository: with the build
  after every save (commit).

## Events: announcements

An announcement is a line about an upcoming concert on the home page (the banner) and on the «Новости» page.
Announcements are kept in Directus, collection `announces`; the fields are in `docs/directus.md` («Все коллекции:
поля и связи»).

1. **The event.** A concert announcement is linked to an event (the `event` field): its text is then made from the
   event's fields, «Концерт Михаила Щербакова 20.12.2026 в 19:00: Москва, ДК МЭИ.» The event must have
   **a date and a town**, or Directus will not save an announcement without its own text. The event can be created
   right from the announcement form. Time (`time`), day or evening (`day_evening`), a duet with Mikhail Starodubtsev
   (`with_mls`), the place, state and country go into the text when filled. The event's status is `published`: it
   enters the concert catalogue by itself once its date has passed.
2. **Own text** (`text`, Markdown) when the generated one does not fit: several concerts in one line, a notice that
   is not about a concert. An announcement without an event needs its own text.
3. **Link** (`link`): the concert's page at the venue or organiser. With the generated text the town and place become
   the link, with own text the whole text does.
4. **When it is shown.** `publish_date`: from which day (required: an announcement without it is not shown);
   `expiry_date`: until which day inclusive (usually the concert day). An empty `expiry_date` means no end.
   Announcements are ordered by the event date, one without an event by its `expiry_date`.
5. **Status** `published`, otherwise the announcement is not shown. The build moves expired announcements to
   `archived` by itself; there is no need to delete them.
6. **A cancelled concert:** set the event's status to `cancelled`. The announcement is replaced by «Концерт 20.12.2026
   (Москва) отменён.» by itself, and the event does not enter the concert catalogue. Leave the announcement as it is.

An announcement appears on the site with the next build; for an urgent one, run the workflow by hand (see "For
everyone"). The date of «Новости» in the menu is the latest `publish_date` of the active announcements.

## Concerts: programme and photos

### Concert programme

- **The order of songs** is the `perfs.num` field: 1, 2, 3… within the event. The Flow «Auto perf id» numbers a new
  performance (next after the last), so songs are entered in programme order. To reorder what is already entered,
  change `num` of the performances (Content → Perfs, filtered by the event); numbers within an event must not repeat.

### Photos: uploading

Photos are kept in Directus file storage and linked to an event: the «Фотографии» field (`photos`) in the event form.
How it works: `docs/directus.md`, «Файлы и пресеты». Directus is not an archive: it gets a copy for publication,
not the original (owner's rules, 2026-11-12).

1. **Originals are not uploaded to Directus.** Master scans and full-size camera files are kept by the owner
   in a private archive (with backups). A photo sent by someone else is first saved there as it is.
2. **Limit: 3000 pixels on the long side**, JPEG at quality about 90; a file is usually 1–2 MB, at most 3 MB
   (Directus refuses files over 5 MB). A photo below the limit is uploaded as it is, not enlarged or recompressed.
3. **Orientation and framing are fixed before upload**, in the original: a mirrored scan is flipped, empty margins
   are cropped.
4. **File metadata** (scanner EXIF, camera data) need not be kept; GPS coordinates from phone photos are removed.
5. **One photo, one file:** no collages, frames or captions over the image.

How to shrink (ImageMagick; the original is untouched, the copy goes to the `web/` folder):

```
mkdir -p web && for f in *.jpg; do magick "$f" -resize '3000x3000>' -quality 90 -strip "web/$f"; done
```

`3000x3000>` shrinks only what is over the limit. Without the command line, any editor with export
("Save for web", "Resize") will do: long side 3000, quality 90.

### Photos: caption, author, source

Every file in Directus (File Library → the photo) has:

- **Title**: the caption in the gallery. A number like «01» does not count as a caption and is not shown.
- **Author**: who took the photo, as it should be credited on the site: «Иван Петров». The site shows
  «Фото: Иван Петров».
- **Source**: where the file comes from: «ВК, vk.com/…», «архив владельца». The site shows it in brackets after the
  author.

For a whole series, batch editing is easier: select the photos in File Library, press the pencil, fill the fields once.

### Photos: the cover

The cover of a concert in the catalogue is the **first** photo of the event. Directus makes a 3:4 copy of it itself
(preset `concert-cover`): it shrinks the photo to cover the frame completely and crops the rest around the centre.
A landscape photo loses its sides.

- **To change the cover**, drag another photo to the top of the «Фотографии» list in the event form (by the ⋮⋮ handle)
  and save. Nothing needs to be uploaded again.
- **If the crop cut off what matters**, give the photo a focal point: Directus crops around it instead of the centre.
  These are two file fields, `focal_point_x` and `focal_point_y`, in pixels of the file from the top left corner
  (the W×H size is on the file page, ⓘ panel). For example, a point a quarter of the height below the centre:
  x = W / 2, y = 0.75 × H. A landscape photo is cropped only at the sides, so only `x` matters. The image editor
  in Studio does not open at the moment (see «Открытые вопросы» in `docs/directus.md`), so an administrator writes
  the point through the API:

  ```
  curl -X PATCH "https://db.sch.com.ru/files/<file id>" \
    -H "Authorization: Bearer $DIRECTUS_ADMIN_TOKEN" -H "Content-Type: application/json" \
    -d '{"focal_point_x": 1500, "focal_point_y": 1387}'
  ```

- **A photo smaller than 648×864** is neither cropped nor enlarged: it is shown as it is.
- **Do not press «Save» in the image editor** after cropping or rotating: it overwrites the original on disk with no
  way back. To edit, use «Save as New File».

## Texts and music

Song texts, translations, articles and pages are edited in the editor on the site (`/admin/`, README: "Editing in the
browser") or in your clone of the repository. Page fields (front matter) are described in `docs/frontmatter.md`.

## Code and maintenance

### Directus

- **A new field the site should show** needs read permission for the build token first (the `PublicRead` policy,
  its list of fields), and only then the field in the query of the `layouts/partials/directus-*.html` partial. In the
  other order Directus refuses the whole query (403) and the build fails. Internal fields (editors' notes) are not
  added to `PublicRead`: the token is public. More: `docs/directus.md`, «Сторона Hugo в связке с БД Directus».
- **After changes to the data model or permissions**, run `DIRECTUS_ADMIN_TOKEN=… scripts/directus-schema.py --fetch`
  (schema snapshot, export of permissions and Flows, relation diagrams in `docs/directus.md`) and commit the result.
- **A change to the settings of a photo preset** (size, Fit, quality) needs the presets version raised in
  `scripts/photos-cache.py` (`PRESETS_VERSION`) and `layouts/partials/dx-photo.html` (`$presetsVersion`); otherwise
  the build takes the old copies from its cache. After the change, build the site locally first: Directus makes all
  copies anew and answers 503 for a while.

### Before committing

- **Bilingual pairs are edited together, in one commit:** `README.md` / `README.ru.md`, `CONTRIBUTING.md` /
  `CONTRIBUTING.ru.md`, `docs/frontmatter.md` / `docs/frontmatter.ru.md`.
- **The commit message** is one line about the change itself.
- **A test build:** `hugo --ignoreCache -d <temporary folder>`; without `--ignoreCache` Hugo takes Directus data from
  its cache for 10 minutes. The output should have no errors or warnings.
- **Checks:** `python3 scripts/check-links.py` (links to pages that do not exist yet) and
  `python3 scripts/check-separation.py` (the showcase / fan-club border, README: "Two sites in one").
- **Plans in `docs/*-plan.md`** keep only what is undecided: a finished item is removed, not marked done; what has
  become a rule moves here or to a reference document.
