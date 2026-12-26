---
description: "Install the Keystone Scanner on a developer's computer or a build server with an MSI, a DEB, an RPM, a ZIP or a tar.gz, keep its API key safe, check the connection and run the first scan."
tags: [Keystone, Scanning Fabric, Installation, CI]
publishedAt: "2026-12-24"
updatedAt: "2026-12-24"
---

# Install the Keystone Scanner

The Keystone Scanner is a program for a terminal or a pipeline. It scans the source code in a folder and answers whether it passes the gate of the repository. It has no service, opens no port and runs only when somebody starts it. A [scanner Node](configure-scanner-nodes.md) is something else: it runs all the time and takes its work from the Control Plane.

| You want to | Read |
| --- | --- |
| Put the program on a computer | [Install the package](#install-the-package) |
| Keep the API key out of your commands | [Save the API key](#save-the-api-key) |
| Know whether everything fits | [Check the connection](#check-the-connection) |
| Scan your code | [Run the first scan](#run-the-first-scan) |
| Use it in a pipeline | [Use it in a pipeline](#use-it-in-a-pipeline) |
| Set the address once for all users | [Set the address for the whole computer](#set-the-address-for-the-whole-computer) |
| Update or remove it | [Update or remove the scanner](#update-or-remove-the-scanner) |

## Before you begin

- A registered repository and its project key. See [Register a repository](../repositories/register-a-repository.md).
- An API key made with the preset **Keystone pipeline key**. Keystone refuses a key that can do anything else, or that belongs to one application. Whoever makes it needs `keystone_scans:execute`, `keystone_findings:read` and `keystone_targets:read`, and the key works only as long as this person has them. See [Create an API key](/docs/platform/identity/create-an-api-key.md).
- The key chosen under **Pipeline keys** of the repository. A key reaches only the repositories where it was chosen. See [Choose the pipeline keys](../repositories/register-a-repository.md#choose-the-pipeline-keys).
- The HTTPS address of your Control Plane, for example `https://cp.example.com:8443`.
- A 64-bit computer with an Intel or AMD processor: Windows 10 or 11, Windows Server 2019 or newer, or a Linux with `glibc` 2.28 or newer.
- Git 2.15 or newer, when the folder you scan is a Git checkout. A folder that is no checkout needs none.

## Install the package

Open **Discover**, **Repositories**, **Repository & CI** and select **Keystone Scanner**. Choose the system and the package, and download it. The scanner is also in PolarStrike Cloud. See [Download the software](/docs/platform/download-software.md).

Compare the SHA-256 of your file with the one beside the download. `sha256sum <file>` shows it on Linux, and `Get-FileHash <file>` in PowerShell. When they differ, do not install the file. See [Check the file](/docs/platform/download-software.md#check-the-file).

Run the command in the folder of the download, with its version in place of `1.0.0`.

{% tabs %}
{% tab title="Debian and Ubuntu" %}
```sh
sudo apt install ./polarstrike-keystone-scanner-1.0.0-linux-amd64.deb
```
{% endtab %}
{% tab title="Red Hat and Fedora" %}
```sh
sudo dnf install ./polarstrike-keystone-scanner-1.0.0-linux-amd64.rpm
```
{% endtab %}
{% tab title="SUSE" %}
```sh
sudo zypper install ./polarstrike-keystone-scanner-1.0.0-linux-amd64.rpm
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
```powershell
(Start-Process msiexec.exe -Wait -PassThru -ArgumentList '/i polarstrike-keystone-scanner-1.0.0-windows-amd64.msi /qn /norestart').ExitCode
```

It prints 0 when it is done. You can also open the MSI and follow it.
{% endtab %}
{% endtabs %}

`zypper` checks the signature of the package. So import our key first, once on each host. See [The key for RPM packages](/docs/platform/download-software.md#the-key-for-rpm-packages).

The package puts `keystone-scanner` into the `PATH`. Open a new terminal, and check the scanner and Git:

```sh
keystone-scanner --version
git --version
```

### Install without a package manager

A ZIP or a tar.gz runs from any folder. Put it where only administrators can change it, so nobody can exchange the program.

{% tabs %}
{% tab title="Linux" %}
```sh
sudo mkdir -p /opt/PolarStrike
sudo tar -xzf polarstrike-keystone-scanner-1.0.0-linux-amd64.tar.gz -C /opt/PolarStrike --no-same-owner
/opt/PolarStrike/polarstrike-keystone-scanner/bin/keystone-scanner --version
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
```powershell
Expand-Archive .\polarstrike-keystone-scanner-1.0.0-windows-amd64.zip -DestinationPath "$env:ProgramFiles\PolarStrike" -Force
& "$env:ProgramFiles\PolarStrike\polarstrike-keystone-scanner\bin\keystone-scanner.exe" --version
```
{% endtab %}
{% endtabs %}

An unpacked archive is not in the `PATH`. Call the program with its full path, as in the last line.

## Save the API key

Keep the API key in a file that only you can read. These commands ask for it, so it is in no command and no history.

{% tabs %}
{% tab title="Linux" %}
```sh
(umask 077; trap 'stty echo' EXIT; trap 'exit 130' HUP INT TERM; printf 'API key: '; stty -echo; IFS= read -r key; echo; rm -f ~/.keystone-key && printf '%s' "$key" > ~/.keystone-key)
```
{% endtab %}
{% tab title="Windows, PowerShell" %}
```powershell
[IO.File]::WriteAllText("$HOME\.keystone-key", [Net.NetworkCredential]::new('', (Read-Host 'API key' -AsSecureString)).Password)
```
{% endtab %}
{% endtabs %}

On Linux, only the owner may read the file. The scanner refuses one that others can read. Never keep the file in the folder that you scan, and never commit it.

## Check the connection

Run this in the folder of the source code. Put your address in the place of `cp.example.com`, and your project key in the place of `payments-api`.

{% tabs %}
{% tab title="Linux" %}
```sh
keystone-scanner doctor --control-plane-url https://cp.example.com:8443 --api-key-file ~/.keystone-key --project-key payments-api
```
{% endtab %}
{% tab title="Windows, PowerShell" %}
```powershell
keystone-scanner doctor --control-plane-url https://cp.example.com:8443 --api-key-file "$HOME\.keystone-key" --project-key payments-api
```
{% endtab %}
{% endtabs %}

It checks the folder, Git, the address, the certificate, the API key and its rights, the project and the version, and scans nothing. Each line begins with **good**, **bad** or **not tested**. The last line says whether a scan works.

When this computer does not trust the certificate of the Control Plane, add `--ca-file` with the certificate file of your authority. Then only this authority is trusted.

## Run the first scan

Use the same options with `scan`:

{% tabs %}
{% tab title="Linux" %}
```sh
keystone-scanner scan --control-plane-url https://cp.example.com:8443 --api-key-file ~/.keystone-key --project-key payments-api
```
{% endtab %}
{% tab title="Windows, PowerShell" %}
```powershell
keystone-scanner scan --control-plane-url https://cp.example.com:8443 --api-key-file "$HOME\.keystone-key" --project-key payments-api
```
{% endtab %}
{% endtabs %}

The scanner reads the code on this computer, removes secret values, sends the result and waits for the decision. The source code itself is not sent. A process of its own reads the code, which gets neither the API key nor a connection. Then the scanner shows the findings, the worst first, and a link to the run in the Console. The run is also in [Scans](../scans/README.md), with the trigger **CI / client**.

A second run on the same code shows the finished result. Add `--new-scan` to scan it again.

To leave out the project key, write it into a file beside your code with `keystone-scanner init --project-key payments-api`. See [The project file](scanner-command-line.md#the-project-file).

## Use it in a pipeline

1. Install the package in the image of your build server, or in a step before the scan.
2. Keep the API key in the secret store of the build server. When it can give a secret as a file, name the file with `KEYSTONE_API_KEY_FILE`. When it can give only a variable, use `KEYSTONE_API_KEY`.
3. Set `KEYSTONE_CONTROL_PLANE_URL` to the address of the Control Plane. With several Control Planes, name all of them with commas, so that a pipeline goes on while one of them is down.
4. Run `keystone-scanner scan` in the checkout.
5. Let the exit code decide. Only 0 is a pass. See [Exit codes](scanner-command-line.md#exit-codes).

Complete files for GitHub Actions, GitLab CI and Jenkins are in [Examples for pipelines](scanner-command-line.md#examples-for-pipelines). These build servers, Azure Pipelines and Bitbucket Pipelines are recognized, and the scan shows the pull request and the run it belongs to. For another one, see [Variables](scanner-command-line.md#variables).

A build server ends a job that was cancelled. The scanner then stops and returns 130. When a job is killed in the middle of an upload, the next run on the same code goes on or scans again.

## Set the address for the whole computer

An administrator can write the address and the certificate authority into one file for all users of a computer. They then leave out `--control-plane-url` and `--ca-file`.

| System | File |
| --- | --- |
| Windows, installed with the MSI | `C:\Program Files\PolarStrike\KeystoneScanner\etc\config.toml` |
| Windows, from the ZIP | `C:\Program Files\PolarStrike\polarstrike-keystone-scanner\etc\config.toml` |
| Linux | `/etc/polarstrike/keystone-scanner.toml` |

```toml
control_plane_url = "https://cp.example.com:8443"
ca_file = "/etc/polarstrike/authority.pem"
```

With several Control Planes, put all of them into this one value with commas: `"https://cp-01.example.com:8443,https://cp-02.example.com:8443"`. Leave out `ca_file` when the computers trust the certificate already. Only administrators may be able to change this file, the certificate file and the folders above them. The scanner stops when others can. Options and variables count more than this file. It never holds an API key.

## Update or remove the scanner

Install the newer package with the same command. Your files and settings stay.

To update an unpacked ZIP or tar.gz, use the command that the sheet **Keystone Scanner** in the Console shows. It replaces the whole folder and keeps the settings of the computer. When the computer stops in the middle, run the same command again: it finds the settings and finishes the update. When you unpack a new version over the old one, files of the old version can stay.

The scanner and the Control Plane must fit together. The Control Plane accepts the scanner of its own version and the one before, and refuses every other one. So update the Control Plane first, then the scanners. The Console does not update scanners.

| Installed with | Remove it with |
| --- | --- |
| MSI | **Uninstall** in the list of installed apps, or `msiexec /x polarstrike-keystone-scanner-1.0.0-windows-amd64.msi /qn /norestart` |
| DEB | `sudo apt remove polarstrike-keystone-scanner` |
| RPM | `sudo dnf remove polarstrike-keystone-scanner`, or `sudo zypper remove polarstrike-keystone-scanner` |
| ZIP, tar.gz | Delete the folder `polarstrike-keystone-scanner` |

Delete the file with the API key too, and revoke the key when nothing else uses it.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| The command `keystone-scanner` is not found | The terminal was open before the installation, or the scanner came from an archive. | Open a new terminal, or call the program with its full path. |
| It asks you to name the Control Plane | No address was given. | Add `--control-plane-url`, or set `KEYSTONE_CONTROL_PLANE_URL`. |
| The address must begin with `https://` | The address begins with `http://`. | Use the HTTPS address, with port 8443 when you did not change it. |
| The certificate is not trusted | The Control Plane has a certificate authority of its own. | Add `--ca-file` with its certificate file. |
| The API key is refused | It has other rights than those of a pipeline key, or it was revoked. | Make a new one with the preset **Keystone pipeline key**. |
| The person who made the API key may no longer do this | They lost a Keystone permission, or their account is disabled. | Let someone who has the permission rotate the key, and save the new one. |
| The file with the API key is refused | Others can read it. | Run `chmod 600` on it. |
| Keystone has no repository with this project key or address for this API key | The project key is wrong, nobody registered the repository, or the API key was not chosen there. | Correct the project key, [register the repository](../repositories/register-a-repository.md), or [choose the API key](../repositories/register-a-repository.md#choose-the-pipeline-keys) there. |
| The checkout comes from another address | The project key belongs to a repository with another **Address**. | Use the key of this repository, or correct the address in **Repository & CI**. |
| The checkout has changes that are not committed | Somebody or a step before the scan changed or added files. | Commit them, or add `--allow-uncommitted`. |
| Another version of the scanner is needed | The scanner and the Control Plane do not fit together. | Install the version that the sheet **Keystone Scanner** in the Console offers. |
| Git is missing or too old | The scanner needs Git for a checkout. | Install the version in [Before you begin](#before-you-begin). |

## Next steps

- [Keystone Scanner command line](scanner-command-line.md)
- [Register a repository](../repositories/register-a-repository.md)
- [Run a scan](../scans/run-a-scan.md)
