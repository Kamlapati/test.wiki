###To update repositories:
```
gclient config --unmanaged https://pdfium.googlesource.com/pdfium.git
gclient sync
cd pdfium
```

### Generate the build files
```
gn args out/<directory> 
```

## Building configurations option:
```
is_debug = true  # Enable debugging features.
symbol_level =2  # higher values add more symbols. 
                 # symbol_level >= -1 && symbol_level <= 2, "Invalid symbol_level"

pdf_use_skia = false  # Set true to enable experimental skia backend.
pdf_use_skia_paths = false  # Set true to enable experimental skia backend (paths only).

pdf_enable_xfa = true  # Set false to remove XFA support (implies JS support).
pdf_enable_v8 = true  # Set false to remove Javascript support.
pdf_is_standalone = true  # Set for a non-embedded build.
is_component_build = false # Disable component build (must be false)

clang_use_chrome_plugins = false  # Currently must be false.
use_sysroot = false  # Currently must be false on Linux.

target_cpu = "x86" or "x64"
```

### Building code:
```
ninja -C <directory>/pdfium_test
```
