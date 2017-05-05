`slcapture.py` organizes `structured light patterns` by storing them in `sequence objects`.

Example pattern sets for data collection: 

* `geometry-only scan`
  * one `sequence` of one or more `gray code binary patterns`
  * > This is the default mode.

* `geometry+color scan`
  * one `sequence` of one or more `gray code binary patterns`
  * one `sequence` of one or more `uniform color patterns` (white,red,green,blue,gray,etc)

* `geometry+color+lighting scan`
  * one `sequence` of one or more `gray code binary patterns`
  * one `sequence` of one or more `uniform color patterns` (white,red,green,blue,gray,etc)
  * one `sequence` of one or more `sinusoidal luminance patterns`
