PDF Viewing Resolution: correct, used for rendering for display

Next 5 Can Be Re-ordered At Will:

PDF Export Resolution:
- used for rendering a PDF page for output
- also used as maximum resolution when compressing

Compress Images For Exporting:
- use compression or not for PDF exporting
- if compression, all go as JPEG except B&W as PNG, all get limited to 'PDF export resolution'

Export Compression Factor:
- if using compression, this is used as JPEG compression ratio
- at somepoint it would be nice to estimate the input JPEG compression ratio and only recompress if new one is smaller
- better option might be to compress and use the smaller, new compressed or original JPEG (might want some value of epsilon that prevents compression from being used if gains are marginal)

PDF Import Action: Always Render/Always Native
- pages that are not based on single image either get:
 - render: coverted using 'PDF export resolution' to an image, then treated as image
 - native: PDF page not modified (prevents UI modification buttons)
- would be nice to switch pages individually through the UI

Attempt PDF Image Import:
 - this works, given priority to see if possible