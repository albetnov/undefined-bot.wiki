# Creator CLI
Undefined Bot comes with Creator CLI. As the name suggest. This CLI will generate a template file for building things like:

- Boot
- Command
- Event
- Listener
- Button
- Modal
- Deploy

You can generate any of above by appending `create:` into one of list above.
Ex: `create:button FileName`. Performing that will generate a FileName.ts in `Interactions/Buttons`.

> Is it highly advised to use Creator CLI instead of generating your own files. Using Creator will apply the standards required which later then can be parsed by `Kernels`.