The `InvoiceKit.Pdf` namespace contains a SkiaSharp PDF rendered wrapped by the `PdfDocument` class.

Fundamentally this exposes a `SaveAsPdfAsync(string path)` method for writing a PDF document to the file system.

# Layout Objects

The PDF document renderer takes inspiration from SwiftUI's flexible layout structure: HStack and VStack are used to layout blocks horizontally or vertically, respectively. Combed with text (`TextBlock`), image (`ImageBlock`), and tables (`TableLayoutBuilder`) this provides a flexible path to building complex layouts for invoices and other documents.

## `HStack` Horizontal Stack Layout
- [ ] TODO add HStack example

## `VStack` Vertical Stack Layout
- [ ] TODO add VStack example

## `TextBlock` Layout
- [ ] TODO add TextBlock example

## `ImageBlock` Layout
- [ ] TODO add ImageBlock example

## `TableLayoutBuilder` Layout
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

# `PdfDocument` Object

Represents a PDF document with layout customization.

Save via `Task SavePdfFileAsync(string fileName, CancellationToken ct = default)`.
