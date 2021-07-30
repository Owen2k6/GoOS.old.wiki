# This Documentation will show you how to make an application for GoOS

Essentials:

Visual Studio 2019

You will need CosmosOS Development kit (Luckily, im hosting a zip containing all the needed files to build the dev kit)
https://mega.nz/file/mNJWyJLY#QZ98VeI_tdPtvFBJAjJ7t16rsheV7vjDQjoGtvSpi_I

### How to install CosmosOS Dev kit
1. extract the zip to any location on your PC
2. Make sure Visual Studio 2019 is closed.
3. open CosmosOS/Cosmos/install-VS2019.bat
4. wait for everything to auto compile and install
D O N E


# Preparing The app

Create a file named "APPNAME.cs" (Replace APPNAME with your application name)

Tag the essential USING lines.
where you see seperations, place it on a new line. 

`using System;`
`using System.Collections.Generic;`
`using System.Text;`
`using Sys = Cosmos.System;`
`using Cosmos.Core;`
`using Cosmos.System.Graphics;`
`using Cosmos.System.FileSystem;`
`using Cosmos.System.FileSystem.VFS;`
`using Cosmos.Debug.Kernel;`
`using Cosmos.HAL.Drivers.PCI.Video;`
`using Cosmos.System.Network;`
`using System.IO;`
`using Cosmos.System.Network.IPv4.UDP.DHCP;`
`using Cosmos.System.Network.IPv4.TCP;`
`using Cosmos.System.Network.Config;`
`using Cosmos.HAL;`
`using Cosmos.System.Network.IPv4;`
`using Cosmos.System.Network.IPv4.UDP.DNS;`
`using Cosmos.System.Network.IPv4.TCP.FTP;`
`using Cosmos.System.Emulation;`
`using Cosmos;`
`using Cosmos.HAL.Drivers.USB;`
`using Cosmos.HAL.Drivers.PCI;`
`using Cosmos.HAL.Drivers;`
`using Cosmos.HAL.Network;`
`using Cosmos.Common.Extensions;`
`using Cosmos.Common;`
`using Cosmos.Core.Memory;`
`using Cosmos.Core.IOGroup;`


^Required to use any code that will operate with GoOS^

Now, you will need to add the codelines to make it work with GoOS


`//Replace APP NAME with a valid name that you will enter in the console to run. `
`else if (input.ToLower() == "APP NAME")`
`{`
`}`

# Useful code

`Console.WriteLine();` - This codeline is used to show text on the screen (within the brackets of the code, "text" to print static text or put the name of a variable to show the results of a variable)