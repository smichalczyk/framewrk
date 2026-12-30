<p align="center">
  <img src="icon.png" width="96" alt="">
</p>

<h1 align="center">Framewrk</h1>

<p align="center">
  Sync photos from Apple iCloud Photos, PhotoPrism and Immich to Aura, Nixplay and Skylight frames.<br>
  <a href="https://hangframewrk.io/">Website</a> ·
  <a href="https://hangframewrk.io/install.html">Install guides</a> ·
  <a href="https://github.com/smichalczyk/framewrk/discussions">Discussions</a>
</p>

---

Framewrk checks your selected libraries, picks the photos that match your rules, and pushes
them to Aura, Nixplay and Skylight frames at the right size and shape for each one. It
removes previously synced photos that no longer match a frame’s Collections. Changing Collections leaves direct sends in place.

It runs as one small container with a web console for setup, monitoring and logs.

---

## What’s new in 2.3

Select one or more library photos or direct sends and block them on specific
frames or everywhere. Browse Photos, Direct sends and full Set previews
without changing pages.

[Manage blocked photos](#blocking-photos) · [Read the 2.3.0 release notes](CHANGELOG.md#230)

## What’s new in 2.2

Send Collections and iPhone or iPad photos to Skylight frames. Preload a gift
before activation and review missing photos with optional inventory checks.

[Set up Skylight](#skylight-photo-frames) · [Read the 2.2.0 release notes](CHANGELOG.md#220)

## What’s new in 2.1

Save **People Groups** to reuse family and friends across Sets. Preview a Set
to see why a photo qualified or was left out, then compare results after
editing a filter. If a photo disappears from an Aura frame, review it in
**Photos → Removed or hidden** before allowing it back.

[Read the 2.1.0 release notes](CHANGELOG.md#210)

## What’s new in 2.0

Build a **Collection** for everyone who should get the same photos. Each **Set**
in it selects photos from one source. For example, combine a PhotoPrism search
for family weddings with an Apple Photos Shared Album. Assign that Collection to
all the Christmas gifts. Add a second Collection just to the kitchen frame.
Changing the wedding search updates every gift on the next sync.

Upgrading from 1.x? Back up your data directory. Open **The Wall** after the
update to review converted Collections and preview removals before resuming sync.

[How my brother got out of making one album and what changed since 1.3.11](CHANGELOG.md#200)

## Send directly from iPhone or iPad

[Join the iPhone & iPad public beta on TestFlight](https://testflight.apple.com/join/HZ7kN8k9).
Requires iOS/iPadOS 18+, your own Framewrk server over HTTPS, and an Aura, Nixplay or Skylight account with a configured destination. Server 1.3.3 or later is recommended. Skylight requires Framewrk 2.2 or later.
Direct sends work without a connected photo library.

Send feedback through TestFlight's **Send Beta Feedback** option. Include the app
build (in Settings), server version, device, OS, and steps to reproduce. For
sharing issues, include the photo count and the results in Recent and Direct sends.
Review attachments for private photos or credentials before sending.
[Setup and feedback guide](https://hangframewrk.io/install.html#send-directly-from-iphone-or-ipad).

Connect Aura, Nixplay or Skylight and configure a frame in the console, then connect the app to
your HTTPS server address using your console password. The app stores a
revocable device token in Keychain.

Choose up to 50 photos in the app, or select photos in Photos or another app
and choose **Share → Framewrk**. Pick the frames and send. Background uploads
continue after the sheet closes; **Recent** confirms when your server receives each photo.
Nixplay sends use configured albums and disclose other frames playing them.

Frame orientation rules apply. Direct photos stay on the frames independently
of library selection. The console’s
**Direct sends** page shows delivery history and orientation skips, and **Settings → Connected devices** revokes
a device. Framewrk keeps full images for retries for up to 7 days.
Direct-send previews stay with the delivery history. Allow at least 17 MiB request bodies through your HTTPS reverse proxy.


## Getting started

Nothing to configure before it starts. There is no config file to write and no
environment to set — one container, one folder, then everything else happens in
the console.

```bash
mkdir framewrk && cd framewrk
curl -O https://raw.githubusercontent.com/smichalczyk/framewrk/main/compose.yaml
docker compose up -d
```

Open `http://<host>:8770`.

On first start Framewrk prints an admin password to the container log:

```bash
docker compose logs | grep -A2 "Admin password"
```

Sign in with it and you are asked to choose your own. Set
`FRAMEWRK_ADMIN_PASSWORD` beforehand if you would rather pick it yourself —
either way the first sign-in requires a change.

Then, in the console:

1. **Sources** — connect PhotoPrism or Immich and press *Test connection*, or add Apple Photos as described below.
   For Immich, create an API key with asset read/download and album read access.
   Immich 3.1 or newer is required. Its optional star ratings drive the shared
   **Quality** rule: `0` disables rating filtering, while `1` through `5` select
   that rating and above. Enable ratings in **User Settings → Features → Rating**
   before assigning stars. Framewrk converts HEIC and HEIF photos from Immich
   to JPEG for delivery and skips videos in mixed albums.
2. **Collections**. Create a Collection and add one or more Sets to it.
3. **Frames**. Open **Accounts** to connect Aura, Nixplay or Skylight. Return to Frames and add a destination, select its model or image size and shape, then choose its Collections.
4. **The Wall**. Press *Sync now* or wait for the schedule.

### Collections

To copy a Collection, open its **⋮** menu and choose **Duplicate**. Rename
the copy or adjust its Sets, then choose **Save collection**. Explicit frame
assignments stay with the original. Frames following **All collections**
automatically include the saved copy.

Choose **New collection**, give it a name, then **Add Set** under a provider.
For example, combine PhotoPrism family photos taken in Portugal, an Immich
album tagged Boat and an Apple Shared Album. Duplicate a Set to vary one
filter independently using its actions menu. Use **Add include filter** to narrow
a Set by people, places or other metadata. Expand **Delivery limits** or Apple's
**Delivery limits per album** to cap incoming photos. **Photo retention** governs older
deliveries. Choose **Add Set** or **Apply** to update your draft, then **Save
collection** to publish those changes to subscribed frames at the next sync.

**Preview matches** shows the count and up to eight samples before frame
overrides, shape filters and retention. Select a count or **Explore results**
to browse the photos. Open a photo to see which rules it passed, why it was
left out and which facts the source could verify. **Edit filter** takes you
back to your draft. Run the preview again to compare counts and browse
**Added** and **Dropped**, even when the total stayed the same.

If a photo is missing, choose **Check a specific photo**. Search by filename
or paste a photo link from the connected PhotoPrism or Immich library.
Filename searches start with the preview and photos known to Framewrk.
You can request a slower library search. Apple Photos searches only the
selected albums, and some shared photos have no filename. From **Photos**,
open a photo and choose **Check against a Set** to check a saved Set.

A source can omit a photo before Framewrk sees it. Choose **Run deeper check**
to test individual conditions against the source. Large libraries and People
Groups can take time. **Cancel check** stops further searches after the current
request finishes. A preview never sends or removes photos. Results expire
after 30 minutes of inactivity and can also be cleared by a server restart
or heavy use. Save the Collection separately to keep edits.

- Within a Set, all include filters must match. Any selected album or tag can qualify.
  Choose Any, All or one person from each selected group. Name people in
  the library first. Give Immich's key permission to read people and tags.
- PhotoPrism searches titles and captions, labels, people, folders, moments,
  months and places. Use a two-letter country code such as PT. Immich searches
  descriptions, tags, people, absolute folder paths and places. Text searches
  use metadata. A boat without a matching description may still have a Boat label.
- Dates include both endpoints in the server's timezone. Apple exposes
  available libraries, albums and dates. All processing runs on the server.
- Set limits apply independently. Apple intake limits apply to each album.
  Each Set can specify retention days and a number of photos to keep.

#### People Groups

Open **Collections → People Groups → New People Group** to save a group such
as Grandkids. Choose named people separately in PhotoPrism and Immich.
Each Set uses only members in its library. The same name in two libraries
doesn't link the people. Apple Photos doesn't expose named people here.

Open **People** in a Set's include or exclude filters or in a source's
Collection exclusions. Choose groups and individual people together. Expand
a group's count to check its members. **Create People Group** saves a group
immediately and selects it in the current draft.

- **Any** matches someone from the combined list.
- **All** requires everyone in the combined list. Each person counts once.
- **At least one from each group** also requires every individual you chose
  separately. A child in both Grandkids and Cousins can satisfy both groups.
  Select Grandma individually to require her in the photo too.

Choose up to 100 distinct people per library filter. People restrictions use
the combined list. A people exclusion removes a photo only when its matching
rule is satisfied. Preview the Set to check the results.

Before changing a linked group's members, review which Collections and frames
use it. Changes apply at the next sync. Duplicate a group for an independent
selection. Remove all references before deleting it. If a person becomes
unavailable, Framewrk preserves existing deliveries from the affected source.
Edit the group to replace or remove the person, or restore library access.

#### Exclude photos

**Exclude filters** removes matches from one Set. For example, include a
person in family photos and exclude the Screenshots tag. A second Set can
still select a favorite screenshot. To exclude it from both Sets, add the
tag under **Collection exclusions** in the Collection editor for that source.
The Set editor shows inherited exclusions as a read-only summary and applies
them to previews. Configure each library separately. Another Collection or a copy in another library may still qualify.
Direct sends stay independent.

- A match in any exclusion removes a photo before limits. Albums and tags
  match any selection. Country, state and city describe one place. A date
  exclusion includes both endpoints and omits photos with unknown dates.
- With **People**, choose Any or All. To limit who appears in a PhotoPrism
  or Immich Set, open the People include filter and choose **Who else can
  appear?** With Alex and Sam selected, **Exactly one** accepts Alex alone or
  Sam alone. **Any combination** also accepts them together. Use All and
  **Only the selected group** to require both together. Framewrk checks
  searchable named people each sync. Hidden, unnamed, misidentified or
  unrecognized faces may still appear.
- For PhotoPrism, select **Exclude photos with no detected faces** under
  **Exclude filters** in a Set or under **Collection exclusions** for all
  PhotoPrism Sets in that Collection. Unnamed faces count. Photos where
  PhotoPrism missed every face are excluded, even if people are visible.
- In PhotoPrism, enable **Reject extra detected faces** to reject photos
  with more detected faces than matched selected people, including unnamed
  faces. Immich search can omit unassigned faces, so this option is unavailable
  there. Neither service can filter a face it failed to detect.
- Apple Photos supports dates for public and authenticated albums. Album
  exclusions require the same authenticated library for every comparison.
- **Preview matches** counts each removal once. Open **Inspect excluded
  matches** to see excluded samples and reasons. Save the Collection to
  apply changes. The next successful sync removes deliveries that no longer
  qualify through any assigned Collection before adding photos.
- If an exclusion cannot be verified, The Wall identifies the affected source.
  Its deliveries stay in place while other sources continue. A combined frame
  limit can defer the whole frame until the next successful check.

In **Frames**, select one or more Collections. **All collections** also
subscribes this frame to every future Collection. Anyone creating a Collection
should check which frames will receive it. A matching photo is delivered once
per destination by source ID, even if several Sets match. Copies in different
libraries can have different IDs. Direct sends remain independent.

Expand **Limits and retention overrides** to change an individual frame.
Blank inherits each Set's limit. Zero disables that limit. A positive number
replaces it across the combined selection. **Photos per batch** defaults to unlimited (0).
Sync reads the libraries first, then cleans up unmatched and expired photos
before uploading to any frame. A failed cleanup blocks uploads to that
destination. Newly delivered photos can trigger a final retention check.

If an edit changes a frame’s selection during sync, Framewrk stops using the
old selection. The Wall marks the earlier run as superseded and keeps its
completed counts. With syncing enabled, a new run reads the latest settings
after a short delay. Pausing sync holds the new run until you resume.

To delete a Collection, first change any explicit subscriptions.

When upgrading from 1.x, Framewrk saves a verified SQLite backup beside the database
before migration. Keep a separate backup of the data directory too. The database
contains private account information. Open **The Wall** to view the backup filename,
review the assigned Collections and **Preview changes**. Counts are estimates per
frame across all batches. If a library is unavailable, reconnect it in Sources
or adjust the Collection and preview again. Changes to assignments invalidate
the preview. Library sync waits for confirmation across restarts. Confirmation
resumes an enabled schedule and leaves a paused schedule paused.

On upgrade, existing selections become Collections. Frames sharing the global
selection share a default Collection. Frame-specific selections and direct
Apple rules become named Collections. Frames without an eligible configured
source are paused until assigned. Existing deliveries and history are preserved.

### Direct sends

Browse one card per file, with repeat sends grouped in its details. Sort by
date received or filename. Search by filename or filter by frame, date or
delivery status. **Needs attention** shows failed and unconfirmed deliveries.
The frame count shows successful deliveries. Open a photo to see skipped
destinations, check each attempt and retry when available.

Select photos to block them on specific frames or everywhere. **Blocked**
shows the scope and pending removals. Select photos there to unblock them.
**Select all loaded** selects every card loaded so far. Scrolling loads more
cards without adding them to the selection.

### Direct sends in Photos

**Current** and **History** include successfully delivered app photos marked **Direct send**.
Use the source filter to show only direct sends or filter by frame. A direct send to
multiple frames appears once with each destination in its details. The Direct sends
page still shows queued, failed and skipped attempts. Blocking a library photo leaves
a separate direct send of that photo alone. Direct-send previews stay with
their history. Previously expired previews remain unavailable.

### Blocking photos

In **Photos** or **Direct sends**, hover over a thumbnail and click the circle in its lower right
corner. Touchscreens show the circle automatically. Pick more photos, then
choose **Block** or **Unblock** in the floating bar. Use **Select all loaded**
to include every photo currently loaded. Press Escape or choose × to clear.
Scrolling loads more results in groups of 48. New results stay unselected.
**Load more** also works with a keyboard. Changing tabs, filters or sorting clears
the selection. You can also open a single photo and choose **Block photo**.

Choose **Selected frames** or **All frames** and check the affected destinations
before confirming. Filtering to one frame preselects it. Every screen playing a
shared Nixplay album sees changes to that album. An all-frames block covers
future frames and replaces individual blocks for that photo.

Blocks take effect immediately. The next full sync removes managed copies
across frames. Check **Sync now** before confirming to start a full sync
after saving. Paused frames wait until they resume. Check **Photos → Blocked**
for pending removals and retries. **History** records completed removals. A
library thumbnail can expire while its block remains active.

Open a blocked photo to change its scope, or select several to unblock together.
Removing a global block clears it everywhere. Photos can qualify on the next
sync if they still match. Inventory holds, exclusions and retention still apply.

Library blocks follow a photo’s ID across Collections. Originals and copies in
other libraries stay untouched. Set previews show delivery blocks separately.

Blocking a **Direct send** removes its managed copy and skips repeat sends of
the exact file to those frames. A different export can still be sent. Unblocking
lets you share the file again. Framewrk does not resend it automatically.
Select both copies if you want to block a library photo and a direct send.

### Skylight photo frames

1. Open **Frames → Accounts → Skylight**. Sign in with the gallery owner's account and enter the verification code if prompted. Framewrk renews the saved session automatically. If renewal fails, reconnect the same account.
2. Under **Frames → Add a frame → Skylight**, choose a photo frame or unactivated gift and assign Collections. Calendars are unsupported.
3. Choose a model or enter the screen dimensions. If the size is unknown, Framewrk uses Fit with a 1920-pixel long edge. Fit keeps the whole photo. Fill crops it to the screen.
4. Check the gallery in the Skylight app. Gift photos may wait for activation. A receipt confirms that Skylight accepted the photo. The website can show square thumbnails even when the full photo keeps its original shape.

Open **Skylight inventory** in the frame menu to run a manual check or turn on daily checks. Daily checks are off by default. Framewrk holds missing library photos for review under **Photos → Removed or hidden**. It cannot tell who removed a photo. Direct sends stay outside inventory checks and Collection cleanup.

Keep all of `/data` private and back it up together. Framewrk needs `/data/skylight.key` to decrypt the saved Skylight session.

### Photos removed or hidden in Aura

Open **Frames → Actions → Aura inventory** to check a frame or override the
daily check in **Settings → Aura inventory**. Automatic checks are on by
default and run while scheduled sync is enabled and idle. Direct sends are
outside these checks.

**Photos → Removed or hidden** shows library photos missing from each Aura
frame. Aura does not distinguish removal from hiding or identify who acted.
Framewrk waits an hour after upload and skips deliveries without reliable
asset IDs. An incomplete or empty listing leaves tracking unchanged.

The first complete check puts existing discrepancies up for review. After
Framewrk has seen a photo on the frame, a disappearance pauses delivery
immediately. A second complete check at least an hour later confirms the
absence. If at least ten deliveries and more than 10% of tracked assets
disappear together, they go to review instead.

Select deliveries and choose **Keep off frame** or **Allow again**. Allowing
a photo makes it eligible for the next sync if it still matches. Other frames
keep their own selections. Disabling checks preserves existing holds.
If the same Aura asset reappears, sync resumes tracking without uploading
it again when selection and retention allow it. Otherwise it stays on the
frame for review.

### Apple Photos

Framewrk syncs iCloud Photos on the server. Under **Sources → Apple Photos**,
choose either or both of these options.

- **Connect Apple Photos** uses one Apple Account per server. Use HTTPS on a
  trusted server. Allow iCloud web access and complete Apple's verification
  prompt if requested. In a set, choose from the personal library, shared
  library, Favorites and albums that Apple exposes to the account. Availability
  varies. Apple may ask for a new sign-in or device approval.
- **Add public album** accepts a permanent Public Website link from Shared
  Albums in the form `https://www.icloud.com/sharedalbum/#…`. Anyone with
  this link can view the album. Temporary sharing links are unsupported.

In **Collections**, add a Set under **Apple Photos**. Each selected album has two optional input filters.
**Days back** uses the date taken. **Photos per album** selects up to that
many of the newest matching stills before the frame shape filter. For example,
90 and 50 select the newest 50 photos taken in the last 90 days. Blank or
0 disables either limit. Undated photos are skipped when filtering by date.
The server saves Apple album names and selection IDs in the private session
directory. Opening the picker after 15 minutes refreshes the list in the
background. Choose **Refresh** to check sooner. The first load after connecting
may take a minute. Disconnecting clears the list and sync metadata.

For signed-in Shared Albums, Framewrk checks live counts and refreshes change
tags in the background. A changed count triggers an immediate refresh. A swap
that leaves the count unchanged can appear on the next sync after the background
check finishes. Apple album exclusions always wait for fresh tags. Missing or
expired indexes and failed background checks also trigger a live check.
Mixed libraries and explicit picker refreshes still use the full catalog.
A verified album index lasts at most 24 hours. It contains opaque item IDs,
dimensions, capture dates and page offsets. Download links are requested
only when needed. Other Apple libraries and public links use live listings.

Check **The Wall** for live retrieval progress or search **Logs** for
`Apple Photos` to see page counts, selection totals and deliveries.
The server checks complete listings and downloads still
images for delivery, including HEIC.
Explicit Aura reoptimization skips Apple photos.

Apple access uses unofficial web interfaces and may break when Apple changes
them. **Sources → Apple Photos** shows the last access check and Apple's
trust date when available. The Wall warns seven days before this date. Apple
may request verification sooner or renew trust. The date alone never stops sync.
Choose **Reconnect** to sign in again.

When private Apple access fails during discovery, the run shows as partial.
PhotoPrism, Immich and public Shared Albums can still deliver photos. Framewrk
preserves Apple photos and their matches during cleanup and retention. If a
frame has a combined photo limit across private Apple and other sources, new
deliveries to it wait until Framewrk can rank all its photos. A missing selected
album or incomplete listing still stops cleanup. After reconnecting, use
**Sync now** or wait for the next scheduled run.

Protect the data volume and backups. Public links are
stored in SQLite. Apple session files live in a private folder beside the
database. Disconnect removes the local session. The server does not save the
Apple password in its settings.

### Where you are running it

Step-by-step guides, each with the one thing that catches people out on that
platform:

| | |
|---|---|
| [Linux](https://hangframewrk.io/install.html#linux) | [macOS](https://hangframewrk.io/install.html#macos) · [Windows](https://hangframewrk.io/install.html#windows) |
| [Synology](https://hangframewrk.io/install.html#synology) | [QNAP](https://hangframewrk.io/install.html#qnap) |
| [Unraid](https://hangframewrk.io/install.html#unraid) | [TrueNAS SCALE](https://hangframewrk.io/install.html#truenas-scale) |

Images are published for `linux/amd64` and `linux/arm64`, on
[GHCR](https://github.com/users/smichalczyk/packages/container/package/framewrk) and
[Docker Hub](https://hub.docker.com/r/smichalczyk/framewrk).

### Updating

Stop Framewrk and back up the entire private data directory before upgrading.
Keep the previous image version handy. For a rollback, restore that backup with
the matching image. An older server may be unable to read a newer database.

After backing up, run the following in your Compose directory.

```bash
docker compose pull && docker compose up -d
```

For a 1.x upgrade, [open the upgrade guide](https://hangframewrk.io/install.html#upgrading-from-1x) and visit **The Wall** and review the converted Collections before
confirming library sync. If you restore only the database, reconnect Apple Photos.

---

## The console

| Screen | What it is for |
|---|---|
| **The wall** | Every frame with its latest delivery, a 30-day activity chart, and recent runs. Sync now and stop live here. |
| **Frames** | Connect Aura, Nixplay and Skylight under **Accounts**. Add, pause, configure and remove them across all three services. |
| **Photos** | Browse library photos and direct sends, filter by destination and manage blocks. |
| **Collections** | Combine Sets from one or more libraries and preview matches. |
| **Sources** | PhotoPrism, Immich and Apple Photos connections and Apple session health. |
| **Logs** | Everything Framewrk has done, kept across restarts. Filter by level, search, follow live, download. |
| **Settings** | Sync schedule and batch size, password, proxy, preview and log settings. |

### Photos and delivery history

Select a frame on **The Wall** or choose **View photos** in Frames.
**Current** shows tracked library deliveries and successful direct sends. A Nixplay destination is an
album, which can play on several screens. Framewrk cannot verify what a
vendor is displaying. The Direct sends page also shows unsuccessful attempts.

In **Photo details**, click the filename to open the original library in a
new tab. Immich opens the asset viewer. PhotoPrism shows the exact photo by
UID, even when multiple photos share a filename. Sign in to the library in
your browser if prompted. Apple Photos filenames remain plain text.

**History** includes current and past deliveries. The upgrade imports existing
records. Earlier removals cannot be recovered. When filtering by one frame, each thumbnail shows that destination,
and, for library photos, the Collection and Set. Open the photo for all
destinations, delivery times, matching Sets grouped by Collection and removal
reasons. Each successful sync refreshes the matching Collections and Sets
for each frame, even when nothing needs uploading. Existing photos keep their
delivery times. History shows the last known matches for removed photos.
Clearing tracking records ends tracking without confirming a vendor deletion.

Framewrk stores one small JPEG per source photo in `photo-previews/` beside
the database. Copies in different libraries have separate identities. Private
previews are generated from upload data or fetched in the background while
sync is idle. Unavailable previews leave the delivery record intact.
While backfill is pending, Photos shows progress across all tracked destinations,
including archived ones. Counts refresh every five seconds. The estimate uses
recent successful previews and excludes pauses for sync. Failed previews retry
automatically. The banner disappears when all previews are ready.
Back up the directory with the database to preserve historical images.

**Settings → Photo previews** controls how long library previews remain available
after the last tracked delivery ends. The default is 90 days. Zero expires
them immediately. Background maintenance removes expired files. Delivery
records and filenames remain searchable indefinitely.

### Nixplay works differently, and the console shows that

For Aura, Framewrk groups up to 25 photos at a time during library sync.
When several frames need the same photo in the same sync, Framewrk uploads
one copy for each distinct JPEG it prepares. Fit, Fill and frame resolution
still apply independently. Each frame has its own delivery record. Existing
deliveries stay in place.

Aura requests share one clock across syncs, direct sends and the console.
Requests start one second apart. Every ten consecutive successful responses
shorten that interval by 0.25 seconds, down to 0.5 seconds. A minute of
inactivity resets the faster pace. Server errors and timeouts slow requests
to two seconds apart. After a rate limit, Framewrk waits for Aura’s retry
time (or 15, 30, then 60 minutes if unspecified), resumes at two seconds
and keeps at least one second between requests for the next hour.

Nixplay puts an **album** in between. You upload into an album, and an album is
played by zero or more frames. Framewrk still shows you frames, and says which
album feeds each one:

```
Hallway Frame
1280px · Landscape only · 645 photos · synced 11 hours ago
Photos land in  PhotoPrism Sync    also playing on Kitchen Frame
```

From there you can **Change** which album a frame's photos land in, and see
**what else this frame plays**. An album shown on two frames appears under both,
because both screens exist. An album on no frame gets its own section, since
nothing you sync into it will reach a screen.

Nixplay's self-filling albums — Favourites, and the one fed by your frame's email
address — are not listed. They are not places a library can be synced into.

The Frames screen lists frames you have added, and nothing else. Everything on
your accounts is offered under *Add*, where you can also **Hide** one you never
want to see again — someone else's frame, or one in a room you do not sync.
*Check accounts* asks both vendors what is on them now; that never happens on
page load, because logging in again can invalidate the token a running sync is
using.

### Display names and gifts

Open **Frames → Edit** to give a frame a display name in Framewrk, including
the iOS app and share extension. Clear it to use the Aura, Nixplay or Skylight name again.
Unclaimed Aura gifts show the recipient when available. Slideshow gifts are labeled
separately. **Check accounts** suspends missing Aura frames until the same ID
returns. Forgetting a missing frame deletes its local settings and history.

### Photo framing

In **Frames**, choose **Fit** or **Fill** when adding or editing a frame.
**Fit** is the default and keeps the existing sizing behavior. The frame can
show bars or adjust the crop when the photo and screen have different shapes.
**Fill** center-crops each new photo on the server to the screen dimensions
without stretching it. It can cut off people near the edges. The original
in your library stays unchanged.

Choose the Aura model and, for a rotating model, the screen position. For a
manual size or Nixplay album, confirm the screen width and height in pixels.
One Nixplay album shares the same crop across all screens playing it.
**Shape** filters which photos qualify before cropping. Saving affects new
sync deliveries and new direct sends. Queued sends keep their original setting.

### Re-optimizing Aura photos

To replace existing library photos, choose **Re-optimize existing photos** in
the frame menu. Review the removal and replacement counts before confirming.
Framewrk first removes tracked library photos outside the current selection.
If a removal fails, replacements wait until cleanup succeeds. Framewrk fetches the source
again and waits for Aura to confirm each replacement before removing the old copy.
Older uploads with unknown sizes are included. Re-optimization supports PhotoPrism and Immich. Apple photos and direct mobile sends are skipped.
Replacing a photo can reset positioning, comments or reactions and can affect
copies shared outside Framewrk. Cancel from the dashboard. To resume after a
cancellation or rate limit, use the same menu. Completed replacements are skipped.

### Removing a frame

You are asked what should happen to the photos already on it:

- **Stop syncing, leave the photos** — they stay where they are, and the record
  of what was sent is kept. Add the frame back later and Framewrk resumes
  instead of re-uploading everything.
- **Stop syncing and delete the photos** — Aura removes every photo Framewrk put
  there. For Nixplay, this explicit action deletes the
  album, which takes every photo in it on every frame playing it. Either way you
  type the name first.

### Photo retention

Under **Frames**, add or edit one destination. **Retention days** measures time
since delivery. **Photos to keep** keeps the most recent deliveries across all
sources on this destination. A blank frame field follows each Set. Zero disables
that limit.

Sync checks every assigned Collection, including delivery limits and frame shape.
A tracked library photo that no longer qualifies is removed from the frame and can
return if it matches again. Batch size only controls upload pacing. Direct sends,
untracked photos and ambiguous older Aura IDs are protected.

If several frames share an Aura upload, Framewrk hides it from the slideshow
on each frame that drops it. It may still appear in the Aura app as hidden.
Framewrk deletes the asset when the last tracked frame drops it. Aura deletes
assets account-wide, so sharing outside Framewrk can affect other frames.

On a successful sync, either retention limit can remove older synced photos.
Frame retention includes earlier deliveries. Set retention applies to
deliveries matched to that rule during sync. A photo shared by several rules
stays while any active contributor keeps it, subject to frame overrides. For Nixplay this affects the destination album
and every screen playing it. Direct sends and unmanaged photos are excluded.
Framewrk remembers confirmed retention removals so the next sync skips those photos.
Increasing the limits does not restore them. Forgetting sync records also
clears this history.

---

## Configuration

Configuration lives in the database (`/data/sync.db`) and is edited in the
console. The environment is read **once**, on the first start, and copied in —
so an existing `.env` deployment keeps working with nothing to do. After that,
editing those variables has no effect and Framewrk says so in the log at boot.

To push `.env` values back into the database, start once with
`FRAMEWRK_RESEED_FROM_ENV=1`, then remove it.

These are always read from the environment:

| Variable | Default | What it does |
|---|---|---|
| `DB_PATH` | `/data/sync.db` | Database location |
| `FRAMEWRK_PORT` | `8770` | Console port |
| `FRAMEWRK_BIND` | `0.0.0.0` | Interface to listen on. `127.0.0.1` if only a local tunnel should reach it |
| `FRAMEWRK_ADMIN_PASSWORD` | — | Sets the first-run password instead of generating one |
| `FRAMEWRK_TRUST_PROXY` | off | Believe `X-Forwarded-*`. Turn on **only** behind a reverse proxy |
| `FRAMEWRK_WEB_DIST` | `/app/web/dist` | Built console location |

### Running behind a reverse proxy

Point the proxy at `http://<host>:8770` and turn on the reverse-proxy option in
**Settings → Access**. Leave it off otherwise: on a plain network, trusting
those headers would let anyone claim any address and slip past the sign-in
limit.

That setting governs two layers at once, and both matter:

- Flask gets `ProxyFix`, so `X-Forwarded-For` and `X-Forwarded-Proto` are
  believed — the sign-in limit counts per real client, and the session cookie
  is marked `Secure` on HTTPS.
- Waitress stops clearing `X-Forwarded-*`. With it clearing them, ProxyFix
  sees nothing, every request looks like it came from the proxy, and the
  sign-in limit locks out everyone at once instead of one attacker.

`ProxyFix` is configured for **exactly one** proxy hop. One nginx in front is
right. Add a second hop that appends to `X-Forwarded-For` — Cloudflare's proxy,
for instance — and Framewrk would read the CDN as the client; that needs
`x_for=2` in `app.py`.

A worked example, with Nginx Proxy Manager:

| Setting | Value |
|---|---|
| Domain | `framewrk.example.com` |
| Scheme / host / port | `http` · the Docker host · `8770` |
| Block common exploits | on |
| Cache assets | **off** — Framewrk sets its own headers, and caching on top serves a stale app after an update |
| Websockets | off (the console polls) |
| SSL | request a certificate, Force SSL on |

Nothing is needed in the Advanced tab: NPM's default already sends `Host`,
`X-Forwarded-For` and `X-Forwarded-Proto`.

DNS must resolve publicly **before** requesting a certificate. Let's Encrypt
allows only 5 failed validations per hostname per hour, and an NXDOMAIN burns
one each time — Nginx Proxy Manager reports every certbot failure as the same
opaque "Internal Error", so check the real reason with:

```bash
docker exec <npm-container> sh -c 'tail -40 /tmp/letsencrypt-log/letsencrypt.log'
```

Do not write into the proxy's ACME webroot by hand to test it. Certbot runs as
the proxy's own user (`PUID`/`PGID`), and a directory left behind by root makes
every future request fail with `PermissionError` — which looks identical from
the outside.

---

## How it works

```
PhotoPrism / Immich / Apple ──▶ scheduler ──▶ worker ──▶ Aura / Nixplay / Skylight
                            │            │
                            └── SQLite ──┘   settings · frames · what was sent · runs · logs
```

One process, a few threads: a scheduler that decides when to run, a single
worker so two syncs can never overlap, a log writer that batches to SQLite, and
the web server. The database and optional Apple session files live in `/data`.

Photos are matched on their source-specific ID, and destinations are tracked by
the vendor's own ID, so renaming a frame or an album in the Aura, Nixplay or Skylight app
is safe — Framewrk just adopts the new name.

## Notes

- Set **Photos per batch** under **Settings**. Zero means unlimited.
  While syncing is enabled, unfinished frames continue after a short pause.
- Framewrk adjusts Aura request spacing based on recent responses. If Aura rate-limits the
  account, the console shows the retry time. Library syncs and direct sends
  retry automatically and Nixplay can keep syncing.
- Service passwords are stored in the database in plain text, and the file is
  restricted to its owner. Encrypting them would not help: the container has to
  be able to read them to log in, so the key would sit next to the ciphertext.
  Keep `/data` as private as the rest of your appdata.
- The Aura, Nixplay and Skylight integrations use private app APIs, which they can change
  without warning.

## Support

Questions and "how do I" go in
[Discussions](https://github.com/smichalczyk/framewrk/discussions). Bugs go in
[Issues](https://github.com/smichalczyk/framewrk/issues) — include the version
from **Settings → About** and the relevant lines from **Logs**.

## Licence

Free to use, for as long as you like, on as many machines as you like. Not open
source: no resale, no redistribution, no modified copies passed on. See
[LICENSE](LICENSE).

This repository holds the documentation. The source is not public.

Framewrk is not affiliated with, endorsed by, or connected to Aura, Nixplay, Skylight,
PhotoPrism, Immich or Apple.

## Proxmox LXC preview

Install Framewrk directly in an unprivileged Debian 12 LXC, without Docker
or nesting. The preview targets Proxmox VE 8.4.21 and awaits real-host testing.
Run the guided installer from your Proxmox host Shell:

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/smichalczyk/framewrk/main/proxmox/create.sh)"
```

See [installation, updates, rollback and the tester checklist](proxmox/README.md).
Download the installer package and checksum from the
[latest release](https://github.com/smichalczyk/framewrk/releases/latest).
