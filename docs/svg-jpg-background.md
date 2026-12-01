# Choose a background when exporting an SVG logo to JPG

If a publishing form only accepts JPG, choose the background your logo will sit on before you export. JPEG stores opaque pixels. In a browser canvas, exporting a transparent canvas directly to JPEG composites the empty parts onto black. To get white or a brand color, paint that background before drawing the SVG. [HTML canvas serialization](https://html.spec.whatwg.org/multipage/canvas.html#serializing-bitmaps-to-a-file)

## Compare the same logo on white and navy

[Download the SVG sample](exports/svg-jpg-background/amber-mark.svg). It has empty corners and a semitransparent amber ring. All three exports below are 720 × 480 pixels.

| White JPG | Navy JPG | Transparent PNG |
| --- | --- | --- |
| ![Amber mark and ring over a white rectangle](exports/svg-jpg-background/amber-white.jpg) | ![Amber mark and ring over a navy rectangle](exports/svg-jpg-background/amber-navy.jpg) | ![Amber mark and ring with empty corners](exports/svg-jpg-background/amber-transparent.png) |
| [Download white JPG](exports/svg-jpg-background/amber-white.jpg) | [Download navy JPG](exports/svg-jpg-background/amber-navy.jpg) | [Download PNG](exports/svg-jpg-background/amber-transparent.png) |

1. Open the [Formatide SVG to JPG converter](https://formatide.com/svg-to-jpg), add the source SVG, then select **Scale** and **3×**.
2. Under **Background**, select **White**. Choose **Convert to JPG** and download the result. Keep the size and quality settings the same for the next export.
3. Select **Custom** and set the background to `#152844`. Choose **Convert again**, then download the navy version.
4. If the destination supports transparency, open [SVG to PNG](https://formatide.com/svg-to-png) and export the same SVG at **3×** with **Transparent** selected.

I decoded the live exports to check the dimensions and corner pixels. Both JPGs have solid corners. The PNG has zero alpha in the corners, so it can sit over whatever background the destination uses. JPEG compression can shift RGB values slightly. If the logo needs to blend into a CSS background without a visible seam, use the transparent PNG when the destination accepts it.
