# Check a JPEG for location data before sharing it

A JPEG can contain coordinates and camera details alongside the picture. If you are sending a photo to a workshop, public gallery, or support forum, check the file and share a clean copy.

[Download the practice JPEG](../examples/jpeg-gps/landscape-with-example-gps.jpg). The landscape is a synthetic illustration. Its EXIF tags contain the fictional camera name **Example Camera** and the example coordinates **0° N, 0° E**.

1. Open [Formatide EXIF & GPS Metadata Remover](https://formatide.com/exif-remover) and choose the practice JPEG.
2. Read the metadata report. Look for the GPS notice and the camera name.
3. Choose **Strip metadata**, then **Download clean photo**.
4. Open a fresh tool tab and inspect the downloaded copy. The GPS notice and EXIF tags are gone, and the JPEG still measures **640 × 420 pixels**.

[Download the cleaned example](../examples/jpeg-gps/landscape-clean.jpg). An independent decoder found identical RGB pixels in the two files. The browser processes the selected photo on your device.

When preparing your own photo, check the visible content and filename as well. Faces, street signs, reflections, and names can remain visible in the picture. Keep your original if you want its camera and capture information for your archive.
