# OpenWebTV - Browser Video Player FAQ

OpenWebTV is a browser-based video player that supports TVBox-compatible content sources and plays HLS, MP4, and other formats directly in your browser. This FAQ covers common questions about setup, configuration, and playback.

## What is OpenWebTV and how does it work?

OpenWebTV is a [Browser-based TVBox-compatible video player - import content sources, search and play HLS/MP4 locally](https://github.com/openwebtv/openwebtv) that runs entirely in your web browser. It allows you to import content source configurations and stream videos without installing any desktop software. The player handles video decoding and playback through standard web technologies.

## How do I import a TVBox config into OpenWebTV?

Open the settings menu and locate the content source configuration section. Paste your TVBox config URL or JSON content into the designated input field, then confirm to load the source. Once imported, the available channels and content from that source will appear in the main interface.

## Can OpenWebTV play M3U playlists?

Yes, OpenWebTV supports M3U and M3U8 playlist formats for IPTV channel lists. You can import these playlists through the same content source configuration interface used for TVBox configs. The player will parse the playlist and display the listed streams for selection.

## Does OpenWebTV support HLS streaming?

Yes, OpenWebTV includes native support for HLS (HTTP Live Streaming) playback. The player can handle both live streams and on-demand video content delivered through HLS manifests. This works with .m3u8 playlist URLs and TVBox sources that return HLS stream links.

## How do I search for content within a source?

Use the search function available in the main interface. Enter a keyword or title into the search bar, and the player will query the active content source for matching results. The search results will appear in a list, and you can select an item to begin playback.

## What video formats are supported for playback?

OpenWebTV supports common web-compatible formats including MP4, HLS (M3U8), and WebM. The player also handles various codecs that are natively supported by your browser. For formats not supported by your browser, you may need to use a different browser or enable specific codec support.

## Is OpenWebTV a TVBox player?

OpenWebTV is compatible with TVBox content source configurations, meaning it can use the same JSON configs designed for TVBox apps. However, it is a web-based player rather than a native Android application. This allows you to use TVBox sources on any device with a modern web browser.

## How do I play local video files?

Use the file import or open function to select video files from your device. The player supports local playback of supported formats through your browser's file handling capabilities. You can also drag and drop video files directly onto the player interface to start playback.