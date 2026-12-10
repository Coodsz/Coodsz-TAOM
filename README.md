# Coodsz TAOM

> **These tools have moved.** Haterade and the TAOM team now release the TAOM Server Tool and Client Launcher. Get the newest version from the [TAOM team's release page](https://github.com/haterade22/TAOM-CoopTools-Releases/releases). Bug reports for TAOM in Coop go there too. The releases here are older versions.

Client launcher and dedicated server tool for playing Mount & Blade II: Bannerlord with TAOM and Coop.

I made these tools for ease of access. I am not affiliated with the TAOM team. They are here so hosting and playing with friends is easier.

Works with Bannerlord **1.5.7**, Coop **v0.1.8** and TAOM **2.0.41 or newer**. The tools carry TAOM.CoopCompat for TAOM 2.0.41 and 2.0.42 and install the one that matches your TAOM. Bannerlord **1.4.8** still works with its own set (see below).

## What it looks like

![Coodsz TAOM Server Tool dashboard](images/server-tool-dashboard.png)

The Server Tool dashboard. Start the server here and see the mods, versions and the addresses your friends can use.

![Coodsz TAOM Client Launcher Play page](images/client-launcher-play.png)

The Client Launcher Play page. It checks Bannerlord, TAOM and Coop, says what to fix, then joins the server.

![Coodsz TAOM Server Tool Mods page](images/server-tool-mods.png)

The Server Tool Mods page, with the load order and how each mod works in Coop.

## Download

Download the programs from the [latest release](https://github.com/Coodsz/Coodsz-TAOM/releases/latest).

- `Coodsz-TAOM-Tools-vX.Y.Z.zip` holds both programs, the Client Launcher and the Server Tool
- Or take only the one you need: `Coodsz-TAOM-Client-Launcher-vX.Y.Z.zip` for players, `Coodsz-Dedicated-TAOM-Server-Tool-vX.Y.Z.zip` for the person hosting

The X.Y.Z is the version number of the latest release. Always take the newest files. Unzip before you open anything, and give each Coodsz zip its own folder.

Already have the tools? Click **Install update** in the tool when it shows up. It shows a progress bar, then the tool closes and opens again on the new copy. Your saved paths and password stay.

## What you need

You need your own legal Steam copy of Bannerlord. Everyone uses the same Bannerlord, Coop and TAOM versions as the host. None of these are included here.

**Bannerlord 1.5.7**
- Coop v0.1.8 from Coop's GitHub release (it is not on the Steam Workshop): https://github.com/Bannerlord-Coop-Team/BannerlordCoop/releases/tag/v0.1.8
- Players unzip `BannerlordCoop-v0.1.8.zip` so `SubModule.xml` sits in `Modules\Coop` inside the Bannerlord folder
- The host also gets the Coop v0.1.8 dedicated server, linked in `manifest.json` on that same release, and clicks **Prepare server** in the Server Tool
- TAOM 2.0.41 or newer. The public TAOM 2.0.42 download includes Armory 2.0.41, so keep that Armory folder
- **Install or repair TAOM** in the Client Launcher installs the matching TAOM.CoopCompat. You don't download it yourself

**Bannerlord 1.4.8**
- TAOM 2.0.29.5 (all four modules), Coop 0.1.6 and TAOM.CoopCompat 0.3.25
- Coop 0.1.6 comes from Coop's GitHub release, since the Workshop has a newer Coop: https://github.com/Bannerlord-Coop-Team/BannerlordCoop/releases/tag/v0.1.6
- The tools have TAOM.CoopCompat 0.3.25 built in

Install the .NET 8 Desktop Runtime, x64, if Windows asks for it: https://dotnet.microsoft.com/download/dotnet/8.0

## How to play and host

The full steps to install, join and host are in [Coodsz-TAOM-Instructions.txt](Coodsz-TAOM-Instructions.txt), and the same steps are in `README.-.Instructions.txt` in each release (**PART 1** for players, **PART 2** for hosts).

The Client Launcher clears the Windows download mark on the mod DLLs by itself before every launch. If the game closes, click **Send crash report** on the red bar, or **Send my logs** any time. You see every file first, and addresses, Steam IDs and passwords are removed from the text files.

On the Server Tool, wait until the log says **SERVING**. Closing the Server Tool and opening it again still shows SERVING when that server is still running.


## License

These tools are free to use for playing and hosting Bannerlord Coop with your friends and community. All rights reserved by Coodsz.

Without written permission you may not use them to make money (paid servers, server rental, paid or donation locked access, selling or bundling), decompile or copy how they work to make a similar tool, upload them anywhere other than these GitHub releases, or share changed copies. To ask, contact Coodsz on Discord (Coodsz) or on GitHub (github.com/Coodsz).

The full text is in [LICENSE.txt](LICENSE.txt). Code from other people keeps its own license (see THIRD-PARTY-NOTICES.md where present), and bundled mods stay under their authors' terms.
