---
layout: post
title: "rbenv for Windows on ARM"
author: ccmywish
---
Windows on ARM is becoming a compelling platform for Ruby development, thanks in large part to the work behind [RubyInstaller2](https://github.com/oneclick/rubyinstaller2). Bringing Ruby to ARM64 took more than producing a new build: it required sustained porting and maintenance, including native ARM64 Ruby packages and ARM-native LLVM-based C and C++ compilers in the DevKit. That work gives Ruby developers a strong foundation on Windows ARM.

On top of that foundation, [rbenv for Windows](https://github.com/TrueObject/rbenv-for-windows) brings project-aware Ruby version management to both ARM64 and x64. The goal is to support the whole Ruby ecosystem, not prescribe a single workflow: whether you come from `rbenv`, `mise`, or `RVM`, its commands will feel familiar. Projects can keep their existing `.ruby-version`, `mise.toml`, or `.tool-versions` files; `rbenv` reads Ruby settings from mise files without changing them.

Recent releases have made `rbenv for Windows` even more flexible: v1.7.0 introduced `ls`, `use`, `current`, and `info`, while v1.8.0 added support for Windows Command Prompt (CMD).

RubyInstaller's ARM64 packages start with Ruby 3.4, so the available versions follow its ARM64 release lineup. Read more about the port and its platform considerations in the [RubyInstaller ARM64 announcement]({{ "/2025/01/19/rubyinstaller-3.4.1-2-released.html" | relative_url }}). For installation requirements and setup instructions, visit the [rbenv for Windows repository](https://github.com/TrueObject/rbenv-for-windows).
