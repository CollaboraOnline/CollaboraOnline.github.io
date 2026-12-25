+++
authors = [
    "Collabora",
]
title = "Build Collabora Online for Web"
date = "2020-12-01"
home_pos = "1"
description = "Step-by-step build instructions"
tags = [
    "build",
    "make",
]
images = [
    "beaver/build-code-copyrighted.png",
]
type = "sidebar"
layout = "sidebar"
showimage = false
+++

Are you interested in contributing but do not know where to start? Head over to the documentation or start by following these step-by-step instructions and build `CODE` from scratch.

<!--more-->
# Build CODE
Build **C**ollabora **O**nline **D**evelopment **E**dition. Choose your operating system from the list below for straightforward instructions to get you going quickly. If you are a seasoned developer with commit access, or just feeling extraordinarily brave, feel free to follow the general instructions.

**Where the code lives.** Development happens on [Gerrit](https://gerrit.collaboraoffice.com/), which is where code review takes place and where the canonical history lives. GitHub hosts a read-only mirror of the monorepo (online plus the engine under `engine/`) at [`CollaboraOnline/online.mirror`](https://github.com/CollaboraOnline/online.mirror) for browsing, cloning, and GitHub Actions. The original [`CollaboraOnline/online`](https://github.com/CollaboraOnline/online) repo is now used only for the issue tracker, so existing `cool#1234` references in commit messages keep working. Pull requests against either GitHub repo are auto-closed; see the FAQ entries [What is `online.mirror`?]({{< relref "faq.md#online-mirror" >}}) and [I have a fix - where do I send the PR?]({{< relref "faq.md#sending-fixes" >}}) for the contribution workflow.

**After you push.** See [After you push to Gerrit]({{< relref "after-push.md" >}}) for review and CI.

{{< build-dropdown >}}<br>

<section id="build-code-dev-container" class="build-code-content">

## One-click setup (dev container) {#build-code-dev-container}

The quickest way to start on the browser user interface or the server. The container comes with the engine already built, so you only build online: the first build takes about 20 minutes instead of hours, and you install nothing on your own machine except Docker or a web browser.

**In the browser, with GitHub Codespaces:**

1. Sign in to GitHub and click the **Open in GitHub Codespaces** button at the top of the [`online.mirror` README](https://github.com/CollaboraOnline/online.mirror). You can also click **Code**, then the **Codespaces** tab, then **Create codespace on main**.
2. Wait for the editor to open. The first time, the setup builds online before the terminal appears, which takes about 20 minutes.
3. In the terminal, run `make run` and wait for "Ready to accept connections on port 9980". It prints a document picker link such as `https://localhost:9980/browser/<hash>/documents.html`.
4. Open the **Ports** tab, find port 9980 and click the globe icon. Add the path from step 3, `/browser/<hash>/documents.html`, to the end of the address that opens, then pick a document.

Keep port 9980 private, which is the default. Only you can open it, after signing in to GitHub. In a codespace the browser code is bundled into one file, so stack traces in the browser console point into `bundle.js`.

The free GitHub plan covers about 30 hours a month on the 4-core machine this container asks for. Stop the codespace when you take a break, and delete it when you are done.

**On your own machine:** with VS Code and the Dev Containers extension, open your clone and choose **Reopen in Container**. With Docker alone, run this from the top of your clone, then open the link it prints:

```bash
docker run -it --rm --security-opt seccomp=unconfined -p 9980:9980 \
    -v "$PWD:/workspace" -w /workspace -u vscode ghcr.io/collaboraonline/online-dev:latest \
    bash -c '.devcontainer/post-create.sh && make run'
```

**Change something and see it.** Edit a file under `browser/` or `wsd/`, stop the server with Ctrl+C and run `make run` again. It rebuilds only what changed, usually in about a minute. Reload the document in the browser. The build also checks the CSS with stylelint, so a mistake such as a duplicate selector stops it with "Stylelint failed"; the lines above that message name the file and line.

**Send it for review.** Run `.devcontainer/gerrit-setup.sh` once per container. It sets up an SSH key and a git remote called `gerrit`. Then `git commit -a` and `git push gerrit HEAD:refs/for/main`. See [After you push to Gerrit]({{< relref "after-push.md" >}}) for what happens next.

**What it does not cover.** The engine is prebuilt, so changes under `engine/` are not used. To work on the engine, follow the instructions for your operating system below. More detail is in [`.devcontainer/README.md`](https://github.com/CollaboraOnline/online.mirror/blob/main/.devcontainer/README.md).

</section>

---

<section id="build-code-clone-script" class="build-code-content">

## Auto-setup script (Linux/macOS) {#build-code-clone-script}

A one-stop helper for Linux/macOS newcomers that handles SSH key setup, Gerrit registration, cloning, and (optionally) the engine plus online build. See [scripts/clone-online.md](https://github.com/CollaboraOnline/online.mirror/blob/main/scripts/clone-online.md) for flags, prerequisites, and troubleshooting.

```sh
curl -fsSL https://github.com/CollaboraOnline/online.mirror/raw/main/scripts/clone-online.sh -o clone-online.sh
chmod +x clone-online.sh
./clone-online.sh
```

</section>

---

<section id="build-code-opensuse" class="build-code-content">

## openSUSE {#build-code-on-opensuse}
The instructions below have been prepared for and tested on openSUSE Leap 15.3. You might need to do small adjustments for other releases.

### Dependencies
We need the engine and several other libraries and tools to build `CODE`. POCO is built as part of the engine and taken from its workdir, so it is not a separate dependency. Open a terminal and follow the steps below.

```bash
# For Leap 15.5
zypper ar http://download.opensuse.org/repositories/devel:/libraries:/c_c++/15.5/devel:libraries:c_c++.repo
```
If this is a fresh installation it might be worth install devel-basis pattern: Minimal set of tools for compiling and linking applications.
It will bring in things like git, gcc, etc.
```bash
sudo zypper install -t pattern devel_basis
```
The engine build needs the build dependencies of the distribution's own LibreOffice package as well:
```bash
sudo zypper si -d libreoffice
```

Now go ahead and install the following packages
```bash
zypper in libcap-progs python3-polib libcap-devel npm libtool cppunit-devel pam-devel python3-lxml chromium

# If you are using Leap 15.4 please install this aditional compatability library
zypper in libpng16-compat-devel
```

### Clone the source
Clone the unified `online` monorepo from Gerrit:

{{% common-build-commands section="clone-online" %}}

### Build the engine
{{% common-build-commands section="build-engine" %}}

### Building CODE
Run autoconf/automake, configure and build using GNU make:

**Compiler note (openSUSE):**  
GCC/G++ 12 or newer is required for building Collabora Online on openSUSE.
If your default compiler is older, run configure like this:

```bash
CC="ccache gcc-12" CXX="ccache g++-12" ./configure
```

{{% common-build-commands section="build-online" %}}

{{% common-build-commands section="run-unit-tests" %}}

{{% common-build-commands section="running" %}}

</section>

---

<section id="build-code-fedora" class="build-code-content">

## Fedora {#build-code-on-fedora}

The instructions below have been prepared for and tested on Fedora 37. You might need to do small adjustments for Fedora-based distributions.

### Dependencies
We need the engine and several other libraries and tools to build `CODE`. POCO is built as part of the engine and taken from its workdir, so it is not a separate dependency.

Open a terminal and follow the steps below:

The engine build needs the build dependencies of the distribution's own LibreOffice package as well:
```bash
sudo dnf builddep libreoffice
```

```bash
sudo dnf install \
    chromium \
    cppunit-devel \
    gcc \
    gcc-c++ \
    libcap-devel \
    libpng \
    libpng-devel \
    libstdc++-devel \
    libtool \
    libzstd-devel \
    nodejs \
    nodejs-devel \
    npm \
    pam-devel \
    python3-polib
```

### Clone the source
Clone the unified `online` monorepo from Gerrit:

{{% common-build-commands section="clone-online" %}}

### Build the engine
{{% common-build-commands section="build-engine" %}}

### Building CODE
Run autoconf/automake, configure and build using GNU make:

{{% common-build-commands section="build-online" %}}

{{% common-build-commands section="run-unit-tests" %}}

{{% common-build-commands section="running" %}}

</section>

---

<section id="build-code-arch" class="build-code-content">

## Arch {#build-code-on-arch}

The instructions below have been prepared for and tested on Manjaro 21.2.3. You might need to do small adjustments for Arch and/or other Arch-based distributions.

### Dependencies
We need the engine and several other libraries and tools to build `CODE`. POCO is built as part of the engine and taken from its workdir, so it is not a separate dependency.

Open a terminal and follow the steps below:
```bash
sudo pacman -Syu --needed base-devel libcap libcap-ng libpng cppunit nodejs npm chromium python-lxml python-polib gperf meson ninja
```

The engine build also needs `base-devel` and the build dependencies (`makedepends`) of the `libreoffice-fresh` package. https://wiki.documentfoundation.org/Development/BuildingOnLinux lists them for Arch.

### Clone the source
Clone the unified `online` monorepo from Gerrit:

{{% common-build-commands section="clone-online" %}}

### Build the engine
{{% common-build-commands section="build-engine" %}}

### Building CODE
Run autoconf/automake, configure and build using GNU make:

{{% common-build-commands section="build-online" %}}

{{% common-build-commands section="run-unit-tests" %}}

{{% common-build-commands section="running" %}}

</section>

---

<section id="build-code-debian" class="build-code-content">

## Debian {#build-code-on-debian}
The instructions below have been prepared for and tested on Debian GNU/Linux 11 (bullseye). You might need to do small
adjustments for other releases.


*Note: Sometimes Debian comes without sudo preinstalled. If you do not have sudo, you will need to run `apt install -y sudo` as root. It is not good enough to only run the commands which require sudo below as root, as sudo is also run during `make`*

### Dependencies
We need the engine and several other libraries and tools to build `CODE`. POCO is built as part of the engine and taken from its workdir, so it is not a separate dependency. Open a terminal and follow the steps below.

Lets start by installing the `dialog` package, which will be needed while installing some
of the other packages:
```bash
sudo apt install -y dialog
```

The engine build needs the build dependencies of the distribution's own LibreOffice package as well. This requires `deb-src` entries in your apt sources:
```bash
sudo apt build-dep -y libreoffice
```

Now install the rest of the required packages:
```bash
sudo apt install -y python3-polib libcap-dev npm \
                    libpam-dev wget git build-essential libtool \
                    libcap2-bin python3-lxml libpng-dev libcppunit-dev \
                    pkg-config fontconfig chromium
```

### Clone the source
Clone the unified `online` monorepo from Gerrit:

{{% common-build-commands section="clone-online" %}}

### Build the engine
{{% common-build-commands section="build-engine" %}}

### Building CODE
Run autoconf/automake, configure and build using GNU make:

{{% common-build-commands section="build-online" %}}

{{% common-build-commands section="run-unit-tests" %}}

{{% common-build-commands section="running" %}}

</section>

---

<section id="build-code-ubuntu" class="build-code-content">

## Ubuntu {#build-code-on-ubuntu}
The instructions below have been prepared for and tested on Ubuntu 20.04 LTS. You might need to do small
adjustments for other releases.

### Dependencies
We need the engine and several other libraries and tools to build `CODE`. POCO is built as part of the engine and taken from its workdir, so it is not a separate dependency. Open a terminal and follow the steps below.

Lets start by installing the `dialog` package, which will be needed while installing some
of the other packages:
```bash
sudo apt install -y dialog
```

The engine build needs the build dependencies of the distribution's own LibreOffice package as well. This requires `deb-src` entries in your apt sources:
```bash
sudo apt build-dep -y libreoffice
```

Now install the rest of the required packages:
```bash
sudo apt install -y python3-polib libcap-dev libssl-dev npm \
                    libpam-dev libzstd-dev wget git build-essential libtool \
                    libcap2-bin python3-lxml libpng-dev libgif-dev libcppunit-dev \
                    pkg-config fontconfig snapd chromium-browser
```

*Note: Chromium is needed and used in the cypress tests. Ubuntu has no Chromium deb packages in its repositories, only a dummy package that points to the respective snap. Probably best to make sure you have snapd installed and install chromium-browser which in turn will install the snap package.*

### Clone the source
Clone the unified `online` monorepo from Gerrit:

{{% common-build-commands section="clone-online" %}}

### Build the engine
{{% common-build-commands section="build-engine" %}}

### Building CODE
Run autoconf/automake, configure and build using GNU make:

{{% common-build-commands section="build-online" %}}

{{% common-build-commands section="run-unit-tests" %}}

{{% common-build-commands section="running" %}}

</section>

---

<section id="build-code-general" class="build-code-content">

## Nix/NixOS {#build-code-with-nix}

### What this is

This is a set of shells used for development. It will let you build collabora
from dependencies installed with Nix.

### Supported platforms

Currently the Nix build has only been tested on `x86_64-linux` NixOS. It would
probably be possible to make it run on `aarch64-linux` fairly easily. It may
also be possible to make darwin shells for building the iOS app.

### How do I do it?

Follow the instructions in the
[nix-build-support](https://github.com/CollaboraOnline/nix-build-support)
repository. They will lead you through cloning the engine and Collabora
Online, configuring your build and running your newly-built CODE.

## Build CODE & the engine {#build-code-n-lo}

### Dependencies

CODE must be built on Linux, and you need the following:

* The engine
  + Built from the `engine/` subtree of the monorepo (see below)
* libpng, libcap-progs, libtool, automake, autoconf, pkg-config, sudo, pam
  + Use the packages from your distro

You may also want to have the following optional dependencies:

* Chromium
  + Needed for running cypress tests
* The lxml and polib libraries for python
  + Needed for building javascript
  + These can both be installed via pip or your distro's packages
* Cppunit
  + Needed for unit tests
* Node.js
  + Needed for building the JS parts (not needed if you build them on another linux machine)

### The engine

First clone the unified `online` monorepo. All the source code lives here, with the former Collabora Office core under `engine/`:

{{% common-build-commands section="clone-online" %}}

{{% common-build-commands section="build-engine" %}}

For a localized (translated) user interface, clone the [translations repository](https://gerrit.collaboraoffice.com/admin/repos/translations) into `engine/translations` before running `autogen.sh`, and add `--with-lang="de fr"` (or the languages you need) to the `autogen.sh` call. The engine's `--with-lang` picks up the `.po` files from there, and a flag given on the command line wins over the `--without-lang` in the distro configuration:

```bash
git clone https://gerrit.collaboraoffice.com/translations engine/translations
```

### Building CODE

Run autoconf/automake, configure and build using GNU make from the top of the `online` checkout:

{{% common-build-commands section="build-online" %}}

You can also add extra flags to customize your build:

- Add `--enable-cypress` to enable tests which use a browser (requires Chromium)

See `./configure --help` for the full list of options.

```bash
make -j `nproc`
```

{{% common-build-commands section="run-unit-test" %}}

{{% common-build-commands section="running" %}}

## Running manually

If you want to do the 'make run' yourself, you need to set up a minimal
chroot system, and directory for the jails:

    SYSTEMPLATE=`pwd`/systemplate  # or tweak for your system
    ROOTFORJAILS=`pwd`/jails       # or tweak for your system
    ROOTFORCACHE=`pwd`/cache       # or tweak for your system

    rm -Rf ${SYSTEMPLATE} # clean
    ./coolwsd-systemplate-setup ${SYSTEMPLATE} ${MASTER}/instdir # build template
    mkdir -p ${ROOTFORJAILS} # create location for transient jails.
    mkdir -p ${ROOTFORCACHE} # create location for persistent cache.

To run coolwsd the way it is supposed to eventually be run "for real", you can
now do:

    ./coolwsd --o:sys_template_path=${SYSTEMPLATE} --o:child_root_path=${ROOTFORJAILS} --o:cache_files.path=${ROOTFORCACHE}

The ${SYSTEMPLATE} is a directory tree set up using the
coolwsd-systemplate-setup script here. (It should not exist before
running the script.) It will contain the runtime environment needed by
the engine's dynamic libraries.
Improvements to that script are very likely needed on various distros.

The ${ROOTFORJAILS} directory above is a presumably initially empty
directory under which coolwsd will create chroot jails for editing
each specific document.
Warning: the jails directory and its contents are deleted by coolwsd.

As coolwsd uses hardlinks to "copy" the contents of both
${SYSTEMPLATE} and the ${MASTER}/instdir directories into each chroot
jail, ${SYSTEMPLATE} and ${MASTER}/instdir need to be on the same file
system as ${ROOTFORJAILS}.

Leaflet files are served itself by coolwsd internal file server. You
can specify the root of this fileserver using the --o:file_server_root_path
flag in coolwsd commandline. By default, if you do not specify this
flag, the parent directory of coolwsd/ is assumed to be the
file_server_root_path. So, for development purposes, you can access the
COOL files (using /browser/), but it is advised to explicitly set
the file_server_root_path to prevent any unwanted files from reading,
especially when cool is deployed for normal public usage on servers.

Please note that it is necessary that all the COOL files that are
meant to be served is under a directory named 'browser'. Since, the
COOL files, in the git repo, are itself in a directory named
'browser', this would work out of the box for development purposes.

If you run coolwsd on HTTPS, you have to set up your own private key
and certificates (in PEM format only). The name and location of key,
certificate and CA certificate chain is defined in
${sysconfdir}/coolwsd/coolwsd.xml. Dummy self-signed cert.pem,
ca-chain.cert.pem and key.pem are already included, but it is better
to replace those with your own files.

### generate the new self-signed certificate

To generate the new self-signed certificate, you can do the following. Maybe
there is a less verbose way, but this worked for me:

    # create the ca-chain.cert.pem

    mkdir private

    openssl genrsa -aes256 -out private/ca.key.pem 4096

    # You will be asked many questions, put the IP in Common Name
    openssl req -new -x509 -days 365 -key private/ca.key.pem -sha256 -extensions v3_ca -out ca.cert.pem

    openssl genrsa -aes256 -out private/intermediate.key.pem 4096

    openssl req -sha256 -new -key private/intermediate.key.pem -out intermediate.csr.pem

    mkdir -p demoCA/newcerts
    touch demoCA/index.txt
    echo 1000 > demoCA/serial
    openssl ca -keyfile private/ca.key.pem -cert ca.cert.pem -extensions v3_ca -notext -md sha256 -in intermediate.csr.pem -out intermediate.cert.pem

    cat intermediate.cert.pem ca.cert.pem > ca-chain.cert.pem

    # create the key / cert

    openssl genrsa -out key.pem 2048

    openssl req -sha256 -new -key key.pem -out csr.pem

    # change "unique_subject = yes" to "unique_subject = no" in demoCA/index.txt.attr
    # otherwise you'll get the following error:
    #   failed to update database
    #   TXT_DB error number 2

    openssl ca -keyfile private/ca.key.pem -cert ca.cert.pem -extensions usr_cert -notext -md sha256 -in csr.pem -out cert.pem

HTTPS is the default. HTTP-only mode can be enabled with --disable-ssl
configure option.

If you plan to hack on coolwsd, you probably want to familiarize
yourself with coolwsd's --o:num_prespawn_children switch, and the 'connect'
test program.

For interactive testing, you can use the 'connect' program. It accepts
"commands" from the protocol on standard input.

## Troubleshooting

### AppArmor Error
If you encounter the following error when building Collabora Online:

```bash
apparmor_restrict_unprivileged_userns is enabled, which blocks user namespaces
WARNING: install podman to workaround this
make: *** [Makefile:9080: run] Error 1
```

This issue occurs because AppArmor restricts unprivileged user namespaces. To resolve it, you need to disable this restriction with a persistent setting.

**Solution:**

Disable the restriction by creating a new configuration file at `/etc/sysctl.d/60-apparmor-namespace.conf` with the following content:

```bash
kernel.apparmor_restrict_unprivileged_userns=0
```

**Reboot** your system to apply the changes.

After rebooting, you should be able to continue the build process without encountering the error.


</section>

{{< edit-button to="/content/post/build-code.md" name="Edit page">}}

