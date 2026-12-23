# Stream Inspector — Attributions and Third-Party References

This documentation-only showcase describes the accepted Stage 2A Android proof of concept. It contains original architecture documentation, diagnostic screenshots and redacted report samples. It does not distribute third-party video files, poster images, copied Wikipedia article extracts, executable applications or live stream endpoint URLs.

## Reference application test assets

The following credits identify third-party content used in the controlled reference application tests. The content names in the diagnostic reports identify demo items; they are not customer content.

| Reference asset | Creator / source | Licence reference |
| --- | --- | --- |
| Big Buck Bunny film | Blender Foundation — [project credits](https://studio.blender.org/projects/big-buck-bunny/pages/credits/) | [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/) |
| Big Buck Bunny poster | (c) copyright Blender Foundation \| www.bigbuckbunny.org — [Wikimedia Commons file](https://commons.wikimedia.org/wiki/File:Big_buck_bunny_poster_big.jpg) | [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/) |
| Tears of Steel poster | (CC) Blender Foundation \| Project Mango — [Wikimedia Commons file](https://commons.wikimedia.org/wiki/File:Tos-poster.png) | [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/) |

For the DASH test, the reference app used an item labelled Tears of Steel. The identity of the hosted video itself has not been independently confirmed. No frame or video from that stream is reproduced here.

Poster credits are included for transparency even though the posters are not reproduced in this snapshot. The licences referenced above should not be treated as permission to reuse excluded logos or trademarks, or to use third-party streaming infrastructure.

## Metadata references

The reference app retrieved article summaries from Wikipedia, including:

- [Big Buck Bunny](https://en.wikipedia.org/wiki/Big_Buck_Bunny)
- [Tears of Steel](https://en.wikipedia.org/wiki/Tears_of_Steel)
- [HTTP Live Streaming](https://en.wikipedia.org/wiki/HTTP_Live_Streaming)

Article text is credited to Wikipedia contributors under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). No article extract is reproduced in the selected screenshots or sample reports.

## Engineering dependencies

The engineering work uses [Kotlin](https://kotlinlang.org/), [Jetpack Compose](https://developer.android.com/compose), [Media3](https://developer.android.com/media/media3), [OkHttp](https://square.github.io/okhttp/) and [Coil](https://coil-kt.github.io/coil/). These links acknowledge the relevant ecosystem projects; this document is not a software redistribution notice or a complete dependency licence inventory. The selected screenshots include standard Android system UI and Media3 player controls.

## Showcase scope

The [selected screenshots](docs/SCREENSHOTS.md) show a local broken-stream test with a blank playback surface. Neither screenshot contains a third-party film frame, poster or Wikipedia article extract. The screenshots are original emulator captures, preserved without cropping or other visual changes.

Public use of the remote test-stream hosts has not been established. Before distributing an application, running a public live demo or expanding the media evidence, review hosting terms, asset identity, applicable film and poster credits and exclusions, dependency notices, and Wikimedia request identification/contact guidance. No permission to use third-party hosting is asserted.

Third-party names and marks belong to their respective owners. Their mention does not imply endorsement or affiliation. References to third-party licences do not establish a licence for the Stream Inspector implementation or original showcase materials.
