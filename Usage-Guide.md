This page is an overview about the types in the library, and how to use the library.

To start, simply add a reference to `VVK.dll` or the Nuget package in your project. Your project needs to be targeting .NET 5 and C# 9, and must be built for the `x64` architecture.

### Note for versions <= 1.2.161

In version 1.2.162, the naming scheme of the generated API was changed. This page reflects versions 1.2.162 and later. If you are migrating, the main change is the move of all types into the `Vulkan` namespace, and all type names have been changed to be equivalent to the C API.

## Namespaces

VVK contains a single root namespace: `Vulkan`. This namespace contains the raw generated API code, as well as a few hand-coded utility types (such as `VulkanHandle`, `VkVersion`, `VkConstants`, ect...), which map directly to Vulkan API concepts. This namespace also contains the function table types. The naming for the types within this namespace is explained on the [[Naming Conventions]] page.

Within this root namespace is an additional `VVK` namespace which contains a few utility types. This includes native string functionality, as well as some fixed string types that are found in the API.

## API Types

Most of the API types are pretty straightforward, except for some instances where the difference between C and C# necessitated some additions or changes.

### Enums

Enums are named integer values that are used as separate, individual values. In the generated API, these are plain `enum` types with `int` as the backing type.

### Bitmasks

Bitmasks are named integer values (similar to enums), which have special values that allow them to be combined to create flag masks. In the generated API, these are `enum` types with the `[Flags]` attribute applied to them, and use `uint` as the backing type. These also have a special `NoFlags` value added which represents the default-zero initialization value.

### "Untyped" Structs

These are API structs that are "untyped", in that they do not have a `VkStructureType` enum as their first field. In the generated API, they are simple `struct` types that use `LayoutKind.Sequential` to be a binary match with the associated C-struct type. Native alignment rules are followed for x64 (the only supported architecture), making them binary compatible and preventing the need for expensive marshaling operations to be applied when interacting with native code.

### "Typed" Structs

These are API structs that are considered "typed", and have a `VkStructureType` enum as their first field. Since C# structs do not allow custom default initialization, there is a special `New(out)` static function which sets the structure type field to the correct value. Constructors that take arguments will also set this field correctly. If you are not doing the initialization yourself, you should always use this function (or constructors with arguments) to declare a new object, or else you will run into validation or API errors. These are otherwise identical to the "untyped" structs (which also technically have the `New(out)` function for symmetry, even though it's not required).

* **Note: Always use `VkTYPE.New(out var <name>)` or `VkTYPE <name> = new(args...)` instead of `VkTYPE <name> = new()` for "typed" structs, if you are not performing initialization yourself. This is the single biggest functional departure from the C API, and probably the hardest to train yourself to do.**

### Constants

Constant values (either macros or enums in the API spec) are placed into the special `VkConstants` static class. This includes the `*_SPEC_VERSION` and `*_EXTENSION_NAME` values for all of the registered extensions.

### Handles

Handles are a unique case in VVK, since each handle type is split into two separate types for different uses.

All raw handles exist as a struct of type `VulkanHandle<VkTYPE>`. This struct is 8-bytes large, and contains a raw pointer as the handle, making this the type that is used for interop with native code. It can be implicitly cast to `bool` to check for nullity.

Each handle also has a complex class type that follows standard naming conventions. Along with containing the raw handle, they also contain references to associated handle types (such as the parent for the object). They also contain functions that map to the API functions associated with the handle type. These are implicitly cast-able to their associated raw handle type, providing type safety for an otherwise indistinguishable raw handle `void*`. These types are used as the generic argument for their associated raw handle (e.g. `VkInstance` is associated with `VulkanHandle<VkInstance>`.

### Function Tables

There are three function table types: `InstanceFunctionTable`, `DeviceFunctionTable`, and `StaticFunctionTable`. These do not have an equivalent API type, and are present to make up for the fact that C# does not have global functions. All function table types use `vkGetInstanceProcAddr` and `vkGetDeviceProcAddr` to use the most performant function pointers available.

The `Instance...` and `Device...` function tables are constructed with a valid handle, and represent instantiable objects. These are the tables that are used in the handle types. Global-scope API functions can be found in `InstanceFunctionTable`.

The `StaticFunctionTable` type is available for those who want the global function experience of the C API. At the top of a source file, you can use `using static Vulkan.StaticFunctionTable;` to directly import the API functions into the global namespace. You will need to call `InitFunctionTable(VkInstance)` and `InitFunctionTable(VkDevice)` to prepare the function pointers as you create the associated objects.

### Utility Types

These are a small set of special hand-crafted types that are used in place of types that would appear otherwise in the generated API. These include:

* `VkBool32` - a strongly-typed struct alternative to the `typedef uint32_t VkBool32` of the normal API.
* `VkVersion` - A replacement for the uint32 version values found in the API, and the `VK_MAKE_VERSION` macro.
* `InstanceInfo` - A data collator type that can provide common values relating to a `VkInstance`.
* `DeviceInfo` - A data collator type that can provide common values relating to a `VkPhysicalDevice`.
* `VVK.LUID` and `VVK.UUID` - Fixed-size structs that contain in-place LUID and UUID values.
* `VVK.PhysicalDeviceName`, `VVK.ExtensionName`, `VVK.Description`, `VVK.DriverName`, and `VVK.DriverInfo`, which are fixed, in-place string types of the correct size corresponding to API constants.
* `Vk.NativeString` - A native UTF-8 encoded string which can act as `byte*` in the API (implements `IDisposable`).
* `Vk.NativeStringList` - A list of native UTF-8 encoded strings which can act as `byte**` in the API (implements `IDisposable`).

## Using the API

To use the raw API, just make function calls and objects like you would with the standard C API. Other than a few naming changes, the code should be pretty straightforward to translate from any tutorial or code base that utilizes the C API. The main difference is that you have to initialize function tables for the instance and device, or use the static function table.

You can decide to use raw handles and the function tables directly, or construct the aggregate handle types and use their functions in place of the function tables. You can also do some mixture of both, as either paradigm is easily interchangeable and compatible.