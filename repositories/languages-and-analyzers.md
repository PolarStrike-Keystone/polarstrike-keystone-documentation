---
description: "The languages and file types Keystone reads in source code, what it reads in each, and where its analyzer runs."
tags: [Keystone, Repositories, Findings]
publishedAt: "2026-12-02"
updatedAt: "2026-12-24"
---

# Languages and analyzers

Keystone reads source code with its native source analyzer. The same analyzer runs on the Control Plane, on scanner Nodes and in the [Keystone Scanner](../scanning-fabric/install-the-scanner.md), so a repository gives the same findings wherever it is scanned.

## Where the analyzer runs

| Runs on | When |
| --- | --- |
| **Control Plane** | A repository scan that no scanner Node takes |
| **Scanner Node** | A repository scan placed on a Node with the scanner role |
| **Keystone Scanner** | A checkout scanned where it is, on a developer's machine or in a pipeline |

A Node's analyzer is ready once the Node runs a published Keystone engine. Its version is the Node's.

The Control Plane, a Node and the Keystone Scanner read each repository in a process of its own. This process has a limit for its memory, its connections to other computers are blocked, and it can read files but not change them. If a file ends the process, or never lets it go on, the scan starts again without this file. The scan then counts as **Partial**, and **What it could not read** names the file.

One file gets at most a minute. When this is not enough, only keys and passwords are looked for in it, and the scan goes on with the next file.

## Find findings by language

<figure><picture><source srcset="../.gitbook/assets/keystone-repository-languages-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-repository-languages.webp" alt="The Language filter of a repository's findings open with the languages its findings are in"></picture><figcaption><p>Findings by language</p></figcaption></figure>

Open a repository from **Repositories**, select **Findings**, then **Language**.

1. **Search language** finds a language in a long list.
2. The languages the findings under the chosen path are in. Clear one to hide its findings; **Show all** brings them back.

## What is read in each kind of file

| What is read | Meaning |
| --- | --- |
| **Calls, constants and keys** | Cryptographic calls with their arguments, constants, and keys and certificates written into the code |
| **Cryptographic settings** | Protocols, ciphers, key sizes and certificates named in configuration |
| **Keys and certificates in the file** | Keys, certificates and stores held in the file itself |

## Languages

Keystone reads 92 languages and file types.

### Programming

| Language | Files | What is read |
| --- | --- | --- |
| Ada | `.ada`, `.adb`, `.ads` | Calls, constants and keys |
| C | `.c`, `.h` | Calls, constants and keys |
| C# | `.cs`, `.csx` | Calls, constants and keys |
| C++ | `.cc`, `.cpp`, `.cxx`, `.hpp`, `.hxx`, `.hh`, `.ino` | Calls, constants and keys |
| Clojure | `.clj`, `.cljs`, `.cljc` | Calls, constants and keys |
| D | `.d`, `.di` | Calls, constants and keys |
| Dart | `.dart` | Calls, constants and keys |
| Elixir | `.ex`, `.exs` | Calls, constants and keys |
| Erlang | `.erl`, `.hrl` | Calls, constants and keys |
| F# | `.fs`, `.fsx`, `.fsi` | Calls, constants and keys |
| Fortran | `.f`, `.for`, `.f77`, `.f90`, `.f95`, `.f03`, `.f08` | Calls, constants and keys |
| Go | `.go` | Calls, constants and keys |
| Groovy | `.groovy`, `.gvy`, `.gy`, `.gsh`, `.gradle` | Calls, constants and keys |
| Haskell | `.hs`, `.lhs` | Calls, constants and keys |
| Java | `.java` | Calls, constants and keys |
| JavaScript | `.js`, `.mjs`, `.cjs`, `.jsx` | Calls, constants and keys |
| Julia | `.jl` | Calls, constants and keys |
| Kotlin | `.kt`, `.kts` | Calls, constants and keys |
| Lua | `.lua` | Calls, constants and keys |
| MATLAB | `.m` | Calls, constants and keys |
| Nim | `.nim`, `.nims` | Calls, constants and keys |
| Object Pascal / Delphi | `.pas`, `.pascal`, `.pp`, `.dpr`, `.dpk`, `.lpr`, `.lpk` | Calls, constants and keys |
| Objective-C | `.m`, `.mm` | Calls, constants and keys |
| OCaml | `.ml`, `.mli` | Calls, constants and keys |
| Perl | `.pl`, `.pm` | Calls, constants and keys |
| PHP | `.php`, `.phtml` | Calls, constants and keys |
| PowerShell | `.ps1`, `.psm1`, `.psd1` | Calls, constants and keys |
| Prolog | `.pro`, `.prolog`, `.pl`, `.p` | Calls, constants and keys |
| Python | `.py`, `.pyw` | Calls, constants and keys |
| R | `.r` | Calls, constants and keys |
| RPG IV (free-form) | `.rpg`, `.rpgle`, `.sqlrpgle`, `.rpgmod` | Calls, constants and keys |
| Ruby | `.rb`, `.rake`, `.gemspec` | Calls, constants and keys |
| Rust | `.rs` | Calls, constants and keys |
| Scala | `.scala`, `.sc` | Calls, constants and keys |
| Shell | `.sh`, `.bash`, `.zsh`, `.ksh` | Calls, constants and keys |
| Swift | `.swift` | Calls, constants and keys |
| TypeScript | `.ts`, `.mts`, `.cts`, `.tsx` | Calls, constants and keys |
| Visual Basic .NET | `.vb` | Calls, constants and keys |
| Zig | `.zig` | Calls, constants and keys |

### Query

| Language | Files | What is read |
| --- | --- | --- |
| PostgreSQL SQL | `.psql`, `.pgsql`, `.sql` | Calls, constants and keys |
| Salesforce Object Query Language (SOQL) | `.soql` | Calls, constants and keys |
| Salesforce Object Search Language (SOSL) | `.sosl` | Calls, constants and keys |
| SQL | `.sql` | Calls, constants and keys |

### Database programming

| Language | Files | What is read |
| --- | --- | --- |
| IBM Informix 4GL | `.4gl` | Calls, constants and keys |
| Microsoft Transact-SQL | `.tsql`, `.mssql`, `.sql` | Calls, constants and keys |
| MUMPS | `.mumps`, `.mps`, `.m` | Calls, constants and keys |
| Oracle PL/SQL | `.pls`, `.plsql`, `.pkb`, `.pks` | Calls, constants and keys |
| PostgreSQL PL/pgSQL | `.plpgsql`, `.pgsqlfn`, `.sql` | Calls, constants and keys |

### Smart contract

| Language | Files | What is read |
| --- | --- | --- |
| Aiken | `.ak` | Calls, constants and keys |
| Cadence | `.cdc` | Calls, constants and keys |
| Cairo | `.cairo` | Calls, constants and keys |
| Circom | `.circom` | Calls, constants and keys |
| Clarity | `.clar` | Calls, constants and keys |
| FunC | `.fc`, `.func` | Calls, constants and keys |
| Move on Aptos | `.move` | Calls, constants and keys |
| Pact | `.pact` | Calls, constants and keys |
| Solidity | `.sol` | Calls, constants and keys |
| Tact | `.tact` | Calls, constants and keys |
| Vyper | `.vy`, `.vyi` | Calls, constants and keys |

### Hardware description

| Language | Files | What is read |
| --- | --- | --- |
| SystemVerilog | `.sv`, `.svh` | Calls, constants and keys |
| Verilog | `.v`, `.vh` | Calls, constants and keys |
| VHDL | `.vhd`, `.vhdl` | Calls, constants and keys |

### Analytics

| Language | Files | What is read |
| --- | --- | --- |
| SAS | `.sas` | Calls, constants and keys |

### Infrastructure configuration

| Language | Files | What is read |
| --- | --- | --- |
| HCL / Terraform | `.hcl`, `.tf`, `.tfvars` | Calls, constants and keys |

### Build

| Language | Files | What is read |
| --- | --- | --- |
| Starlark / Bazel | `.bzl`, `.bazel`, `.star` | Calls, constants and keys |

### Package configuration

| Language | Files | What is read |
| --- | --- | --- |
| Nix | `.nix` | Calls, constants and keys |

### Assembly

| Language | Files | What is read |
| --- | --- | --- |
| Generic Assembly | `.asm`, `.s` | Calls, constants and keys |

### Automation

| Language | Files | What is read |
| --- | --- | --- |
| Windows Batch / CMD | `.bat`, `.cmd` | Calls, constants and keys |

### Web application

| Language | Files | What is read |
| --- | --- | --- |
| ColdFusion Markup Language / CFScript | `.cfm`, `.cfc`, `.cfs` | Calls, constants and keys |

### Enterprise application

| Language | Files | What is read |
| --- | --- | --- |
| ABAP | `.abap` | Calls, constants and keys |
| IBM Domino LotusScript | `.lss` | Calls, constants and keys |
| Microsoft AL (Dynamics 365 Business Central) | `.al` | Calls, constants and keys |
| Microsoft Visual FoxPro | `.prg` | Calls, constants and keys |
| PowerBuilder PowerScript | `.sra`, `.srd`, `.srf`, `.srm`, `.srp`, `.srq`, `.srs`, `.sru` | Calls, constants and keys |
| Progress OpenEdge ABL | `.abl`, `.p`, `.w`, `.cls` | Calls, constants and keys |

### Enterprise automation

| Language | Files | What is read |
| --- | --- | --- |
| VBA / Visual Basic 6 | `.vba`, `.bas`, `.cls`, `.frm`, `.ctl`, `.pag`, `.dob`, `.vbp` | Calls, constants and keys |
| VBScript | `.vbs` | Calls, constants and keys |

### Enterprise cloud application

| Language | Files | What is read |
| --- | --- | --- |
| Salesforce Apex | `.apex`, `.cls`, `.trigger` | Calls, constants and keys |

### Enterprise mainframe

| Language | Files | What is read |
| --- | --- | --- |
| COBOL | `.cbl`, `.cob`, `.cobol`, `.cpy`, `.pco` | Calls, constants and keys |
| JCL | `.jcl` | Calls, constants and keys |
| PL/I | `.pli`, `.pl1` | Calls, constants and keys |

### Data format

| Language | Files | What is read |
| --- | --- | --- |
| Documentation / plain-text evidence | `.md`, `.markdown`, `.txt`, `.rst`, `.adoc`, `.asciidoc`, `.html`, `.htm` | Keys and certificates in the file |
| Extensible Data Notation (EDN) | `.edn` | Keys and certificates in the file |

### Structured configuration

| Language | Files | What is read |
| --- | --- | --- |
| JSON / JSON with Comments | `.json`, `.jsonc`, `.ipynb` | Cryptographic settings |
| TOML | `.toml` | Cryptographic settings |
| XML configuration | `.xml`, `.xsd`, `.config`, `.csproj`, `.fsproj`, `.vbproj`, `.props`, `.targets` | Cryptographic settings |
| YAML | `.yaml`, `.yml` | Cryptographic settings |

### Configuration

| Language | Files | What is read |
| --- | --- | --- |
| Environment variable configuration | `.env` | Cryptographic settings |
| INI / Java properties configuration | `.ini`, `.properties`, `.conf`, `.cfg`, `.cnf` | Cryptographic settings |

### Build configuration

| Language | Files | What is read |
| --- | --- | --- |
| Dockerfile / Containerfile | `.dockerfile` | Cryptographic settings |

### Cryptographic material

| Language | Files | What is read |
| --- | --- | --- |
| Binary key, certificate, and keystore material | `.der`, `.p12`, `.pfx`, `.jks`, `.jceks`, `.bcfks`, `.keystore`, `.truststore` | Keys and certificates in the file |
| PEM / certificate and key material | `.pem`, `.key`, `.crt`, `.cer`, `.cert`, `.csr`, `.pub`, `.asc` | Keys and certificates in the file |

## Next steps

- [Repositories](README.md)
- [Register a repository](register-a-repository.md)
- [Findings](../findings/README.md)
