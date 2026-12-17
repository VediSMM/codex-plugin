# Immutable publication confirmation

Call `preflight_publication` before every publish or schedule action. Present the returned snapshot without silently changing copy, media, destinations, links, options, or time. If the snapshot includes `first_comment_media`, show the image IDs and their media-library SHA-256 hashes in the confirmation.

For VK community posts with 2–10 photos and no video, show the returned `vk_photo_layout` as a grid (`grid`) or a slideshow (`carousel`). A layout change requires a fresh preflight and confirmation.

Ask for an immediate confirmation that identifies the exact current snapshot and action. A previous “publish it,” approval of a draft, or confirmation for a different time is insufficient. On any material change or expired/consumed approval token, create a new preflight and ask again.

Pass the approval token only as a write input to the matching `publish_publication` or `schedule_publication` call. It is write-only: never quote it, save it, reuse it, or treat it as user confirmation.

For remote deletion, call `preflight_publication` with action `delete_everywhere`, present the exact deletion targets and all excluded targets and their safe reasons, and ask for a separate immediate confirmation before calling `delete_publication_everywhere`. Wait until the durable deletion job succeeds before preparing the replacement publication. Then obtain a fresh preflight for the replacement and ask for a second, separate immediate confirmation. Never reuse the delete approval token or infer publish approval from the deletion confirmation.

Tracked preflight includes the approved `tracking_plan`. Treat its targets and destination digests as immutable snapshot data. New MCP drafts use `shorten_links=true` and `add_source=true` by default; set both to `false` only for an explicit opt-out.

## VK community stories

Only on explicit request, set top-level `vk_story` to true in `get_publication_constraints` and `create_publication_draft` for a regular VK community post. The default is false. Show the value returned by `preflight_publication` and obtain confirmation for both the wall post and the linked story, including for scheduled posts. A changed choice requires fresh preflight and confirmation. Each successful wall post triggers a separate story using the first attachment (photo or MP4), or a text card without media. Check the story separately on failure. Never resend the wall post to retry a story.

Show `comments_disabled_for` (VK or OK) and any `vk_photo_crops` for a VK carousel in the review. Confirm the selected communities and the first attachment. Keep the story off for personal pages and standalone stories.

## VK community message button

Only on explicit request, pass `vk_message_button` as a top-level boolean to `get_publication_constraints` and `create_publication_draft`. Confirm the exact VK ID communities, enabled messages and 1–10 photos without video. Explain that the button opens each publishing community’s own chat. Check the returned flag on the draft and in `preflight_publication`. Show the button choice with the media and destinations before approval. If it changes, repeat preflight and obtain fresh approval. A warning about an unconfirmed button on a published post must never trigger a repost.

After publishing, check each target’s `vk_message_button_status` with `get_vk_delivery`. Report `confirmed` only if returned. For `unconfirmed`, share the existing wall URL and ask the author to check VK. Never resend the wall post for a missing button. Other destinations return `not_requested`.
