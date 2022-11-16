Undefined Bot used Loader Based for it's loading.

It's basically mean that you need to register a new file, whenever by function references or calling a class.

These loaders are called `Kernels` and they're also located at `src/Kernels` folders.

You can easily identify which kernels load this or that feature by just looking it's file name.

Some kernels has it's own standard to registering a file.

For example:
`Commands` require you to use `KernelClassRegisterer()` to then successfully registering a file. This function is simply a wrapper around object builder for passing `CommandSchema` interface. You can of course alternatively build your own object and apply the same interface as `CommandSchema`.

`Boot` in the other hand didn't have any schema. Because Boot accepts Function Reference instead of classes. However the schema still WIP though. This is the preview of how the schema will look like in the future:

```ts
function bootFunction(): void;
function bootFunction(client?: Client): void;
```