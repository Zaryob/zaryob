# Süleyman Poyraz

**Software engineer: Linux, embedded systems and networking.** I work mostly in C, C++ and Rust, and I like the details: what goes over the wire, where a process spends its time, and how a parser handles the input it gets.

My open-source work runs from Linux package management to network analysis and protocol libraries. I also write about these topics in Turkish.

[Blog](https://zaryob.github.io) · [Projects](https://zaryob.github.io/projeler/) · [Email](mailto:zaryob.dev@gmail.com) · [LinkedIn](https://www.linkedin.com/in/suleyman-poyraz/) · [X](https://x.com/pyrz_suleyman)

---

## Featured work

### Homebrew repository

| Repository | Stack | Summary |
| --- | --- | --- |
| [**tapir**](https://github.com/Zaryob/tapir) | `Homebrew` | Homebrew tap for imshark, docker-tui, iksemel and iksemel-rs, with maintained formulae, release checksums and install tests. |

### Systems & networking

| Project | Stack | Summary |
| --- | --- | --- |
| [**imshark**](https://github.com/Zaryob/imshark) | `C++20` `Dear ImGui` | Packet analyzer for live traffic and saved captures. Covers TCP/IP reassembly, stream inspection, display filters and TLS decryption with session keys. The UI links each decoded field to its packet bytes. |
| [**docker-tui**](https://github.com/Zaryob/docker-tui) | `Go` `Docker Engine API` | Terminal UI for Docker with Compose controls, combined logs, live resource stats, image builds and an embedded container shell. Daemon events keep the views up to date. |
| [**abitur**](https://github.com/Zaryob/abitur) | `C++` `Dear ImGui` `DWARF` | Structural ABI comparison for Linux ELF and macOS Mach-O libraries. Reports removed exports, changed signatures and struct layouts as text, JSON or SARIF, from the command line or a Dear ImGui desktop app. |
| [**Performer**](https://github.com/Zaryob/Performer) | `Python` `eBPF` `bpftrace` | Performer measures CPU use, waiting, and lock contention in Linux processes. It writes a portable .tgz bundle; the offline viewer opens bundles in the browser and compares two runs. |

### Libraries

| Project | Stack | Summary |
| --- | --- | --- |
| [**iksemel-rs**](https://github.com/Zaryob/iksemel-rs) | `Rust` `Tokio` | XML/XMPP library inspired by iksemel: streaming SAX and DOM parsing, parser resource limits, async transport, SCRAM authentication and stream resumption. |
| [**iksemel**](https://github.com/Zaryob/iksemel) | `C` `Meson` | Maintained fork of [Gürer Özen's XML parser](https://github.com/meduketto/iksemel) with SAX, DOM and Jabber stream APIs. My changes cover the Meson/Ninja build and compatibility work. |

### Applications

| Project | Stack | Summary |
| --- | --- | --- |
| [**Fumiha**](https://github.com/Zaryob/Fumiha) | `Kotlin` `Android` | Offline library, reader and notebook for e-ink tablets. Mark a passage, drop it onto a notebook page and write beside it by hand; on BOOX tablets the device's own pen engine lays down the ink. |
| [**Sift**](https://github.com/Zaryob/Sift) | `Swift` `SwiftUI` `SwiftData` | Native RSS reader for macOS and iOS. Ranks articles, collapses duplicate stories and extracts readable content, with optional on-device summaries through Apple's Foundation Models. |


**Earlier work:** [inary](https://github.com/Zaryob/inary), the PiSi-derived Linux package manager I contributed to. Older projects and forks are collected under [9base](https://github.com/9base).

[More projects, including mobile apps and research tools →](https://zaryob.github.io/projeler/)

---

## Writing

I write about C and C++, operating systems, networks and the questions around building software on [my blog](https://zaryob.github.io), in Turkish.

- **[Blog Posts](https://zaryob.github.io/blog/)**: articles written by me, with links to the source code and references.
- **[kilavuzlar: Technical guides](https://github.com/Zaryob/kilavuzlar)**: notes on the tools and systems I work with
- **[syscall: Linux System Call Reference](https://zaryob.github.io/syscall/)**: a reference for Linux system calls, with links to the kernel source and man pages
- **[execmap: Linux Executable Format Reference](https://zaryob.github.io/execmap/)**: a reference for ELF and other executable formats, with links to the kernel source and man pages
- **[wire: Network Protocol Header Reference](https://zaryob.github.io/wire/)**: a bit-level reference for 51 network protocols, with bit diagrams, field tables and example packets, each field linked to its RFC section
- **[pin-atlas: Development Board Pin Reference](https://zaryob.github.io/pin-atlas/)**: an interactive reference for development boards and microcontrollers

---

## Books

Open-source books I have written:

- **[OpenZFS book (Turkish)](https://github.com/Zaryob/zfs_kitabi)**

---

> *It is important what people do, not what they say.*
