# GITADORA Rainbow Effect Renderer

Open `index.html` in a current Chrome or Edge browser. No server or build step is needed. Choose text or an image, then export GIF, APNG, silent WebM or silent MP4 (AVC/H.264). Hover over the language button or tap it to switch languages.

MP4 uses WebCodecs. Transparent areas become black unless you select a background color. Odd dimensions are padded to even sizes. The interface rainbow runs independently of preview playback. Animated GIF input requires ImageDecoder. Frames are sampled at the chosen output rate. The renderer fits whole rainbow cycles to complete source loops. To limit memory usage, still images are limited to 16 megapixels and animated GIFs to 80 million decoded pixels across frames.

## License

The original renderer code in this repository is licensed under the [GNU Affero General Public License, version 3 only](LICENSE) (SPDX AGPL-3.0-only). The single HTML file contains the editable source.

The embedded third-party fonts, GITADORA logo and result-screen artwork are excluded from this license. Their respective owners retain their rights.
