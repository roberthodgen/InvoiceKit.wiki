The `InvoiceKit.Pdf` namespace contains a SkiaSharp PDF rendered wrapped by the `PdfDocument` class.

Fundamentally this exposes a `Build()` method that returns the PDF document as a byte array (`byte[]`).

# Layout Objects

The PDF document renderer takes inspiration from SwiftUI's flexible layout structure: HStack and VStack are used to layout blocks horizontally or vertically, respectively. Combed with text, images, and tables, this provides a flexible path to building complex layouts for invoices and other documents.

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

# 3-Phase Rendering Pipeline

1) View builders describe what should be on the page
   - You compose a tree of views using fluent builders (text, images, page breaks, tables, etc.).
   - The root element must be a vertical stack (`VStack`).
   - View builders implement `IViewBuilder` and convert themselves into `ILayout` via the `ToLayout()` method.

2) A layout tree is constructed and recursively lays out elements on to one or more pages
   - Builders are converted into a layout tree that measures and positions elements into one or more pages, respecting available bounds, spacing, and breaks.
   - `PdfDocument` orchestrates conversion through a layout tree, which produces paginated results.
   - Each page contains `IDrawable` objects.

3) All laid-out elements are rendered into a PDF canvas
   - Each laid-out element becomes an `IDrawable` and draws itself onto the SkiaSharp canvas.
   - DrawableContext provides access to the SkiaSharp SKCanvas
   - Turn on optional debug helpers using `DisplayLayoutGuidelines()` during development to quikcly understand how elements are measured and placed.

