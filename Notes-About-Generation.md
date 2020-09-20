This page contains a few notes and caveats about the generation process.

### Name Changes

1. Any enum value that starts with a digit after processing (e.g. `VK_IMAGE_TYPE_1D` -> `1D`) is prepended with an "E" (e.g. `VK_IMAGE_TYPE_1D` -> `ImageType.E1D`).