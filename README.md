# SecretSpace apt repository

[![Licence](https://img.shields.io/github/license/usermaneGermane/SecretSpace-apt?label=licence)](LICENSE)
[![publish](https://img.shields.io/github/actions/workflow/status/usermaneGermane/SecretSpace-apt/publish.yml?branch=main&label=publish)](https://github.com/usermaneGermane/SecretSpace-apt/actions/workflows/publish.yml)
![Platform: Ubuntu 22.04+ | Debian 12+](https://img.shields.io/badge/platform-Ubuntu%2022.04%2B%20%7C%20Debian%2012%2B-blue)

**The signed apt repository of SecretSpace, an open-source password
manager.** It installs and updates the Linux app and the optional sync
server with apt. SecretSpace keeps your vaults encrypted on your own
devices, with post-quantum protection for the vault keys, and syncs only
through a server you run yourself.

**Install:** the lines are in [Using it](#using-it) below.

| SecretSpace app | Repository | How you get it |
|---|---|---|
| Windows | [SecretSpace-Client-Windows](https://github.com/usermaneGermane/SecretSpace-Client-Windows) | installer from Releases |
| Linux | [SecretSpace-Client-Linux](https://github.com/usermaneGermane/SecretSpace-Client-Linux) | apt, or a .deb from Releases |
| Android | [SecretSpace-Android](https://github.com/usermaneGermane/SecretSpace-Android) | APK from Releases |
| iPhone | [SecretSpace-iOS](https://github.com/usermaneGermane/SecretSpace-iOS) | work in progress: build it yourself |
| Browser extension (Chrome, Edge, Brave, Firefox) | [SecretSpace-Browser](https://github.com/usermaneGermane/SecretSpace-Browser) | fills from the Windows or Linux app |
| Sync server for Windows | [SecretSpace-Server-Windows](https://github.com/usermaneGermane/SecretSpace-Server-Windows) | installer from Releases (optional) |
| Sync server for Linux | [SecretSpace-Server-Linux](https://github.com/usermaneGermane/SecretSpace-Server-Linux) | apt, or a .deb from Releases (optional) |

**Help and contributing:** [questions and ideas (Discussions)](https://github.com/usermaneGermane/SecretSpace-Client-Linux/discussions) · [reporting a security problem](SECURITY.md) · [contributing](CONTRIBUTING.md).

## In more detail

The apt repository for [SecretSpace for Linux](https://github.com/usermaneGermane/SecretSpace-Client-Linux)
(package `secretspace`) and [SecretSpace Server](https://github.com/usermaneGermane/SecretSpace-Server-Linux)
(package `secretspace-server`),
published on GitHub Pages at **https://usermanegermane.github.io/SecretSpace-apt**.
With it, `sudo apt install secretspace` installs SecretSpace and `sudo apt upgrade`
keeps it up to date with everything else.

## Using it

On Ubuntu 22.04 or newer, or Debian 12 or newer:

```bash
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://usermanegermane.github.io/SecretSpace-apt/secretspace.gpg \
  | sudo tee /etc/apt/keyrings/secretspace.gpg > /dev/null
echo "deb [signed-by=/etc/apt/keyrings/secretspace.gpg] https://usermanegermane.github.io/SecretSpace-apt stable main" \
  | sudo tee /etc/apt/sources.list.d/secretspace.list
sudo apt update
sudo apt install secretspace          # the app
sudo apt install secretspace-server   # the sync server
```

On a fresh Ubuntu, `secretspace` may stop with *"has unmet dependencies …
is not installable"* for `python3-tk`, `python3-argon2` or
`python3-pil.imagetk`. That means the package lists were never downloaded
or the *universe* section (where Argon2 is) is off. Run `sudo apt update`,
then `sudo add-apt-repository universe` and `sudo apt update` again, then
install again.

The key is trusted for this repository only (`signed-by`), not for the rest of
your system's sources. Its fingerprint:

```
40CD 8C8D 27FF 73CC 5F66  2DA3 6259 A726 E44C B898
```

To stop using it: `sudo rm /etc/apt/sources.list.d/secretspace.list /etc/apt/keyrings/secretspace.gpg`.
The installed package stays until `sudo apt remove secretspace` (your vaults stay either way).

## What the signature is for

apt downloads the package list (`InRelease`) and then the packages. `InRelease`
holds the SHA-256 of every package list, which holds the SHA-256 of every
`.deb`, and it is signed with the key above. apt refuses a list whose
signature does not match that key, and a package whose checksum does not
match the list. So whoever can change the files on the web server — or sits
between you and it — still cannot get apt to install anything that was not
signed with this key. The key signs nothing else.

## How it is built

Nothing is built here: the `.deb` files are the ones published on the
*Latest* release of each repository in [`repos.txt`](repos.txt), checked
against that release's `SHA256SUMS.txt`.

[`.github/workflows/publish.yml`](.github/workflows/publish.yml) runs on a push
to `main`, by hand (*Actions → publish → Run workflow*, after a release), and
once a day, so a new release reaches apt within a day without anyone pressing
anything. It:

1. downloads the packages ([`fetch.sh`](fetch.sh));
2. lays out `pool/` and `dists/stable/`, writes the indexes with
   `apt-ftparchive`, signs `InRelease` and `Release.gpg` with the private key
   from the `APT_SIGNING_KEY` secret, and checks both signatures with the
   public key in this repository alone ([`build_repo.sh`](build_repo.sh)). A
   secret that is not the key of [`secretspace.asc`](secretspace.asc) fails
   here;
3. publishes it on GitHub Pages; the site is not kept in git;
4. in a clean `ubuntu:24.04` container, adds the repository from the
   published address exactly as above and installs `secretspace`.

A pull request runs step 1 and 2 only.

## The key

An Ed25519 signing key with no expiry and no passphrase, made for this
repository only. The private key is in the `APT_SIGNING_KEY` secret and in
an offline copy kept by the owner, with its revocation certificate.

If it is ever exposed: make a new key, replace `secretspace.asc` and the
secret, publish the revocation, and tell users to fetch the new
`secretspace.gpg` (the commands above, again).

## License

GPL-3.0, the same as SecretSpace. See [LICENSE](LICENSE).
