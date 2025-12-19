The `InvoiceKit.Pdf` namespace contains a SkiaSharp PDF rendered wrapped by the `PdfDocument` class.

Fundamentally this exposes a `Build()` method that returns the PDF document as a byte array (`byte[]`).

# PDF Document Object

```csharp
namespace InvoiceKit.Pdf;

public interface IPdfDocument : IDisposable
{
    /// <summary>
    /// Completes the build and returns a byte array for use in a file stream.
    /// </summary>
    /// <returns>A byte array containing the PDF document.</returns>
    byte[] Build();
}
```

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

# Measuring Layouts

Layouts are measured using SkiaSharp's [`SKSize`])(https://learn.microsoft.com/en-us/dotnet/api/skiasharp.sksizei) objects wrapped in a layout-specific wrapper specific to InvoiceKit:
- `OuterSize` - The outer-most size of an object that accounts for the content and all style elements, including: margin, border, and padding. This can also be thought of as the "margin size."
- `BorderSize` - The size of the content including the border and padding.
- `PaddingSize` - The size of the content including the padding.
- `ContentSize` - Simply the size of the content.

The next largest container should always be greater than or equal to the measured size of a SKSize, e.g.:

```
OuterSize >= BorderSize >= PaddingSize >= ContentSize
```

> **ℹ️ Style and Size Relationship**
>
> There is always a tight coupling between a Style object and any of the above SKSize wrappers. Given a Style object and any typed SKSize wrapper any other may be calculated by converting.

<img width="720" height="660" alt="Rects and Sizes" src="https://github.com/user-attachments/assets/f9fc43ae-7b73-49e6-846b-f765874c7ab0" />

> **ℹ️ Outermost Size used to Allocate Space on Layout Contexts**
>
> The outermost size (`OuterSize`) is used by the Layout Context's `TryAllocate` method. That ensures:
> - All layouts are correctly spaced with margin between borders.
> - A layout is correctly placed within the content rect of its parent.


