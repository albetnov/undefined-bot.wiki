# Directory Structure Explained

* assets <br /> Is where you store all assets files like images.
* dist <br /> You'll find your builded JavaScript source code here.
> It's highly advised to host your bot by performing `yarn build` and extract the `deploy.zip` file instead of using `dist` directory.
* node_modules <br /> All your dependencies is here.
* src <br /> Contain both the core and source files of this bot.
* .env <br /> This is where you can apply config.
* .env.example <br /> The file you used to copy or take reference in order to generate `.env` file.
* .gitignore <br /> git ignored list
* nodemon.json <br /> nodemon config
* package.json <br /> package list
* yarn.lock <br /> package version list
* readme.md <br /> readme markdown file
* tsconfig.json <br /> typescript config

# Deeper into `src/`

* `Boot/` this directory contains files which later executed by the bot after booting process.
* `Cache/` it's a caching
* `Commands/` it's where all slash command files located.
* `Events/` client events file
* `Interactions/` is where Button and Modal handler files located
* `Kernels/` A loader to load files you added
* `Listeners/` A command files for `/dev` command.
* `Refresher/` A handler files executed when cache being revalidated.
* `Repositories/` A handler files to communicate with FireStore
* `Utils/` A bunch of utility files

That's all.