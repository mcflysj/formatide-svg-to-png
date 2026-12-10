# Keep two SVGs with the same filename in one JPEG ZIP

Two project folders can both contain `icon.svg`. If you need to hand off both as JPEGs, check that your batch download contains two distinct files.

1. Download the [blue circle](../examples/duplicate-svg-names/blue/icon.svg) and [orange square](../examples/duplicate-svg-names/orange/icon.svg). Save them in separate folders and keep the name `icon.svg` for each.
2. Open [Formatide SVG to JPG](https://formatide.com/svg-to-jpg). Drag in the blue icon and then the orange icon, or choose each file in turn.
3. Select **Scale**, choose **2×**, and leave the background at **White**. Select **Convert to JPG**, then **Download all ZIP**.
4. Open the archive. Both images should be **240 × 160 pixels**. With the blue file added first, `icon.jpg` contains the blue circle and `icon (2).jpg` contains the orange square.

[Download the example ZIP](../examples/duplicate-svg-names/two-icons.jpg.zip). An independent decoder verified both JPEGs, dimensions, white corners and distinct center colors. The archive retains both items even though their input names match.
