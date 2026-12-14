# Fill transparent cutouts when converting WebP to JPG

A WebP badge can have clear space around the mark and a clear cutout inside it. JPG needs a solid color in both areas. When a publishing form only takes JPG, match the destination background before converting.

1. Download the [sample transparent WebP](../examples/webp-jpg-background/transparent-badge.webp) and open [Formatide WebP to JPG](https://formatide.com/webp-to-jpg).
2. Choose the sample. For a white page, leave the background set to **White**. For the light blue panel in this example, choose **Custom** and enter `#e8edf5` in **Background color**.
3. Select **Convert to JPG** and download the result. Open it and check the center cutout as well as the corners. Both should have the selected solid color.

| White | Light blue (`#e8edf5`) |
| --- | --- |
| ![The badge on white, including the inner cutout](../examples/webp-jpg-background/white-background.jpg) | ![The badge on light blue, including the inner cutout](../examples/webp-jpg-background/slate-background.jpg) |

Both examples are actual 360 × 240 JPG exports. JPEG compression can shift pixel values slightly, especially near edges. Keep the original WebP if the destination accepts transparency and the badge needs to sit on several different backgrounds. The JPG always includes its chosen background.
