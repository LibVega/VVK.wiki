This page is a quick overview about how to use the library in a project to interact with the Vulkan runtime.

To start, simply add a reference to `VVK.dll` or the Nuget package in your project. Your project needs to be targeting .NET 5 and C# 9.

## Namespaces

VVK contains two namespaces, `Vk` and `VVK`. 

The `Vk` namespace contains the raw generated API code, as well as a few hand-coded utility types (such as `Vk.FixedString`), which map directly to Vulkan API concepts. The naming for the types within this namespace is explained on the [[Naming Conventions]] page.

The `VVK` namespace contains the OOP wrapper types for the core API objects, as well as a few exception and library utility types. The types that wrap API objects are `VulkanInstance`, `VulkanPhysicalDevice`, `VulkanDevice`, `VulkanQueue`, and `VulkanCommandBuffer`. There is additionally a `VulkanResult` type that wraps a `Vk.Result` value with more information about call sites and function names. The only object required for use in this namespace is `VulkanResult`, which is integrated into the API. The other objects can be completely ignored in favor of using the API directly.

## API Types

There are a few different type concepts within the API that map closely to the Vulkan C API. All generated types (except for two) are either `enum`s or `struct`s, there are no other reference types in the API.

### Enums

Enums are named integer values that are used as separate, individual values. In the generated API, these are plain `enum` types with `int` as the backing type.

### Bitmasks

Bitmasks are named integer values (similar to enums), which have special values that allow them to be combined to create flag masks. In the generated API, these are `enum` types with the `[Flags]` attribute applied to them, and use `uint` as the backing type. These also have a special `NoFlags` value added which represents the default zero-valued initialization value.

### "Untyped" Structs

These are API structs that are "untyped", in that they do not have a `VkStructureType` enum as their first field. In the generated API, they are simple `struct` types that use `LayoutKind.Sequential` to be a binary match with the associated C-struct type.

### "Typed" Structs

These are API structs that are considered "typed", and have a `VkStructureType` enum as their first field. Since C# structs do not allow custom default initialization, there are special `New(out)` and `Init(ref)` static functions added to these types which set the structure type field to the correct value. If you are not doing the initialization yourself, you should always use one of these functions to declare a new object, or else you will run into validation or API errors. In the generated API, they are identical to "untyped" structs, except they have the special static initialization functions, and a static const field giving the correct `VkStructureType` value.

* **Note: Always use `Vk.<StructureType>.New(out var <name>)` instead of `Vk.<StructureType> <name> = new()` for "typed" structs, if you are not performing initialization yourself. This is the single biggest functional departure from the C API.**

### Constants

Constant values (either macros or enums in the API spec) are placed into the special `Vk.Constants` static class. This includes the `*_SPEC_VERSION` and `*_EXTENSION_NAME` values for all of the registered extensions.

### Handles

These types are special opaque handles (or pointers) to specific objects that have a lifetime that is controlled by the API. They can be implicitly cast to `bool`, which gives their validity (just like the implicit pointer->bool cast present in C/C++). In the generated API, they are structs that have a simple, opaque `void*` handle as their only field, making them binary compatible with normal pointer/handle values.

### Function Tables

There are two function table types: `Vk.InstanceFunctionTable`, and `Vk.DeviceFunctionTable`. These do not have an equivalent API type, and are present to make up for the fact that C# does not have global functions. Both are constructed with a valid `Vk.Instance` and `Vk.Device` handle, respectively, as all as an API version, and will load all available core and extension functions. Global functions not associated with an instance or device can be found as static fields in `Vk.InstanceFunctionTable`, and are available immediately since they are populated by the static constructor. The tables use `vkGetInstanceProcAddr` and `vkGetDeviceProcAddr` internally to get the most direct and efficient function handle for each of the functions. In the generated API, these are the only two reference `class` types.

### Utility Types

These are a small set of special hand-crafted types that are used in place of types that would appear otherwise in the generated API. These include:

* `Vk.Bool32` - a strongly-typed struct alternative to the `typedef uint32_t VkBool32` of the normal API.
* `Vk.DeviceSize` - a strongly-typed struct alternative to the `typedef uint64_t VkDeviceSize` of the normal API.
* `Vk.FixedString` - a fixed-size struct that replaces `char[]` fields for in-place string data.
* `Vk.LUID` and `Vk.UUID` - Fixed-size structs that contain in-place LUID and UUID values.
* `Vk.Version` - A replacement for the uint32 version values found in the API, and the `VK_MAKE_VERSION` macro.

### `VVK.VulkanResult`

This is a special struct type that replaces the normal `VkResult` value for applicable functions. It contains the return value, as well as the name of the function that returned the value. It is implicitly cast to a `VkResult` value, so direct comparisons are possible. Additionally, it provides a `Throw()` function that will generate an exception for values other than `VK_SUCCESS`, which includes the function name and call stack information, to help with debugging. This function is decorated with `[Conditional("DEBUG")]` to remove it from release builds.

## OOP Wrapper Types

For those who want a thin layer of abstraction over the raw API for the core objects, there are some additional classes in the `VVK` namespace which provide this. These map directly to all of the object types used as the first argument to the API functions.

* `VulkanInstance` - A wrapper around a `VkInstance` handle which provides `IDisposable` functionality. It also contains some utilities for enumerating physical devices, instance extensions, and layers.
* `VulkanPhysicalDevice` - A wrapper around a `VkPhysicalDevice` handle which provides easy access to the device properties, device features, memory properties, and queue properties without extra enumeration required. It also contains utility functions for more easily creating logical devices.
* `VulkanDevice` - A wrapper around a `VkDevice` handle which provides `IDisposable` functionality. It contains a small set of functionality for creating queues and a few other objects.
* `VulkanQueue` - A wrapper around a `VkDeviceQueue` handle, and information about the queue family it comes from. Also provides internal synchronization mechanisms to make all accesses to the queue thread-safe.
* `VulkanCommandBuffer` - A wrapper around a `VkCommandBuffer` handle. Exists mostly to shorten the many many `vkCmd...` functions, and to encapsulate the concept of the command buffer.

Most of these types can be constructed from the raw handles, which means that you can take objects created through the raw API and create the managed objects out of them.

There are additionally a few utility types:

* `NativeString` - Contains a handle to native string data in unmanaged memory. The `Data` field can be used as a `byte*` in any place in the API. It uses `IDisposable` and a destructor to ensure no memory leaks.
* `NativeStringList` - Contains multiple handles to native string data in unmanaged memory, as well as a collection of the handles. This type can be used in `byte**` fields which indicate a list of strings. It is also protected against memory leaks.

## Using the API

To use the raw API, just make function calls and objects like you would with the standard C API. Other than a few naming changes, the code should be pretty straightforward to translate from any tutorial or code base that utilizes the C API. The main difference is that you have to initialize function tables for the instance and device.

To use the OOP wrappers, the following functionalities are important (in approximate order-of-operations):

* `static VulkanInstance.Extensions` and `static VulkanInstance.Layers` to get the supported instance extensions and layers.
* `static VulkanInstance.Create(...)` to actually create an instance object.
* `VulkanInstance.Devices` to enumerate the physical devices on the system.
* The fields in `VulkanPhysicalDevice` instances to get the device properties and features.
* `VulkanPhysicalDevice.CreateDevice(...)` to create a logical device handle from a physical device.
* The queue functions in `VulkanDevice` to get handles to the device queues.
* The constructor for `VulkanCommandBuffer` to create OOP wrappers for command buffer handles.