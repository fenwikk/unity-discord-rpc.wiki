This is a C# implementation of the Discord RPC library which was originally written in C++. This avoids having to use the official C++ and instead provides a managed way of using the Rich Presence within the .NET environment*.

This library supports all features of the Rich Presence that the official C++ library supports, plus a few extras:

* **Message Queuing**
* **Threaded Reads**
* **Managed Pipes**
* **Error Handling & Error Checking with automatic reconnects**
* **Events from Discord** (such as presence update and join requests)
* **Full Rich Presence Implementation** (including Join / Spectate)
* **Inline Documented** (for all your intelli-sense needs)
* **Helper Functionality** (eg: AvatarURL generator from Join Requests)
* **Ghost Prevention** (Tells discord to clear the RP on disposal)
* **Full Unity3D Editor** (Contains all the tools, inspectors, and helpers for a Unity3D game all in one package).
* **Editor Rich Presence** (Rich Presence for Unity to show off what you're working on)

## Quick Start
Check out the [Getting Started](https://github.com/fenwikk/unity-discord-rpc/wiki/Getting-Started) article on how to get your Rich Presence working. Here is a summary of what is given:

1. Download on GitHub or Unity Asset Store
2. Create a new Discord Manager in your very first loaded scene by following `GameObject -> Discord Manager`
3. Send Presence: `client.SetPresence(presence);`