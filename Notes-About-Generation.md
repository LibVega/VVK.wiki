This page contains a few notes and caveats about the generation process.

### Extensions

All extension types and functions are placed into their own namespace based on the extension names. Additionally, the extension name is removed from the end of the type. This results in types with more straightforward names that utilize the C# namespace capability.

An example: `VkColorSpaceKHR` -> `Vk.KHR.ColorSpace`.

### Name Changes

1. All bitmask types that end in `FlagBits` are shortened to just `Flags`. This is because, unlike C, enums are strongly typed in C#, so the distinction between the bits and flags are no longer required.
    * Additionally, all bitmask values that end in `BITS` have that part of their name dropped.
2. Any enum value that starts with a digit after processing (e.g. `VK_IMAGE_TYPE_1D` -> `1D`) is prepended with an "E" (e.g. `VK_IMAGE_TYPE_1D` -> `ImageType.E1D`).
    * This is to keep in line with the `vulkan.hpp` header, which uses "e" for enum values that start with a digit.