The `InvoiceKit.Pdf` namespace contains a SkiaSharp PDF rendered wrapped by the `PdfDocument` class.

Fundamentally this exposes a `SaveAsPdfAsync(string path)` method for writing a PDF document to the file system.

# Layout Objects

The PDF document renderer takes inspiration from SwiftUI's flexible layout structure: HStack and VStack are used to layout blocks horizontally or vertically, respectively. Combed with text (`TextBlock`), image (`ImageBlock`), and tables (`TableLayoutBuilder`) this provides a flexible path to building complex layouts for invoices and other documents.

- [ ] TODO add HStack example
- [ ] TODO add VStack example
- [ ] TODO add TextBlock example
- [ ] TODO add ImageBlock example
- [ ] TODO add TableLayoutBuilder example

# Text and Font Customizations

Every block should inherit its parent's font customizations with the root being the `PdfDocument` object itself.

**PDF Document Default Font Example:***

```cs
var document = new PdfDocument()
    .DefaultFont("Open Sans/Regular") // configure default font
    .DefaultFont("Open Sans/Bold", 72f) // font and font size
    .DefaultFont("Open Sans/Bold", 72f, SKColors.Blue) // font, size, and color 
    // other blocks added to the document will use the pre-configured font options...
```
