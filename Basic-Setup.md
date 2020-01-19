To start using ADBSharp import the NUGet package and create an instance of the ADBSharp class:

```csharp
using NUDev.ADBSharp;
// in your main function...
ADBSharp adb = new ADBSharp();
```

Then, download the Android platform tools from [here](https://dl.google.com/android/repository/platform-tools-latest-windows.zip) and extract them into a directory. After that, set your ADB instance's `adbPath` to:

`adb.adbPath = "<Path to ADB folder>\\platform-tools\\adb.exe";`

Optionally set the Fastboot path:

`adb.fbPath = "<Path to ADB folder>\\platform-tools\\fastboot.exe";`

You can make your program do that automatically using this function (requires the DotNetZip NUGet package):
```csharp
void DownloadADB() {
    using (var client = new System.Net.WebClient()) {
        client.DownloadFile("https://dl.google.com/android/repository/platform-tools-latest-windows.zip", "plat.zip");
        using (Ionic.Zip.ZipFile zip = Ionic.Zip.ZipFile.Read("plat.zip")) {
            zip.ExtractAll(System.IO.Path.GetTempPath() + "\\unzipPlat",
            Ionic.Zip.ExtractExistingFileAction.DoNotOverwrite);
        }
    }
}
// in your main function...
DownloadADB();
adb.adbPath = System.IO.Path.GetTempPath() + "\\unzipPlat\\platform-tools\\adb.exe";
adb.fbPath = System.IO.Path.GetTempPath() + "\\unzipPlat\\platform-tools\\fastboot.exe";
```

Now let's run a basic command.

```csharp
adb.RunAdb("devices");
Console.WriteLine(adb.stdout);
```


