OSUtils features a great way to get the name of the OS used by a client.

`fetchOSName` looks in `/etc/os-release` on Linux, and returns the `NAME` field of the file.

Supported OS'es (Unix-Like)
- [x] Ubuntu
- [x] Arch
- [x] Debian
- [x] FreeBSD
- [x] basically anything systemd.

If the OS is just named "Linux", `fetchOSName` will return "Generic Linux"

If the file does not exist, or is invalid, but we are sure that this is a Unix-Like OS, you might get "Generic Unix-Like OS" or "Unknown OS".

On Windows/Mac, you will just receive the value of `"os.name"`, which is usually good enough.


