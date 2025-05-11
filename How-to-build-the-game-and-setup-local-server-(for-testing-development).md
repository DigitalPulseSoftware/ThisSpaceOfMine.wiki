# How to build the game?

Building the game from source code should be quite easy thanks to [xmake](https://xmake.io).

1. Download xmake. On Windows the easiest way is to download and execute the xmake installer from the [releases](https://github.com/xmake-io/xmake/releases/tag/v2.9.9) (called `xmake-vX.Y.Z.win64.exe`), you can also check the [installation manual](https://xmake.io/#/guide/installation).
2. Clone this repository, using a git client (GitHub Desktop, Fork, Git Kraken, ...) or the command-line (`git clone https://github.com/DigitalPulseSoftware/ThisSpaceOfMine.git`).
3. Open a shell in the cloned repository and run:
   1. **If you want to compile the game from the command-line**: `xmake`, it will ask you to install the dependencies, answer `y`.
   2. **If you want to generate a project**: 
     * Visual Studio: `xmake project -k vsxmake`
     * CMakeLists.txt (which you can open in CLion and more): `xmake project -k cmake`
     * Makefile: `xmake project -k make`
     * Ninja: `xmake project -k ninja`
     * XCode: `xmake project -k xcode`
4. Download the assets, the latest assets are available in the [nightly release](https://github.com/DigitalPulseSoftware/ThisSpaceOfMine/releases/tag/0.0.0-nightly) (assets.zip), extract them in your game folder (overwrite the assets folder).
5. (Optional) Copy and rename the `gameconfig.lua.default` file to `gameconfig.lua` (to use a custom API or a custom player token for testing).
6. You should be able to run the game from xmake (`xmake run TSOMGame`) or from the generated project.

If you only want to make client changes you're done, but if you need to setup a server keep reading.

# How to setup a local server?

This Space of Mine was designed with multiple servers and storage solution in mind. However this can be a burden when you simply want to test a server change or develop for the game without needing to setup your [own API instance](https://github.com/DigitalPulseSoftware/ThisAPIOfMine).

The current dev branch has a solution for this (note: the current released version, 0.8.2 doesn't have support for that) : **developer tokens**.

## What are developer tokens?

Developer tokens are a special kind of connection token anyone can obtain from the official TSOM API, giving administrator privileges and the ability to use your player data (saved spaceships) from the official server on your own local server.  
**However, to prevent abuses, developer tokens are read-only and any change you make to your player will not persist in the player database**.

Theses tokens are useful for people wanting to test or develop on the current git version.

**Note that a developer token will redirect you to localhost automatically and won't allow you to connect to the official server**.

# Steps to setup a local server with a developer token:

1. Copy and rename `serverconfig.lua.default` file to `serverconfig.lua` (same for `gameconfig.lua` if you didn't do it)
2. Edit `serverconfig.lua`, set the `ConnectionToken.EncryptionKey` config to `"Unsecure+Developer+Token+Giving+Admin+Perms="`, for example:
```lua
ConnectionToken = {
	EncryptionKey = "Unsecure+Developer+Token+Giving+Admin+Perms="
}
```
3. Edit `gameconfig.lua`, set the `Api.DevMode` config to `true`, for example:
```lua
Api = {
	DevMode = true,
	Url = "https://tsom-api.digitalpulse.software"
}
```
4. Start the server using either the generated project or xmake (`xmake run TSOMServer`).
5. Start the game using either the generated project or xmake (`xmake run TSOMGame`).
6. Simply play from the game, you should get a developer token which will automatically redirect you to your localhost server.
7. Profit.

### How to get a standalone game/server executable (with all DLL included).

Simply execute `xmake install -o target_folder`, xmake will automatically copy all required .dll and folders inside target_folder/bin folder.