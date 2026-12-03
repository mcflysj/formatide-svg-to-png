# Fit both sides of a card into one JPG for a form

An online form may ask for one JPG containing both sides of a card and specify a file-size limit. A tightly cropped image gives the card more room than a full sheet. I maintain [Formatide’s card-pair tool](https://formatide.com/id-card-front-and-back), which creates the JPG on the device.

1. Open the tool and select **Try sample cards** to reproduce this example. For your own card, add the front and back photos separately. Adjust the corner handles until each frame covers the card edges.
2. Under **Layout**, select **Stacked** to place the front above the back. Find **Form JPG size limits** and set **Maximum KB** to the cap you want to use. Leave the minimum at 0 if the form does not specify one.
3. Wait for **Within size limits**. Note the **Actual** dimensions and download **Form JPG**. Open the saved file and zoom in to check that the text and both sides are complete.
4. If the form also requires a particular width or height, check its requirements against the downloaded pixel dimensions before submitting.

## A worked 70 KB limit

For a form that says “70 KB” without giving a byte count, I used **65** as the tool’s maximum. This leaves room under both 70,000 and 71,680 bytes.

| Export | Dimensions | Size |
| --- | --- | --- |
| [Default JPG](exports/card-pair/card-pair-default.jpg) | 1058 × 1381 px | 101,710 bytes |
| [JPG with a 65 KB limit](exports/card-pair/card-pair-65kb.jpg) | 1058 × 1381 px | 66,175 bytes |

Both downloads contain the same synthetic front and back. I checked the sizes and pixel dimensions after export. File size varies with the input photos, so use the figures from your own download.
