# Sendhour MCP tools

Every tool on `https://sendhour.com/mcp` that an assistant connected by signing in can use, with its read/write class. The server also sends MCP tool annotations (`readOnlyHint`, `destructiveHint`, `openWorldHint`) on every tool.

- **Read** tools only read. They change nothing.
- **Write** tools change the user's own Sendhour data (drafts, settings, notes) and nothing outside it.
- **Sensitive write** tools publish or send something to other people (a post, a public comment reply, a link a client opens), or remove something that can't be brought back. Ask the user before each call.

What a connection may do also depends on the level the user picks when signing in: read only, drafts only or full posting. A tool above that level is refused.

| Tool | Class | What it does |
|---|---|---|
| `list_accounts` | Read | The social accounts connected to this Sendhour workspace, with their ids. |
| `list_apps` | Read | The apps this Sendhour workspace markets, the main app first: id ("main" or app_…), name, link (store listing or website), niche category and how many connected accounts post for it. |
| `create_app` | Write | Add an app to the workspace, the way the user would in Analytics › Board › Add an app. |
| `update_app` | Write | Rename an app, or point it at another App Store, Google Play or website link (its icon and screenshots are read again). |
| `remove_app` | Sensitive write | Remove an app (not the main one). |
| `move_accounts_to_app` | Write | Say which app connected accounts post for. |
| `set_timezone` | Write | Set the workspace's time zone (an IANA name like Asia/Kolkata). |
| `hide_accounts_on_board` | Write | Leave accounts off the Analytics Board (a retired account, or a network the user does not track there), or show them again with hidden false. |
| `list_account_groups` | Read | The saved groups of accounts: id, name, account_ids and phone (true for a phone, as the Board shows it). |
| `save_account_group` | Write | Save a group of accounts under a name. |
| `delete_account_group` | Sensitive write | Delete a saved group of accounts. |
| `list_revenue_sources` | Read | The revenue sources connected to one app (workspace owners only): RevenueCat or Superwall projects (kind import) and payment providers (kind webhook, with webhook_url and whether it still waits for its secret). |
| `disconnect_revenue_source` | Sensitive write | Disconnect one revenue source from an app. |
| `upload_media_from_url` | Write | Download a photo or video from a public http(s) URL into Sendhour and return its media id. |
| `add_text_to_photo` | Write | Draws a heading and text on a photo already in Sendhour, the way Sendhour's studio draws slideshow slides, in the colours, box and place given (text colour, box colour and height can match another slideshow), and returns the new photo's media id (the original stays). |
| `schedule_post` | Sensitive write | Schedule a post (or publish it now) on one or more TikTok, YouTube, Instagram, Threads, Bluesky, X, LinkedIn or Pinterest accounts. |
| `create_draft` | Write | Create a draft for one account, which waits in Sendhour until the user reviews and confirms it; nothing is scheduled or published. |
| `list_posts` | Read | List posts in this workspace, newest scheduled time first. |
| `get_post` | Read | Get one post with its status, error and published URL. |
| `cancel_post` | Sensitive write | Cancel a draft or scheduled post that has not started publishing. |
| `update_post` | Sensitive write | Change a scheduled post that has not started publishing: its text, media, time or network settings. |
| `share_drafts_for_approval` | Sensitive write | Make a client approval link for one or more drafts (posts with status draft) and return its url. |
| `revoke_approval_link` | Sensitive write | Turn off a client approval link so it no longer opens. |
| `create_report_link` | Sensitive write | Make a client report link for one app and return its url (workspace owners only). |
| `list_report_links` | Read | The workspace's client report links, newest first (workspace owners only): id, url, app_id, app, client_name, status (active or revoked), created_at and revoked_at. |
| `revoke_report_link` | Sensitive write | Turn off a client report link so it no longer opens (workspace owners only). |
| `set_client_branding` | Write | Read or change the agency branding on the pages the user's clients open without an account: the monthly client report and the client approval page. |
| `search_viral` | Read | What is trending in the user's niche: Sendhour's viral library of public TikTok posts and YouTube Shorts that got far more views than their account usually gets (ratio = views ÷ the account's usual views), checked daily. |
| `list_niches` | Read | List the niches in Sendhour's viral library (slug, name and category) and the ones the viral search uses by default for this user (your_niches, from the category they picked when setting up Sendhour). |
| `list_watched_outliers` | Read | The rival TikTok accounts and YouTube channels the user watches in Sendhour (Watch accounts in the app), and their public posts that beat that account's usual views (ratio = views ÷ the account's usual views; shown at 2× usual or when the library counts the post as an outlier), newest first. |
| `watch_account` | Write | Start watching a rival TikTok account or YouTube channel for one of the user's apps, like Watch accounts in Sendhour. |
| `unwatch_account` | Write | Stop watching a rival account, by its id or handle. |
| `list_notes` | Read | The user's own notes and tags on the accounts they track (TikTok accounts and YouTube channels in the viral library or on Watch accounts). |
| `set_note` | Write | Write the user's own note and tags on one account they track (a TikTok account or YouTube channel in the viral library or one they watch). |
| `get_app_library` | Read | An app catalog: the apps on Apple's public United States top charts (top free, paid and grossing, overall and per category, read daily) plus the store listings this workspace follows. |
| `set_app_note` | Write | Write the user's own private note and tags on one app listing from the app catalog, as on an account: notes and tags replace, add_tags and remove_tags change tags one at a time, fields left out stay, empty notes with no tags deletes it. |
| `get_credits` | Read | The workspace's AI credit balance for Sendhour's studio: the plan's monthly credits (they expire at the end of each monthly period), extra credits (bought packs never expire, so their expires_at is null; credits given or refunded by Sendhour have an expiry date) and the monthly allowance. |
| `get_analytics` | Read | How the user's connected accounts and the posts published with Sendhour did over the last 7, 30 or 90 days: totals and per-account views, engagement (likes, comments, shares, saves, reposts), followers and posts published, with the previous period for comparison (null when there is no earlier data), plus the top posts by engagement with their lifetime stats. |
| `get_board` | Read | The Board from Sendhour's Analytics page: for today, yesterday, the last 7 or 30 days, or any day or range up to a year back, how many posts went out and how they did, per day, per app and per account. |
| `get_store_links` | Read | Each connected account's own App Store and Google Play link for one app, with a campaign token per account (campaign_token, like sh-tiktok-dailybrew), to put in that account's bio. |
| `set_store_provider_token` | Write | Save the App Store provider token an app's store links need (workspace owners only). |
| `set_store_page` | Write | Point one account's store link at a custom product page or a Play custom store listing (workspace owners only). |
| `list_videos` | Read | Every public video on the user's connected TikTok accounts posted in the last 7, 30 or 90 days, however it was posted (with Sendhour, in the TikTok app, or as an inbox draft finished on the phone), newest first, with lifetime views, likes, comments and shares and by_day: the stats as last seen on each day (UTC) since, to see which posts are still growing. |
| `list_comments` | Read | Recent comments on the user's YouTube and Bluesky accounts, newest first, from Sendhour's comment inbox (read about hourly; YouTube covers every video on the channel, the others the posts Sendhour published in the last 30 days). |
| `reply_to_comment` | Sensitive write | Posts a public reply under one comment, as the account it was left on (Bluesky only). |
| `get_slideshow` | Read | Without slideshow_id: the workspace's studio slideshows (made in the Sendhour app's studio or through this server), newest first. |
| `redraw_slide` | Write | Draw one finished slide of a studio slideshow again with Sendhour's current layout, free: its words kept below TikTok's top tabs, above a normal post's caption and clear of the like and share buttons, and an app slide's phone frame made again inside that area. |
| `create_slideshow` | Write | Makes a new photo slideshow from scratch in Sendhour's studio, the same as its Create page: Sendhour finds a real photo for each slide (it tries its own hand-picked photo library first, then live photo search) (or makes AI images, or uses the user's own photos), crops it to 9:16 and draws the slide's words on it. |
| `edit_slide_text` | Write | New words for one finished slide of a studio slideshow, where its text sits (position, for this slide only, e.g. |
| `translate_slideshow` | Write | A copy of a finished studio slideshow with its caption, hashtags and every slide's words in another language, drawn on the same pictures (one per market account, say). |
| `arrange_slide` | Write | Move one slide of a studio slideshow a place earlier or later, or remove it. |
| `delete_slideshow` | Sensitive write | Delete a studio slideshow from the workspace, like "Delete project" on its page in Sendhour. |
| `set_slideshow_fit` | Write | For a studio slideshow made from the user's own photos: every photo shows whole (fit whole: the whole picture, never cropped, on a blurred copy of itself) or fills the 9:16 slide (fit fill: the edges are cropped). |
| `find_slide_photos` | Read | Other real photos for one slide of a studio slideshow made with real photos (or from the user's own photos, once its slides are made): first the matching photos from Sendhour's own hand-picked photo library (library, best match first; free and not counted as a search), then live photo search results (photos) for the slide's own search words, other words (query), or photos like one of them (related, a pin_id). |
| `swap_slide_photo` | Write | Put another photo on one slide of a studio slideshow: from a slide photo search, a library_id from its library list or a pin_id and image from its photos; or the user's own photo (media_id, uploaded to Sendhour). |
| `make_slide_image` | Write | For a studio slideshow made from the user's own photos, once its slides are made: an AI image from the description in prompt goes on one slide, with that slide's words drawn over it, and is saved in the user's photos too. |
| `regenerate_slide` | Write | Make one AI-picture slide of a studio slideshow again, the same as the "Regenerate" button under that slide in the app: a new AI picture with the slide's words drawn on it. |
| `show_app_on_slide` | Write | Put the user's app on one finished slide of a studio slideshow, usually the last: one of its App Store or Google Play screenshots inside a phone frame on the brand colour, with the slide's words beside it (a few words) or above it. |
| `upcoming_occasions` | Read | Festivals, holidays, shopping days and awareness days coming up (Diwali, Black Friday, Christmas, Mother's Day), and the user's own dates (a launch, a store event, a sale), to plan posts around them. |
| `list_own_dates` | Read | The dates the user put on the Sendhour calendar for their apps: a feature launch, an App Store or Google Play in-app event, a sale. |
| `add_own_date` | Write | Put one of the user's own dates on the Sendhour calendar, next to the festivals: a feature launch, an App Store or Google Play in-app event, a sale. |
| `update_own_date` | Write | Change one of the user's own dates on the Sendhour calendar. |
| `delete_own_date` | Sensitive write | Take one of the user's own dates off the Sendhour calendar. |
