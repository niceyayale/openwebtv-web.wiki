# OpenWebTV - Browser Video Player — Tools & Use Cases

OpenWebTV is a browser-based video player that supports TVBox-compatible content sources. It allows users to import sources and play HLS or MP4 streams directly in a web browser without installing additional software.

## Online TV Player

An online TV player handles live television streams delivered over the internet. It is used when you want to watch broadcast channels without a physical TV tuner or set-top box. A concrete tip is to verify that the stream URL is accessible from your network before adding it to the player.

## TVBox Player

A TVBox player uses the TVBox configuration format to organize and retrieve video sources. It is useful when you want to manage multiple content providers through a single interface. A concrete tip is to use the import function to load a valid TVBox JSON URL or file to populate the source list.

## Web Video Player

A web video player renders video content within a browser environment. It is needed when you have direct links to video files or streams and want to avoid installing dedicated desktop applications. A concrete tip is to paste the direct video URL into the address bar or search field to initiate playback.

## M3U Player

An M3U player parses M3U and M3U8 playlist files to extract channel information. It is used when you have a playlist file containing multiple stream URLs. A concrete tip is to ensure the M3U file uses standard formatting, as non-standard entries may be ignored.

## IPTV Player

An IPTV player handles streams delivered via Internet Protocol television networks. It is used for accessing channel lists provided by IPTV services. A concrete tip is to check whether the stream requires specific headers or a user-agent string, as browser playback may be blocked otherwise.

## HLS Player

An HLS player supports HTTP Live Streaming, which uses .m3u8 playlists to deliver video segments. It is used for adaptive bitrate streaming to provide smooth playback over varying network conditions. A concrete tip is to confirm that the server hosting the stream has CORS enabled, as browsers require this for cross-origin playback.

## How to choose

Choose a tool based on the format of your content source. If you have a TVBox configuration, use the TVBox player. If you have an M3U or IPTV playlist, use the M3U or IPTV player. For direct video files, the web video player is sufficient. Consider browser compatibility and network accessibility when making a selection.