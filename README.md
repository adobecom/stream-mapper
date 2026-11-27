# Stream block mapper...

## Environments
- Preview URL: https://main--stream-mapper--adobecom.aem.page/
- Live URL: https://main--stream-mapper--adobecom.aem.live/

## Preview configuration

Standalone previews read configuration from URL query parameters. Embedded previews
with `storeId` first request configuration from the parent using `STREAM_PREVIEW_PARAMS`.
If no accepted response arrives within 5 seconds, they fall back to the query parameters.
Late responses are ignored.

For example:
`/preview.html?storeId=example&operation=edit&source=da&contentUrl=adobecom/repo/page`

Query parameters include `operation` (defaults to `create`), `source`, `contentUrl`,
`target`, `targetUrl`, `pageUrl` (or `page_url`), `token`, `profileId` (or `profile_id`),
`collabId` (or `collab_id`), `preflightUrl`, `selectedPageBlock` and
`selectedPageBlockIndex` (comma-separated), `reviewId` (or `reviewid`), `startReview`
(or `startreview`), `inlineEditingAllowed`, and `collabRole`.
