# eViewer eSign Documents Sample

The **eViewer eSign Documents Sample** is a web application that demonstrates how users can digitally sign documents directly within the eViewer. This sample shows how users can add signature fields, apply handwritten or typed signatures, and sign documents using digital certificates — all in a browser without any external plugins.

Through this sample, users can create signature boxes, sign documents using multiple signature input options, and validate digitally signed documents. eViewer ensures document integrity, making it ideal for approval workflows, compliance, and secure digital transactions.

---

## Set up eViewer v7

Follow the steps below to run the eViewer eSign Documents Sample:

- Clone this repository and host it via an HTTP server.

- Download the viewer static files from
  [eViewer7 npm repo](https://www.npmjs.com/package/@mstechusa/eviewer7)
  to the viewer folder. All viewer files should be in the root **viewer** folder.

- Open the `eViewerPage.html` file in your browser to launch the viewer.

---

## Using eSign in eViewer

Follow the steps below to explore and use the eSign features effectively.

### Add Signature Fields

- Launch the eViewer application and open a document.
- Navigate to the **Signature** tab in the top toolbar.
- Select **Add Signature**, then click or drag on the page to place a signature field.
- Add multiple signature fields as needed.

---

### Apply Signatures

Users can apply a signature to any signature field using:

- **Draw Signature** – Create a handwritten signature using a mouse or touch input.
- **Type Signature** – Enter a typed signature in a chosen style.
- **Upload Signature** – Import an image file of an existing signature.

Optional attributes such as **Name**, **Date**, and **Label** can also be applied using field checkboxes.

---

### Use Digital Certificate Signatures

- Select a signature field and choose **Digital Certificate** signing mode.
- Import a certificate file (`*.pfx` / `*.p12`).
- Enter the certificate password (PIN).
- View certificate details during signing, including issuer, validity period, and subject information.
- Apply the digitally secured signature to the document.

![](https://eviewer.net/wp-content/uploads/2025/12/eSign.png)

### Validate Signed Documents

- After signing, the viewer automatically validates digital certificates when documents are rendered.
- Any attempt to modify a signed document or signature marks the signature as invalid.
- Signed documents can be locked to prevent further edits.

---

## Try the Demo

Experience a free live demo at
[**Live Demo**](https://mst2019b2.eastus.cloudapp.azure.com:8443/eviewer7-eSign-document)

---

## License

The license key is provided by **MST**.

For more information or licensing inquiries, please contact us at  
**info@ms-technology.com**
