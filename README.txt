KashurStb for Cloudflare Pages

Upload the ZIP as-is to a Cloudflare Pages Direct Upload project. The
website is at the deployment root. No build step, bindings or API keys
are needed. You can also extract the ZIP and serve the directory over HTTP.

The exports are snapshots of the nine playlists fetched on 5 December 2026.
The download buttons export the selected playlist or the combined catalogue.
When a search is active, either button exports every matching channel across
all result pages. Clear the search to download the full selection. The
BIGGBOSS web section is a website link. Download M3U (No MPD) applies
the same playlist and search selection and omits MPEG-DASH entries marked
by the manifest type or stream URL.

Copy M3U URL (No MPD) copies a permanent URL to a static M3U file included
in this ZIP. It uses the selected playlist, or the full catalogue when
All playlists is selected. Search terms affect downloads only.
For GitHub Pages, extract and upload the contents to the publishing
branch, keeping the exports folder structure and the .nojekyll file.

M3U preserves the original entry URLs, EXTINF, Kodi and VLC properties,
EXTHTTP headers and EPG links. JSON is an array of entries with URL, section,
channel metadata, header dictionaries, DRM/license values and raw directives.
Three commented-out stream lines and stray HTML were excluded.

Browser preview uses Shaka Player where supported and the browser's media
element otherwise. Playback depends on stream availability, browser CORS,
HTTPS, DRM, codecs, and which request headers the browser can set. The
downloads retain the provider settings for compatible IPTV clients even
when in-browser preview is unavailable. Provider tokens and cookies may expire.

Everything in exports is served to anyone who can reach the deployed site.
The source downloads include their supplied playback tokens, cookies and
DRM fields. Use a private deployment if the exports should be private.
