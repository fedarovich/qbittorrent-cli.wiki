# qBittorrent CLI packages

qBittorrent CLI is a cross-platform application created using .Net Core 2.0, thus it can run on any platform .Net Core, .Net Framework or Mono supports.

There are two kind of packages: **platform-specific** and **platform-agnostic**.

## Platform-specific packages
Platform-specific packages are compiled to be used on the certain platforms without the need to install .Net Core runtime. It is **recommended** to use a platform-specific package for your platform in most cases.

The following platform-specific packages are provided at the moment:

| Package | OS | x86 | x64 | ARM |
| ------- | -- | --- | --- | --- |
| qbt-win-x86-*version*.zip | [Windows 7 SP1 or later](Setup-Windows) | ✓ | ✓ |   |
| qbt-win-x64-*version*.zip | [Windows 7 SP1 or later](Setup-Windows) |   | ✓ |   |
| qbt-linux-x64-*version*.tar.gz | [Linux](Setup-Linux) |    | ✓ |   |
| qbt-linux-arm-*version*.tar.gz | [Linux](Setup-Linux) |    |   | ✓ |
| qbt-osx-x64-*version*.tar.gz | [Mac OS X 10.12 or later](Setup-MacOSX) |    | ✓ |   |

## Platform-agnostic packages
Platform-agnostic packages are much more lightweight themselves but required .Net runtime to be installed. These packages can be run on any platform where .Net Core or .Net Framework is available.

| Package | Required Runtime |
| ------- | ---------------- |
| qbt-netcore20-*version*.zip | .Net Core 2.0 or later |
| qbt-netcore20-*version*.tar.gz | .Net Core 2.0 or later |
| qbt-netfx46-*version*.zip | **On Windows:** .Net Framework 4.6 or later (*included in Windows 10, available as a separate download for Windows 7 SP1 or later.*) <br/> **On Linux & Mac OS X:** [mono 5.4 or later](http://www.mono-project.com)  |


## Choosing between platform-specific and platform-agnostic packages
In most case you **should install platform-specific packages**. Though they are larger than platform-agnostic packages, they don't depend on the installed runtime environment and thus more stable and easier to maintain.

You should consider installing platform-agnostic packages if your operating system or CPU architecture is not supported by a platform-specific package. For example, you have an x86 version of Ubuntu 12.04. There is no platform-specific package for this platform but you can still download qbt-netfx46-*version*.zip package and run it using [mono](http://www.mono-project.com).

 # Next Topics
* [Installing qBittorrent CLI on Windows](Setup-Windows)
* [Installing qBittorrent CLI on Linux](Setup-Linux)
* [Installing qBittorrent CLI on Mac OS X](Setup-MacOSX)
* [Installing platform-agnostic packages](Setup-PlatformAgnostic)