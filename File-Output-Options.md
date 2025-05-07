## Image File Output Options per Format

These are the options available per output type in the "Save Icon To File" action (added in plugin version 1.3).
The output type is determined based on the extension of the specified file (.png, .jpg, etc).

**Notes:**
- Option names are case-sensitive.<br/>
- String type values should be quoted.<br/>
- Boolean type values must be specified as `true` or `false`, not numbers.<br/>
- Some option names have alternate spellings with equivalent meaning (eg. "colors" and "colours").

Options format example:<br/>
`quality=90, smartSubsample=true, preset="icon"`

### AVIF

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| quality | <code>number</code> | <code>50</code> | quality, integer 1-100 |
| lossless | <code>boolean</code> | <code>false</code> | use lossless compression |
| effort | <code>number</code> | <code>4</code> | CPU effort, between 0 (fastest) and 9 (slowest) |
| chromaSubsampling | <code>string</code> | <code>"4:4:4"</code> | set to "4:2:0" to use chroma subsampling |

### GIF

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| progressive | <code>boolean</code> | <code>false</code> | use progressive (interlace) scan |
| colors<br>colours | <code>number</code> | <code>256</code> | maximum number of palette entries, including transparency, between 2 and 256 |
| effort | <code>number</code> | <code>7</code> | CPU effort, between 1 (fastest) and 10 (slowest) |
| dither | <code>number</code> | <code>1.0</code> | level of Floyd-Steinberg error diffusion, between 0 (least) and 1 (most) |

### JPEG

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| quality | <code>number</code> | <code>80</code> | quality, integer 1-100 |
| progressive | <code>boolean</code> | <code>false</code> | use progressive (interlace) scan |
| chromaSubsampling | <code>string</code> | <code>"4:2:0"</code> | set to "4:4:4" to prevent chroma subsampling otherwise defaults to '4:2:0' chroma subsampling |
| optimiseCoding<br>optimizeCoding | <code>boolean</code> | <code>true</code> | optimise Huffman coding tables |
| mozjpeg | <code>boolean</code> | <code>false</code> | use mozjpeg defaults, equivalent to `trellisQuantisation=true, overshootDeringing=true, optimiseScans=true, quantisationTable=3` |
| trellisQuantisation | <code>boolean</code> | <code>false</code> | apply trellis quantisation |
| overshootDeringing | <code>boolean</code> | <code>false</code> | apply overshoot deringing |
| optimiseScans<br>optimizeScans | <code>boolean</code> | <code>false</code> | optimise progressive scans, forces progressive |
| quantisationTable<br>quantizationTable | <code>number</code> | <code>0</code> | quantization table to use, integer 0-4<br/>0 - sharper<br>1 - neutral<br>2 - smoother<br>3 - balanced<br>4 - accurate |

### PNG

By default, PNG output is full color with alpha at 8 bits per pixel (aka. PNG-24). Set `palette = true` (or any of the options which imply it) to produce indexed
color output with maximum of 256 colors plus alpha (aka. PNG-8).

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| progressive | <code>boolean</code> | <code>false</code> | use progressive (interlace) scan |
| compressionLevel | <code>number</code> | <code>6</code> | zlib compression level, 0 (fastest, largest) to 9 (slowest, smallest) |
| adaptiveFiltering | <code>boolean</code> | <code>false</code> | use adaptive row filtering |
| palette | <code>boolean</code> | <code>false</code> | quantise to a palette-based image with alpha transparency support |
| quality | <code>number</code> | <code>100</code> | use the lowest number of colours needed to achieve given quality, sets `palette` to `true` |
| effort | <code>number</code> | <code>7</code> | CPU effort, between 1 (fastest) and 10 (slowest), sets `palette` to `true` |
| colors<br>colours | <code>number</code> | <code>256</code> | maximum number of palette entries, sets `palette` to `true` |
| dither | <code>number</code> | <code>1.0</code> | level of Floyd-Steinberg error diffusion, sets `palette` to `true` |

### TIFF

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| quality | <code>number</code> | <code>80</code> | quality, integer 1-100 |
| compression | <code>string</code> | <code>"jpeg"</code> | compression options: none, jpeg, deflate, packbits, ccittfax4, lzw, webp, zstd, jp2k |
| predictor | <code>string</code> | <code>"horizontal"</code> | compression predictor options: none, horizontal, float |
| pyramid | <code>boolean</code> | <code>false</code> | write an image pyramid |
| tile | <code>boolean</code> | <code>false</code> | write a tiled tiff |
| tileWidth | <code>number</code> | <code>256</code> | horizontal tile size |
| tileHeight | <code>number</code> | <code>256</code> | vertical tile size |
| xres | <code>number</code> | <code>1.0</code> | horizontal resolution in pixels/mm |
| yres | <code>number</code> | <code>1.0</code> | vertical resolution in pixels/mm |
| resolutionUnit | <code>string</code> | <code>"inch"</code> | resolution unit options: inch, cm |
| bitdepth | <code>number</code> | <code>8</code> | reduce bitdepth to 1, 2 or 4 bit |
| miniswhite | <code>boolean</code> | <code>false</code> | write 1-bit images as miniswhite |

### WebP

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| quality | <code>number</code> | <code>80</code> | quality, integer 1-100 |
| alphaQuality | <code>number</code> | <code>100</code> | quality of alpha layer, integer 0-100 |
| lossless | <code>boolean</code> | <code>false</code> | use lossless compression mode |
| nearLossless | <code>boolean</code> | <code>false</code> | use near_lossless compression mode |
| smartSubsample | <code>boolean</code> | <code>false</code> | use high quality chroma subsampling |
| smartDeblock | <code>boolean</code> | <code>false</code> | auto-adjust the deblocking filter, can improve low contrast edges (slow) |
| preset | <code>string</code> | <code>"default"</code> | named preset for preprocessing/filtering, one of: default, photo, picture, drawing, icon, text |
| effort | <code>number</code> | <code>4</code> | CPU effort, between 0 (fastest) and 6 (slowest) |

---
Original source: https://sharp.pixelplumbing.com/api-output
