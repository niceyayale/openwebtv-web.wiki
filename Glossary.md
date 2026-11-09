# OpenWebTV - Browser Video Player — Glossary
This glossary defines common core terminology referenced across the OpenWebTV project wiki, spanning supported streaming formats, compatible third-party tooling, and standard video player functionality. All entries are curated to help users quickly clarify ambiguous terms when configuring or using the [Browser-based TVBox-compatible video player - import content sources, search and play HLS/MP4 locally].

### Content Source Import
The process of loading external media directory or streaming feed data into a video player to access pre-indexed collections of live and on-demand video content, rather than manually entering individual stream URLs. This functionality lets users pull in large, curated content libraries in a single action.

### HLS
Short for HTTP Live Streaming, a widely used adaptive bitrate streaming protocol developed by Apple that breaks video content into small, sequentially downloaded HTTP-based segments. This design delivers consistent, uninterrupted playback across variable internet connection speeds.

### HLS Player
A specialized media player built to natively parse and play HLS streaming feeds without requiring external desktop media server or browser plugin software. Most modern web browsers include native HLS playback support for compatible web-based player tools.

### IPTV Player
A software tool designed to receive and play live internet protocol television streams delivered over IP networks, rather than traditional over-the-air or cable broadcast infrastructure. Many IPTV players also support playback of on-demand video content from user-added sources.

### M3U Player
A type of media player that can read and parse M3U (Moving Picture Experts Group Audio Layer 3 Uniform Resource Locator) playlist files to load and play collections of streaming media URLs. M3U players support both sequential and shuffled playback of listed content streams.

### M3U Playlist
A plaintext file format that stores a list of media stream URLs, often used to distribute curated collections of live TV channels or on-demand video streams. It is one of the most common universal formats for sharing custom IPTV content libraries across compatible players.

### Media Player
A general category of software application designed to decode and play digital audio and video files, including both local files stored on a user’s device and remote streaming content delivered over a network. Media players may be built for native operating systems, set-top box hardware, or web browser environments.

### MP4 Playback
The ability of a media player to natively decode and play MP4 (MPEG-4 Part 14) digital video files, one of the most common universal file formats for on-demand video content. MP4 files are supported natively by nearly all modern web browsers with no extra extensions required.

### Online TV Player
A category of media player built exclusively to stream live television channels delivered over the public internet, eliminating the need for dedicated cable or satellite TV hardware subscriptions. Most online TV players support custom user-added content sources for expanded channel lineups.

### TVBox Config
A structured data file, usually formatted as JSON, that stores curated content source URLs, stream parsing rules, and user preference settings for TVBox-compatible media players. Valid TVBox config files let players automatically pull in and index full external video content libraries.

### TVBox Player
A popular open-source media player ecosystem originally built for Android TV and set-top box hardware, designed to import custom content source configurations to browse, search, and stream large libraries of live and on-demand video content. Its open, extensible design has led to many third-party compatible ports and implementations.

### Web Video Player
A media player that runs entirely within a standard web browser, with no requirement for users to download, install, or update separate native desktop or mobile application software to stream or play video content. Web video players can be accessed from any device with a modern compatible web browser.