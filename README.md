# Echo Keep-Alive

**Echo Keep-Alive** helps maintain an active Bluetooth audio connection to a paired Amazon Echo device by keeping an audio stream active.

## Download

**Latest release: v1.0.0**

- [Download Echo Keep-Alive for Windows (ZIP)](https://github.com/Krishker/Echo-Keep-Alive-Downloads/releases/download/v1.0.0/Echo-Keep-Alive-v1.0.0-Windows-x64.zip)
- [Download SHA-256 checksums](https://github.com/Krishker/Echo-Keep-Alive-Downloads/releases/download/v1.0.0/SHA256SUMS.txt)
- [View release details](https://github.com/Krishker/Echo-Keep-Alive-Downloads/releases/tag/v1.0.0)

The official downloadable package is the Windows ZIP listed above. GitHub may also display automatically generated source-code archives for this distribution repository. Those archives are not the official application installer.

## System requirements

- Windows 10 or Windows 11
- 64-bit Windows
- .NET Framework 4.8
- A compatible Bluetooth audio device

## Installation

1. Download the Windows ZIP package.
2. Extract the entire ZIP archive into a folder.
3. Keep the executable and its accompanying files together.
4. Run `EchoKeepAlive.exe`.

Do not move the executable out of the extracted folder or remove its accompanying dependencies.

## Verify the download

The SHA-256 checksum for the official v1.0.0 ZIP is:

```text
1D546800D9E032FEDDD6AA6B41CB6D38A4A015D5948CEB57C6153858C6F94E77
```

In PowerShell, run this from the folder containing the downloaded ZIP:

```powershell
Get-FileHash .\Echo-Keep-Alive-v1.0.0-Windows-x64.zip -Algorithm SHA256
```

Compare the resulting hash with the value above or the published `SHA256SUMS.txt` file.

## Windows security notice

The application is not digitally signed. Windows SmartScreen or other security software may therefore display a warning when you first run it.

Do not bypass a security warning unless you have independently verified that you obtained the application from the official release and that its checksum matches.

## Licensing

Echo Keep-Alive is proprietary software. All rights are reserved by its copyright holder.

Third-party components are subject to their respective licences. The distributed package includes `PROPRIETARY-NOTICE.txt` and `THIRD-PARTY-NOTICES.txt`.

## Release history

See [RELEASE_NOTES.md](./RELEASE_NOTES.md) for version history.