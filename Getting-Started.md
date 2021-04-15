This library has full Unity3D integration and custom editor scripts to help enhance your usage with the library. Please note there are some technical limitations with Unity3D however:

* .NET 2.0+ is required (no subset).
* Newtonsoft.Json is required.
* Native Named Pipe Wrapper is required.
* Luckily the provided Unity Package handles all this for you.

## Download
Use the automatically built `.UnityPackage` that can be found in the artifacts of the AppVoyer build. This contains the extra dependencies for the platform and full editor support to make it easier to use.

Download Package and import into your project [[Github](https://github.com/fenwikk/unity-discord-rpc/releases) / [Unity Asset Store](http://u3d.as/2uii)]

## Importing
Import the unity package normally and make sure all content is selected. Once imported you may get the following warning. This library does not support the .NET 2.0 Subset and requires the full .NET 2.0 or greater. Proceeding with Yes will convert the project automatically to .NET 2.0.

![Import Error](https://i.imgur.com/noRnm33.png)

# Creating a Manager
The Discord Manager is a wrapper class around the DiscordRpcClient. It will handle the initialization, deinitialization, and event invoking for you automatically.

Create a new Discord Manager in your very first loaded scene by following `GameObject -> Discord Manager`.

![Import Settings](https://i.imgur.com/rRsGCf2.png)

# Discord Manager Inspector
Once created, a new object will appear in your scene. You can only have 1 Discord Manager at a time and any extras will automatically be deleted. The manager has some default values but will need to be configured for your application.

| Property            | Description                                                                                                                                              |
|---------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| Application ID      | The Client ID of your Discord App created in the Developer Portal                                                                                        |
| Steam ID            | A optional Steam App ID of your game. This will let Discord launch your game through the steam client instead of directly when using the Join & Spectate |
| Target Pipe         | The pipe your Discord Client is running on. If you have 2 clients running for testing purposes, you can switch which client the game connects to         |
| Log Level           | The level of logging to receive from the DiscordRpcClient                                                                                                |
| Register Uri Scheme | Registers a custom URI scheme so Discord can launch your game. Only required if using the Join & Spectate feature                                        |
| Active              | If enabled, the Discord Manager will create a connection and maintain it                                                                                 |
| State               | The current state of the connected client. These values are generally Read-Only Configuration                                                            |


## Usage
Setting Rich Presence is done via your game code. It is up to you on how you implement it, but as an example from the Survival Shooter example by Unity3D:

```CSharp
public void UpdatePresence()
{
    presence.state = sceneName;
    presence.largeAsset = new DiscordAsset()
    {
        image = health.isDead ? "dead" : "alive",
        tooltip = health.currentHealth + "HP"
    };
    presence.smallAsset = new DiscordAsset()
    {
        image = "ab",
        tooltip = health.currentHealth + "Arthur Blue" // Game name
    };
    DiscordManager.current.SetPresence(presence);
}
```

## Further Reading
If you wish to implement the Join and Spectate feature within your project (those buttons), please read [Joining & Spectating](https://github.com/fenwikk/unity-discord-rpc/wiki/Join-Spectate) to get started.