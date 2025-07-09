The `InvoiceBuilder` object found within the `InvoiceKit.Sdk` namespace is the main object used for creating and saving PDFs. It uses a fluent API to add and modify elements.

# With Customer

Adds a customer's details to the invoice.

# Add Item

Adds an invoice line item to the invoice. May be called multiple times to add multiple items.

# With Due Date

Adds a due date to the invoice.

# Build

The `Build` method returns a [`PdfDocument` object](https://github.com/roberthodgen/InvoiceKit/wiki/PDF-Document-Renderer#pdfdocument-object) built with the configured elements.