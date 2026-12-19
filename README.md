![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Build Status](https://img.shields.io/badge/build-passing-brightgreen)
![Version](https://img.shields.io/badge/version-27.1.0-blue)
![Platform](https://img.shields.io/badge/platform-H--Linux-lightgrey)
![Maintenance](https://img.shields.io/badge/maintained%20by-fpucore-orange)

# XLibre2 - A better X Server

![Logo](assets/xlibre2-logo_512px.png)

> **A modern, reproducible build of the X server**

> *A fork of XLibre with a custom installer and GNU Operating System / H-Linux integration*

This repository contains the source tree, build environment, and installer for the XLibre2 X Server on GNU Operating System 
/ H-Linux.

Rather than distributing prebuilt binaries, this project provides a reproducible build system through a custom GUI installer 
that compiles XLibre2 and its libinput driver directly from source, applies integration modifications, packages the results, 
and installs them onto the running system.

Ultimately, the goal is to make rebuilding XLibre2 straightforward while all keeping modifications and patches contained and 
separate from upstream XLibre.

XLibre2 is much tighter package compared with upstream XLibre ([1] 18.2MiB vs. 25.8MiB) with additional targeted optimizations, removal of unneeded, 
deprecated and orphaned code, and obsolete components, along with many legacy code blocks being completely stripped from the 
source tree.

Additional changes are made to the build system targeting modern toolchains and compilers for a performance-focused build 
procedure.

[1] Calculations are based off of the XLibre2 v27.1.0 source tree compared with equivalent XLibre git snapshot of the same 
source tree at the time of release of XLibre2.

---

## 🚀 Features

* **Native GNU Operating System / H-Linux package generation**
* **Reproducible packaging**
* **Automated build and installation**
* **Integrated libinput build procedure**
* **ccache support for faster rebuilds**
* **Simplified version schema**
* **Targeted optimizations**
* **xwin,xquartz,xsixel,xselinux removed**
* **SHA1 fixes**
* **Meson configuration improvements**

---

## 📋 Requirements

The build requires:

* GNU Operating System / H-Linux
* H-Linux Human Command Layer
* H-Linux Environment Library
* Hash
* NLP
* makepkg
* Meson/Ninja
* GCC/Clang
* ccache
* systemd
* +All dependencies specified by the included PKGBUILDs

---

## 📥 Getting the code

```bash
> gh repo clone fpucore/xlibre2

> goto xlibre2
```

---

## 🔨 Build & Install

```bash
> $here/INSTALL
```

The installer will automatically:

* Create a clean build environment
* Stage any override files
* (Stage 1) Build the libinput driver
* (Stage 2) Build XLibre2
* Generate native packages
* Install all packages seamlessly

---

## 🤝 Contributing

Contributions are welcome, of course!

Please feel free to submit a Pull Request or send an email to share your ideas.

Also, if you prefer you can contribute to upstream XLibre.

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

* Thank you to the XLibre project for the foundations of this project
* GNU Operating System / H-Linux for integration support
* All contributors who help improve this project and its upstream project (XLibre)

*Built with ❤️ for the GNU Operating System / H-Linux ecosystem*
