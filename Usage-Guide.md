This page is an overview about the types in the library, and how to use the library.

To start, simply add a reference to `VVK.dll` or the Nuget package in your project. Your project needs to be targeting .NET 5 and C# 9, and must be built for the `x64` architecture.

## Namespaces

VVK contains a single root namespace: `Vk`. This namespace contains the raw generated API code, as well as a few hand-coded utility types (such as `Vk.FixedString`), which map directly to Vulkan API concepts. The naming for the types within this namespace is explained on the [[Naming Conventions]] page.

Within this root namespace are other namespaces corresponding to the extension vendors (e.g. `KHR`, `EXT`, `NV`, ect...). There is additionally a `Vk.Extras` namespace which contains some extensions and exceptions for `Vk.Result` values, and will be the place where future types are added that are not directly related to the Vulkan API.

## API Types

Most of the API types are pretty straightforward, except for some instances where the difference between C and C# necessitated some additions or changes.

### Enums

Enums are named integer values that are used as separate, individual values. In the generated API, these are plain `enum` types with `int` as the backing type.

### Bitmasks

Bitmasks are named integer values (similar to enums), which have special values that allow them to be combined to create flag masks. In the generated API, these are `enum` types with the `[Flags]` attribute applied to them, and use `uint` as the backing type. These also have a special `NoFlags` value added which represents the default zero-valued initialization value.

### "Untyped" Structs

These are API structs that are "untyped", in that they do not have a `VkStructureType` enum as their first field. In the generated API, they are simple `struct` types that use `LayoutKind.Sequential` to be a binary match with the associated C-struct type. Native alignment rules are followed for x64 (the only supported architecture), making them binary compatible and preventing the need for expensive marshaling operations to be applied when interacting with native code.

### "Typed" Structs

These are API structs that are considered "typed", and have a `VkStructureType` enum as their first field. Since C# structs do not allow custom default initialization, there is a special `New(out)` static function added to these types which sets the structure type field to the correct value. If you are not doing the initialization yourself, you should always use this function to declare a new object, or else you will run into validation or API errors. These are otherwise identical to the "untyped" structs (which also technically have the `New(out)` function for symmetry, even though it's not required for initializing "untyped" structs).

* **Note: Always use `Vk.<StructureType>.New(out var <name>)` instead of `Vk.<StructureType> <name> = new()` for "typed" structs, if you are not performing initialization yourself. This is the single biggest functional departure from the C API, and probably the hardest to train yourself to do. If it helps, just initialize all structs (even "untyped" ones) with this function.**

### Constants

Constant values (either macros or enums in the API spec) are placed into the special `Vk.Constants` static class. This includes the `*_SPEC_VERSION` and `*_EXTENSION_NAME` values for all of the registered extensions.

### Handles

Handles are a unique case in VVK, since each handle type is split into two separate types for different uses.

All raw handles exist as a struct of type `Vk.Handle<TYPE>`. This struct is 8-bytes large, and contains a raw pointer as the handle, making this the type that is used for interop with native code. It can be implicitly cast to `bool` to check for nullity.

Each handle also has a complex class type that follows standard naming conventions. Along with containing the raw handle, they also contain references to associated handle types (such as the parent, instance, and device for the object, where applicable). They also contain functions that map to the API functions associated with the handle type. These are implicitly cast-able to their associated raw handle type, providing type safety for an otherwise indistinguishable raw handle `void*`. These types are used as the generic argument for their associated raw handle (e.g. `Vk.Instance` is associated with `Vk.Handle<Vk.Instance>`.

### Function Tables

There are two function table types: `Vk.InstanceFunctionTable`, and `Vk.DeviceFunctionTable`. These do not have an equivalent API type, and are present to make up for the fact that C# does not have global functions. Both are constructed with a valid `Vk.Instance` and `Vk.Device` handle, respectively, as all as an API version, and will load all available core and extension functions. Global functions not associated with an instance or device can be found as static fields in `Vk.InstanceFunctionTable`, and are available immediately since they are populated by the static constructor. The tables use `vkGetInstanceProcAddr` and `vkGetDeviceProcAddr` internally to get the most direct and efficient function handle for each of the functions.

### Utility Types

These are a small set of special hand-crafted types that are used in place of types that would appear otherwise in the generated API. These include:

* `Vk.Bool32` - a strongly-typed struct alternative to the `typedef uint32_t VkBool32` of the normal API.
* `Vk.DeviceSize` - a strongly-typed struct alternative to the `typedef uint64_t VkDeviceSize` of the normal API.
* `Vk.FixedString` - a fixed-size struct that replaces `char[]` fields for in-place string data.
* `Vk.LUID` and `Vk.UUID` - Fixed-size structs that contain in-place LUID and UUID values.
* `Vk.Version` - A replacement for the uint32 version values found in the API, and the `VK_MAKE_VERSION` macro.
* `Vk.NativeString` - A native UTF-8 encoded string which can act as `byte*` in the API (implements `IDisposable`).
* `Vk.NativeStringList` - A list of native UTF-8 encoded strings which can act as `byte**` in the API (implements `IDisposable`).
* `Vk.InstanceData` - A data collator type that can provide values relating to a `Vk.Instance`.
* `Vk.PhysicalDeviceData` - A data collator type that can provide values relating to a `Vk.PhysicalDevice`.

## Using the API

To use the raw API, just make function calls and objects like you would with the standard C API. Other than a few naming changes, the code should be pretty straightforward to translate from any tutorial or code base that utilizes the C API. The main difference is that you have to initialize function tables for the instance and device.

You can decide to use raw handles and the function tables directly, or construct the aggregate handle types and use their functions in place of the function tables. You can also do some mixture of both, as either paradigm is easily interchangeable and compatible.