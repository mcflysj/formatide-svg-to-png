# Check a redacted PDF before you share it

A workshop inventory has an internal reference on its first page and public pickup details on its second. In this example, the reference is covered and the pickup details remain searchable.

1. Download the [two-page practice packet](../examples/pdf-redaction/workshop-inventory.pdf). It contains fictional data. Search for `SAMPLE-REF-7425` to find the reference on page 1.
2. Open [Formatide Redact PDF](https://formatide.com/redact-pdf) and choose the practice packet. On page 1, draw a solid box around the reference or choose **Add redaction box on page 1** to place the sample box.
3. Choose **Apply permanent redaction** and then **Download redacted PDF**.
4. Reopen the download. Check that the entire reference is covered. Search for `SAMPLE-REF-7425`, then search for `Pickup window` to find the readable text on page 2.

[Download the verified output](../examples/pdf-redaction/workshop-inventory-redacted.pdf). Page 1 is flattened to an image, so visible text there also becomes unselectable. Page 2 was copied with its text layer. A separate PDF text extractor confirmed both results.

For other files, review the exported copy page by page, including any unmarked pages. Search for each item you intend to remove and inspect the rendered output.
