![smbclient-ng, part of The Manticore Project](./.github/banner.png)

<p align="center">
    A cross-platform SMB client to browse shares, search directories, and transfer files from an interactive shell.
    <br>
    <a href="https://github.com/TheManticoreProject/smbclientng/actions/workflows/commit.yaml" title="Build and test on commit"><img alt="Build and test on commit" src="https://github.com/TheManticoreProject/smbclientng/actions/workflows/commit.yaml/badge.svg"></a>
    <img alt="GitHub release (latest by date)" src="https://img.shields.io/github/v/release/TheManticoreProject/smbclientng">
    <a href="https://twitter.com/intent/follow?screen_name=podalirius_" title="Follow"><img src="https://img.shields.io/twitter/follow/podalirius_?label=Podalirius&style=social"></a>
    <a href="https://www.youtube.com/c/Podalirius_?sub_confirmation=1" title="Subscribe"><img alt="YouTube Channel Subscribers" src="https://img.shields.io/youtube/channel/subscribers/UCF_x5O7CSfr82AfNVTKOv_A?style=social"></a>
    <br>
</p>

## Features

- [ ] `acls`: List ACLs of files and folders in the current directory. Syntax: `acls`
- [x] `bat`: Pretty prints the contents of a remote file. Syntax: `bat <file>`
- [x] `bhead`: Pretty prints the first n lines of a remote file. Syntax: `bhead [-n <lines>] <file>`
- [x] `btail`: Pretty prints the last n lines of a remote file. Syntax: `btail [-n <lines>] <file>`
- [x] `cat`: Get the contents of a remote file. Syntax: `cat <file>`
- [x] `cd`: Change the current working directory. Syntax: `cd <directory>`
- [x] `close`: Closes the SMB connection to the remote machine. Syntax: `close`
- [x] `connect`: Connect to the remote machine (useful if connection timed out). Syntax: `connect`
- [x] `dir`: List the contents of the current remote working directory (alias of `ls`). Syntax: `dir`
- [x] `exit` (alias `quit`): Exits the interactive shell. Syntax: `exit`
- [x] `find`: Search for files in a directory hierarchy. Syntax: `find [-name PATTERN] [-iname PATTERN] [-type f|d] [-maxdepth N] [-mindepth N] [-ls] [PATH ...]`
- [x] `get`: Get a remote file. Syntax: `get <file> [local_file]`
- [x] `head`: Get the first n lines of a remote file. Syntax: `head [-n <lines>] <file>`
- [x] `help`: Displays this help message. Syntax: `help [command]`
- [x] `history`: Displays the command history. Syntax: `history [--contains <string>] [--clear]`
- [x] `info`: Get information about the server or the share. Syntax: `info <--server|--share>`
- [x] `lbat`: Pretty prints the contents of a local file. Syntax: `lbat <file>`
- [x] `lcat`: Print the contents of a local file. Syntax: `lcat <file>`
- [x] `lcd`: Changes the current local directory. Syntax: `lcd <directory>`
- [x] `lcp`: Create a copy of a local file. Syntax: `lcp <srcfile> <dstfile>`
- [x] `lls`: Lists the contents of the current local directory. Syntax: `lls [directory]`
- [x] `lmkdir`: Creates a new local directory. Syntax: `lmkdir <directory>`
- [x] `lpwd`: Shows the current local directory. Syntax: `lpwd`
- [x] `lrename`: Renames a local file. Syntax: `lrename <oldfilename> <newfilename>`
- [x] `lrm`: Removes a local file. Syntax: `lrm <file>`
- [x] `lrmdir`: Removes a local directory. Syntax: `lrmdir <directory>`
- [x] `ls`: List the contents of the current remote working directory. Syntax: `ls [directory]`
- [x] `ltree`: Displays a tree view of the local directories. Syntax: `ltree [directory]`
- [x] `metadata`: Get metadata about a file or directory. Syntax: `metadata <file|directory>`
- [x] `mget`: Download every remote file matching a wildcard mask. Syntax: `mget <mask>`
- [x] `mkdir`: Creates a new remote directory. Syntax: `mkdir <directory>`
- [ ] `module`: Loads a specific module for additional functionalities. Syntax: `module <name>`
- [x] `mount`: Creates a mount point of the remote share on the local machine. Syntax: `mount <remote_path> <local_mountpoint>`
- [x] `mv` (alias `rename`, `move`): Move or rename a remote file or directory. Syntax: `mv <source> <destination>`
- [x] `put`: Put a local file or directory in a remote directory. Syntax: `put <local_file> [remote_file]`
- [x] `pwd`: Print the current remote working directory. Syntax: `pwd`
- [x] `reconnect`: Reconnect to the remote machine (useful if connection timed out). Syntax: `reconnect`
- [x] `reset`: Reset the TTY output, useful if it was broken after printing a binary file on stdout. Syntax: `reset`
- [x] `rget`: Recursively download a remote directory tree. Syntax: `rget [directory]`
- [x] `rm` (alias `del`): Removes a remote file. Syntax: `rm <file>`
- [x] `rmdir`: Removes a remote directory. Syntax: `rmdir <directory>`
- [ ] `sessions`: Manage the SMB sessions. Syntax: `sessions [interact|create|delete|execute|list]`
- [x] `shares`: Lists the SMB shares served by the remote machine. Syntax: `shares [-R]`
- [x] `sizeof`: Recursively compute the size of a folder. Syntax: `sizeof [directory|file]`
- [x] `tail`: Get the last n lines of a remote file. Syntax: `tail [-n <lines>] <file>`
- [x] `tree`: Displays a tree view of the remote directories. Syntax: `tree [directory]`
- [x] `umount`: Removes a mount point of the remote share on the local machine. Syntax: `umount <local_mount_point>`
- [x] `use`: Select an SMB share. Syntax: `use <sharename>`

## Installation

Build from source with Go 1.25 or newer.

```sh
git clone https://github.com/TheManticoreProject/smbclientng.git
cd smbclientng
go build -o manticore-smbclient-ng .
```

On Windows, use `go build -o manticore-smbclient-ng.exe .`. New assets on
[GitHub Releases](https://github.com/TheManticoreProject/smbclientng/releases) use
`manticore-smbclient-ng-<os>-<arch>` with an `.exe` extension on Windows. The `v1.0.0`
assets use the `smbclient-ng-` prefix.

## Usage

```text
$ ./manticore-smbclient-ng --help
               _          _ _            _
 ___ _ __ ___ | |__   ___| (_) ___ _ __ | |_      _ __   __ _
/ __| '_ ` _ \| '_ \ / __| | |/ _ \ '_ \| __|____| '_ \ / _` |
\__ \ | | | | | |_) | (__| | |  __/ | | | ||_____| | | | (_| |
|___/_| |_| |_|_.__/ \___|_|_|\___|_| |_|\__|    |_| |_|\__, |
    by @podalirius_                             v1.0.0  |___/

Usage: manticore-smbclient-ng [--debug] [--domain <string>] [--user <string>] [--password <string>] [--no-pass] [--hashes <string>] [--use-kerberos] [--timeout <string>] [--advertised-name <string>] --host <string> [--port <tcp port>] [--nbt]

  --debug         Debug mode. (default: false)

  Authentication:
    -d, --domain <string>   Windows domain to authenticate to. Use '.' for local accounts. (default: ".")
    -u, --user <string>     Required SMB username. Supports DOMAIN\user. (default: "")
    -p, --password <string> Password to authenticate with. Prompted for when no secret is given. (default: "")
    --no-pass               Do not prompt for a password (authenticate with an empty one). (default: false)
    --hashes <string>       NT/LM hashes for pass-the-hash, format is [LMhash:]NThash. (default: "")

  Connection Settings:
    -k, --use-kerberos             Use Kerberos authentication (currently unsupported by this client). (default: false)
    -T, --timeout <string>         Timeout in seconds of each connection attempt (TCP connect and dialect negotiation). (default: "3")
    -a, --advertised-name <string> Machine name advertised to the server during authentication. (default: "")

  Target:
    -H, --host <string>   IP address or hostname of the SMB server to connect to.
    -P, --port <tcp port> Port number to connect to on the SMB server. (default: 445)
    --nbt                 Use NetBIOS (NBT) transport (currently unsupported). (default: false)
```

Connect to an SMB server. The client prompts for the password when you supply a username without a secret.

```sh
./manticore-smbclient-ng --host 10.0.0.201 --domain LAB --user reader
```

In the shell, enter `help` to list commands and `help <command>` to see details.

```text
■[\\10.0.0.201\]> help get
│
│ ■ get ────────────┤ Get a remote file.
│                   │ Syntax: 'get <file> [local_file]'
│
```

## Demonstration

This session lists shares and reads a file from a local SMB test server. Set `SMBCLIENT_PASSWORD` to the password for the test account before running it.

```sh
./manticore-smbclient-ng --host 127.0.0.1 --port 38589 --domain LAB --user reader -p "$SMBCLIENT_PASSWORD" <<'SMB_COMMANDS'
shares
use files
ls
cat hello.txt
exit
SMB_COMMANDS
```

```text
[2026-12-29 22h31m29s.665870] INFO: Connected and authenticated to 127.0.0.1:38589.
Share  Visibility  Type          Description
files  Visible     DISKTREE
IPC$   Hidden      IPC, SPECIAL  Remote IPC
-a------    32.00 B  2026-12-29 21:31  hello.txt
Hello from the local SMB share.
```

![smbclient-ng interactive session](./.github/example.png)

## Contributing

Pull requests are welcome. Feel free to open an issue if you want to add other features.

## Credits

- [Remi GASCOU (Podalirius)](https://github.com/p0dalirius) for the original [smbclient-ng](https://github.com/p0dalirius/smbclient-ng), which this Go implementation builds on using the [Manticore SMB stack](https://github.com/TheManticoreProject/Manticore).
