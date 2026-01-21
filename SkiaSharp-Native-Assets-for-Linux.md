
> ℹ️ **Official SkiaSharp Docs**
>
> Read the official [SkiaSharp Native Assets for Linux on SkiaSharp's documentation](https://github.com/mono/SkiaSharp/blob/main/documentation/linux-assets.md) for more information. This page is included with specific examples and troubleshooting guidance.

# Problem

When using InvoiceKit on Linux any of the following runtime errors are generated.

The `libSkiaSharp.so` shared library can't be found:

```
System.DllNotFoundException : Unable to load shared library 'libSkiaSharp' or one of its dependencies. In order to help diagnose loading problems, consider using a tool like strace. If you're using glibc, consider setting the LD_DEBUG environment variable:
  /some/path/libSkiaSharp.so: cannot open shared object file: No such file or directory
  ...
```

Other outer exceptions may appear first, e.g.:

```
System.TypeInitializationException : The type initializer for 'SkiaSharp.SKAbstractManagedWStream' threw an exception.
```

# Solution

Add SkiaSharp's `SkiaSharp.NativeAssets.Linux` NuGet package to your project.
