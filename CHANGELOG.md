# Changelog

## 2.3.0

### Photo blocking

- Select library photos and direct sends together in Photos and block delivery on specific frames or all current and future frames.
- Block a library photo across Collections without changing the original. Block a direct send separately to skip repeat sends of the same file. Unblocking allows a new send without resending automatically.
- An all-frames block replaces individual blocks. Lifting it clears the block everywhere. For Nixplay, removing a photo from a shared album affects every screen playing it.
- Review the affected destinations and managed copies before confirming. The next sync removes blocked copies across frames. Choose **Sync now** to start a full sync when you confirm. Paused frames wait until they resume.
- Review removal status, edit a block or unblock multiple photos under **Photos → Blocked**. Set previews show delivery blocks separately from filter matches.

### Photo galleries

- Browse **Direct sends** by date or filename, filter by frame or status, and block multiple photos at once. The frame count shows successful deliveries. Open a photo for skipped destinations, delivery attempts and retries.
- Find delivered app photos in **Photos → Current** and **History** with a Direct send badge and source filter.
- Keep direct-send previews with delivery history beyond 90 days. Previously expired previews remain unavailable.
- Scroll continuously through Photos and full Set previews, with a keyboard-accessible **Load more** button. **Select all loaded** leaves newly loaded photos unselected.

### Skylight

- Recheck the gallery when Skylight takes time to show a removal. This reduces stale entries in **Photos → Current** without repeating the delete request.

### Upgrading

Back up the complete `/data` directory before upgrading. This version adds a database migration for blocks and removal retries.

## 2.2.0

### Skylight photo frames

- Connect Skylight under **Frames → Accounts**. Send Collections to photo frames or preload a gift before activation. Skylight Calendars are unsupported.
- Send photos directly from an iPhone or iPad using the Framewrk app or the share sheet. No photo library connection is required for direct sends.
- Choose Fit or Fill and a model or custom resolution. When the screen size is unknown, Framewrk defaults to Fit with a 1920-pixel long edge.
- When several Skylight frames need the same JPEG during a Collection sync, Framewrk uploads it once and tracks delivery separately for each gallery.
- Run **Skylight inventory** manually or enable daily checks per frame. Review missing library photos in **Photos → Removed or hidden**. Daily checks are off by default.

Back up the entire `/data` directory before upgrading. After connecting Skylight, include `skylight.key` in every backup so Framewrk can read the saved session.

## 2.1.0

### Collections and People Groups

- Edit Collections, Sets and People Groups on full pages. Use breadcrumbs to return to your draft.
- Save named people from PhotoPrism and Immich as reusable People Groups. Combine groups with individuals, require someone from each group, and review which Collections and frames a change affects before saving.

### Aura inventory

- Check Aura frames daily or on demand. Review missing library deliveries in **Photos → Removed or hidden** and decide which frames may receive them again.

### Photo selection

- Exclude photos from one Set or every Set from a source in a Collection. Exclusions run before delivery limits. Existing selections keep their behavior by default.
- In PhotoPrism and Immich, choose exactly one selected person or a group made up of selected people. PhotoPrism can also reject extra detected faces, including unnamed ones. Immich search may omit unnamed faces.
- PhotoPrism can exclude photos with no detected faces. Unnamed faces count.
- Browse Set previews by outcome and open a photo to see which filters, exclusions and limits affected it. Compare added and dropped photos after editing a draft.
- Check a photo against a saved Set from Photos, or search by filename or PhotoPrism or Immich link in the preview. Run a deeper check when a source search leaves a photo out.
- If a source cannot verify a rule, Framewrk preserves its deliveries and reports a partial sync on The Wall.

### Library and sync improvements

- Click a filename in Photo details to open the exact photo in PhotoPrism or Immich.
- PhotoPrism checks fewer photos when verifying who appears alongside selected people.
- Framewrk checks signed-in Apple Shared Album counts each run and refreshes change tags in the background. A swap that keeps the same count may appear on the next sync. Album exclusions still require fresh verification.
- Nixplay verifies removals in batches and reuses upload connections.

### Container privacy and installation

- Container images now include only public project details in their build metadata. Framewrk checks both supported architectures for private metadata and credentials before publishing.
- Updated the Unraid listing, container descriptions and setup guides to list all three supported photo sources, including Apple iCloud Photos.

## 2.0.1

- Fixed HEIC and HEIF photo conversion from Immich to Aura and Nixplay. Framewrk now loads the decoder at startup, so you can sync these photos without configuring Apple Photos or customizing the Docker image.
- Framewrk skips videos in Immich albums and searches before downloading them. MP4 and MOV files no longer generate conversion warnings or count as failed photo deliveries.

Thank you to [@jraadd](https://github.com/smichalczyk/framewrk/issues/1) for reporting the HEIC and video failures on Aura, [@Tr4ansp0rter](https://github.com/smichalczyk/framewrk/discussions/3) for tracking down the decoder fix on Nixplay, and [@pepbill](https://github.com/smichalczyk/framewrk/discussions/3#discussioncomment-20017909) for testing the workaround and connecting the two reports. I’m thrilled you’re using Framewrk, and I really appreciate the time you took to help fix it.

## 2.0.0

### How my brother got out of making one album

For Christmas, I planned to give several family members Aura frames. My brother uses Framewrk too, so we’d each point our own Framewrk server at the same gifts. Our relatives would get a steady stream of fresh photos from both households.

Two things happened. First, I got tired of answering “Which photos go on this frame?” for every single frame. I wanted to pick the family photos once, send them to everyone on the Christmas list and still make an exception for one living room. That’s where Collections and Sets came from.

Then, at the eleventh hour, my brother objected to the work involved in making a family-friendly album in PhotoPrism. I remembered he already had exactly the right photos in an Apple Photos Shared Album.

So I did the sensible thing. To save my brother the trouble of making one album, I wrote an Apple Photos integration.

Et voilà, Framewrk 2.0.

### What changed since 1.3.11

- **Collections and Sets** let you decide what to share once. A Set selects photos from one source. A Collection groups Sets for an audience. Put a PhotoPrism wedding search and an Apple Shared Album in “Family”, then assign it to six frames. Add a separate “Our favorites” Collection just to the kitchen. Edit “Family” once and all six pick up the change. Each frame gets a matching source photo once, even when several Sets or Collections include it.
- **More control over selection.** Preview matches, duplicate a Set or Collection and combine filters such as people, places, dates, tags and ratings where supported. Choose whether any or all selected people must appear. Limit incoming photos separately from how long you keep deliveries. Override limits per frame. Frames can also follow all current and future Collections.
- **Apple Photos.** Connect an Apple Account on your server or use a Shared Album’s permanent public link. Anyone with that link can view the album. Set a date window and photo count per album. Framewrk handles large albums in pages and reuses verified album indexes. If sign-in expires, The Wall prompts you to reconnect. Existing Apple deliveries stay protected while other sources continue.
- **Photos shows what went where.** Browse each current library photo once, see the matching Collections and Sets on each frame, or search delivery history. Missing thumbnails fill in after upgrade with progress by source. Previews default to 90 days after the last removal. Change that in Settings without losing delivery history.
- **Frame setup and sizing.** Manage Aura and Nixplay under Frames → Accounts. Choose Fit to preserve the whole image or Fill to center-crop to the screen. The choice applies to new deliveries. Aura re-optimization can replace existing PhotoPrism and Immich deliveries. It skips Apple Photos and direct sends.
- **Sync and cleanup.** Framewrk checks for unmatched or expired deliveries before uploading or re-optimizing. Direct sends stay independent. With sync enabled, changing the selection mid-run schedules another pass using the new settings. New installations default to unlimited photos per batch.
- **Aura performance and progress.** Framewrk batches transfers, reuses identical uploads across compatible frames and adjusts its pace as Aura responds. It checks delivery identities before removal and flags older records it cannot safely remove. The Wall uses friendly frame names and reports confirmed deliveries separately from upload work.

### Upgrading from 1.x

Back up your private data directory before updating. Framewrk also creates and verifies a database backup before converting the old rules. Frames that shared the global selection share a default Collection. Frame-specific selections get their own Collections. Frames without an eligible source wait for an assignment. Existing delivery records carry over.

Open **The Wall** to review the wizard’s assignments. Choose **Preview changes** and check additions and removals for each frame, especially gifts. If a count looks wrong, edit the Collection or frame and preview again. Library sync waits for confirmation, even after a restart. A paused schedule stays paused. Fresh installations skip this review.

## 1.3.11

This release includes all server updates since 1.3.4. Upgrading keeps your existing frame settings and photos. Back up the Framewrk database before upgrading.

### Frame setup and photo sizing

- Pick your Aura model in **Frames → Edit**. Framewrk sizes new PhotoPrism, Immich and mobile uploads for the display, preserves the photo’s proportions and leaves cropping to Aura. The list includes historical models and the Parker and Carver Stone Collection.
- Changing the model or manual size affects future uploads only. To replace existing library photos, open the frame menu and choose **Re-optimize existing photos**. Review the count and confirm. Older uploads with unknown sizes are included. Direct mobile sends stay untouched.
- Framewrk waits for Aura to confirm each replacement before removing the old copy. Replacing photos can reset positioning, comments or reactions and can affect copies shared outside Framewrk. You can cancel from the dashboard and resume from the frame menu. Completed replacements are skipped.

### Sync and recovery

- Each frame gets its own batch limit. While scheduled syncing is enabled, unfinished frames continue automatically after a short pause. Frames share matching downloads and resized copies. Run history now records per-frame counts.
- Framewrk spaces Aura API requests at least one second apart and avoids a duplicate selection request. Large uploads may take longer. If Aura returns HTTP 429, the console shows when requests can resume. Framewrk honors Aura’s retry time or backs off for 15, 30 and then 60 minutes.
- Scheduled library syncs and direct sends retry automatically after a cooldown. Nixplay can keep syncing during the pause. If a manual re-optimization hits the limit, resume it from the frame menu after the cooldown.

### Names, gifts and account changes

- Set a display name for an Aura or Nixplay frame in Framewrk. The web console, iOS app and share extension use it without renaming the frame or album at the provider. Clear it to follow the provider’s name again.
- Unclaimed Aura gifts show the recipient’s name when available. Slideshow gifts have a separate label.
- A successful account check or sync suspends missing Aura frames. Their settings and history return if the same frame ID reappears. You can also forget a missing frame locally without deleting photos from Aura.
- Fixed the mobile Safari keyboard closing during frame edits, refreshed the console and installation icons, and updated the About screen.

### Companion app

The separately distributed iOS beta also received an updated icon and a Send button that stays visible as you scroll. It aligns with the destination list on wider screens and centers on compact screens. Updating the server does not install a new iOS build.

## 1.3.4

- Speed up Aura uploads by removing unnecessary queue waits and fixed pauses. A repeat test of 15 photos across 69 frame deliveries completed in 59 seconds, down from 8 minutes 27 seconds; results depend on your library and connection.
- Upload to Aura and Nixplay concurrently while keeping requests within each service ordered and memory use bounded.
- Give each Framewrk installation its own persistent Aura device identity, preventing repeated authentication failures caused by a shared device identifier.
- Confirm Aura registers each uploaded asset before recording delivery, and improve authentication diagnostics without exposing credentials.
- Preserve cancellation, retry, and per-frame delivery tracking during concurrent uploads.

## 1.3.3

- Group Direct sends by delivery outcome, showing each frame once and explaining orientation skips with concise landscape-only or portrait-only labels.
- Open the Framewrk iPhone and iPad public beta: [Join on TestFlight](https://testflight.apple.com/join/HZ7kN8k9). Requires iOS/iPadOS 18+, your own Framewrk server over HTTPS, and an Aura or Nixplay account with a configured destination. PhotoPrism and Immich are optional for direct sends.
- Add beta setup requirements and feedback instructions to the website and public documentation.

## 1.3.2

- Identify Direct sends by their destination frames instead of photo filenames, and label the received time.

## 1.3.1

- Use the selected PhotoPrism primary image for library sync, preventing another file in a JPEG/RAW stack from supplying a developed RAW preview.

- Remove individual synced photos from Nixplay albums when they no longer match source or orientation rules. Existing uploads without remote IDs are supported.
- Verify removal before clearing tracking records, and preserve records when Nixplay returns an invalid listing or does not remove the photo.
- Correct removal support descriptions in the console, documentation, and website.

## 1.3.0

- Reuse service connections and resized images across bounded direct-send
  batches. Independent frame services can transfer concurrently, with ordered
  uploads within each service and the existing duplicate/retry protections.
- Enforce each frame's portrait/landscape rules for direct uploads, including
  EXIF rotation. Show skipped destinations in the server console.
- Add an optional, isolated review account with simulated destinations. It uses
  real server authentication, photo ingestion, resizing, previews, and durable
  jobs, without forwarding review photos to frame services.
- Simplify iOS Recent to confirm server receipt, remove filenames and per-frame
  delivery controls, and add optional account usernames. Add Select all and
  Deselect all to the app and Share Extension.

## 1.2.0

- Add direct photo uploads to Aura and Nixplay without a photo library. Durable
  jobs, per-frame delivery status, retry handling, and duplicate protection keep
  explicit sends independent of PhotoPrism and Immich cleanup.
- Add the Framewrk iPhone/iPad app and Photos Share Extension, with background
  uploads, frame selection, delivery history, and secure device tokens.
- Add Direct sends and connected devices to the console. Include direct photos
  in Wall previews and counts, and support revoking a phone without changing
  frame-service credentials.
- Bound uploaded image size, queue storage, image retention, and vendor request
  timeouts. Disclose Nixplay albums shared by multiple frames.

## 1.1.2

- Fix Sync Now sometimes showing no progress or feedback at all. The status
  the console polls now flips to "running" the instant the sync worker
  claims the job, instead of after its first database write, so a poll
  right after clicking can no longer land in between and fall back to a
  slow refresh for the rest of the run.
- Fix the dashboard not refreshing after clicking Sync Now when there was
  nothing new to sync. The Wall, Frames, and run history now update
  reliably even when a sync completes very quickly.

## 1.1.1

- Restore the browser CSRF cookie whenever an authenticated console session is
  loaded. Reloading now repairs a stale sign-in token after an update instead
  of rejecting actions with an expired-request message.

## 1.1.0

- Add Immich as a photo source alongside PhotoPrism. Configure its URL and API
  key in the console, then use either source or both at once.
- Support Immich 3.1 and newer; refuse unsupported older servers before a sync
  starts.
- Apply the shared Quality rule to Immich's optional star rating. Enable it in
  Immich under **User Settings → Features → Rating**; `0` disables the rating
  filter and `1` through `5` select that rating and above.
- Resize one downloaded Immich original for every frame size that needs it,
  reducing repeat downloads during a sync.
