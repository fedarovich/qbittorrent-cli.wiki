# Getting Started

## Installation
[Install](Setup-Intro) qBittorrent CLI if you have not done it yet.

## Enabling qBittorrent web access
qBittorrent CLI is a command line interface for remote qBittorrent instances. In order to use it, the web access must be enabled in qBittorrent.

If you already use qBittorrent web UI, you already have web access enabled, so no additional steps are needed.

### How to enable web access
1. Open qBittorrent.
1. In the main menu go to **Tools** > **Options...**
   ![Tools > Options](qBittorrent-Options.png)

1. Select **Web UI** in the panel on the left side of the window.
   ![Web UI](qBittorrent-WebUI-Options.png)

1. Check the **Web User Interface (Remote control)** option.

1. Choose the **port** (8080 by default).
1. Enter the **username** (*admin* by default) and **password** (*adminadmin* by default).
1. Optionally enable authentication bypass for localhost and whitelisted networks.
1. Press OK to save changes.

## Using qBittorrent CLI
First of all let's get a list of torrents.

In order to that, you will need `qbt torrent list` command.
It accepts the following parameters:
* `--username` user name, e.g `--username admin`
* `--password` user password, e.g. `--password adminadmin`
* `--url` qBittorent web UI address, e.g. `--url http://localhost:8080`

So in order to get the list of torrents from the local instance of qBittorrent with the default settings, you may use the following command:

```
qbt torrent list --username admin --password adminadmin --url http://localhost:8080
```

Wait! It looks too wordy for the daily use. But wait a moment, we'll simplify it now.

First of all, if you have enabled authentication bypass in your qBittorrent, you can skip username and password at all. But even if you haven't, you can configure default username and password which will be used automatically. 

In order to set default username run the following command:

```
qbt settings set username YourLogin
```
where YourLogin must be substituted with your actual login.

In order to set default password run the following command:
```
qbt settings set password
```
and the application will ask you to enter your password.

You can also set the default URL:
```
qbt settings set url http://someaddress:8000
```

> You must always use full absolute URL with HTTP or HTTPS scheme.

So now when you have your default settings set, you can run the simple command to get the list of torrents:
```
qbt torrent list
```

Now let's add some torrents. Just `cd` to the folder where your `.torrent` file resides and type the following command:
```
qbt torrent add file some.torrent
```
Of course, you can use an absolute or relative path to the torrent file too.

