---
sidebar_position: 2
---

# Native Mac Modding

:::info[Steam Only]
Epic Store support is not yet implemented. You must have the Steam version of Hades II installed. If you plan on installing Zagreus Journey, you must also have the Steam version of Hades installed. The Epic Store version *might* work, but it hasn't been verified. See the [Zagreus Journey FAQ](https://github.com/NikkelM/Hades-II-HadesBiomes/wiki#i-own-hades-and-hades-ii-on-different-stores-steamepicmicrosoft-can-i-still-play-this-mod) for more details.

Additionally, ensure your installation is unmodified (verify integrity in Steam).
:::

There are two separate parts for Mac modding: 
- [Hell2Pomegranate](https://github.com/The-Black-Lodge/Hell2Pomegranate), which is the mod loader. This is the Mac analogue to Hell2Modding.
- [H2MacMods](https://github.com/The-Black-Lodge/h2macmods), which is the mod manager. This is the Mac analogue to r2modman, but only supports Hades II.

Both of these projects were created using AI-assisted development.

## Installing H2MacMods
:::info
Once you install a mod, Hell2Pomegranate will automatically be installed, alongside its dependencies.
:::

Open Terminal, and run this command:
```sh
curl -fsSL https://github.com/The-Black-Lodge/h2macmods/releases/latest/download/install-h2macmods | /usr/bin/perl
```

You can open Terminal from the search icon in the top right of your Mac.
![top right search bar](searchbar.png)
![search box](searchbox.png)

Explanation: The `curl` command downloads the `install-h2macmods` script, and executes it with your Mac's native Perl installation. If you want to read the code before executing it, you can [check the installation script](https://github.com/The-Black-Lodge/h2macmods/blob/main/install-h2macmods).

H2MacMods will be installed in `~/.local/bin/h2macmods`. 

You'll have a few options:

**Create a Desktop shortcut** \
Self-explanatory, allows you to start the app without opening Terminal yourself.

**Add to PATH** \
Allows you to start the mod manager by typing `h2macmods` into a Terminal.

That's it! You're ready to mod!

### Usage
1. Click `Browse and manage mods` to open the mod browser.
2. Select your mods and press `Enter` or click the row to install.
3. When you're done, press `Esc` or click `Back`.
4. Click `Start modded`.

## Developer Mode
In H2MacMods, you have the option to enable Developer Mode on any profile. You can enable it while creating a new profile, or using the `Toggle dev mode...` button under `Profile options`. This will enable new features in both Hell2Pomegranate and H2MacMods:

### Hell2Pomegranate
- Enables several config values in `Hell2Pomegranate-General.cfg`: `IncludePaths` and `ExcludePaths`.

`IncludePaths` lets you put in a semicolon separated set of paths. On boot, H2Pom will scan/load any repos containing a `thunderstore.toml`.

`ExcludePaths` accepts the same format, but will exclude the directories.

Both values are formatted as such: \
`/abs/path/to/repo; ~/path/to/repo`

#### How Include/Exclude works
If you have a mod in `IncludePaths`, but also installed the normal way, your `IncludePaths` version will supercede the installed one. 

In that case, toggling Developer mode off allows you to switch back to a released version without moving any files around.:::

### H2MacMods
- Enables Developer options, where you can manage your `IncludePaths` and `ExcludePaths`.

- Enables installing a mod from a GitHub release, Github Actions artifact, or downloaded archive.

:::note
Installing an artifact requires having the GitHub CLI installed and authenticated.
:::