# Invoice Kit

> A .NET SDK for building and exporting themed PDF invoices.

[Invoice Builder](https://github.com/roberthodgen/InvoiceKit/wiki/Invoice-Builder) is the main object for creating invoices.

[PDF Document Renderer](https://github.com/roberthodgen/InvoiceKit/wiki/PDF-Document-Renderer) is a customizable PDF renderer with the ability to handle different layout types.

# Contributing 

InvoiceKit is organized into three areas: Domain, PDF, and SDK.

- `InvoiceKit.Sdk` - Contains the `InvoiceBuilder` object and is the main entry point for consumers of this package.
- `InvoiceKit.Domain` - Contains objects for building and manipulating invoice data. These are the business objects that supporting invoicing logic.
- `InvoiceKit.Pdf` - Contains layout and rendering objects for laying out and creating PDF files.
- `InvoiceKit.Tests.*` - Unit tests for other modules.
