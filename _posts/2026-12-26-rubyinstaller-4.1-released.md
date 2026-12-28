---
layout: post
title:  "RubyInstaller-4.1.0 has been released"
author: Lars Kanis
---
RubyInstaller-4.1.0-1 has been released!
It offers a whole range of great new features, as well as a notable refinement of the Windows port.
See the [ruby-4.1.0 release post](https://www.ruby-lang.org/en/news/2026/12/25/ruby-4-1-0-released/)

There are several changes in addition to the above release notes:

- YJIT is now available on Windows giving a great performance boost.
  ```
  $ ruby --jit -v
  ruby 4.1.0 (2026-12-25 revision 149c31e378) +YJIT +PRISM [aarch64-mingw-ucrt]
  ```
- String, Array and MatchData can now be 2GiB or longer.
  Most C extensions compile and work with this change, but they should be updated to use `rb_len_t` type instead of `long` to also support sizes > 2GiB.
  All stdlib gems, nokogiri-1.19.7, google-protobuf-4.38.0.rc.1, pg-1.17.1 are compatible already.
  [Feature #22400](https://bugs.ruby-lang.org/issues/22400) and [in the FAQ](https://github.com/oneclick/rubyinstaller2/wiki/For-gem-developers#user-content-rb_len_t)
- Up to 63 bit integer values are stored as 8-byte immediate Fixnum VALUE now, like on other 64 bit platforms.
  Ruby < 4.1 stores only 31 bit on Windows due to the LLP64 data model, like on a 32 bit system.
  Bigger integers are stored on the heap and are slower.
- Enable Happy Exeballs v2 and hostname resolving in a dedicated thread on MINGW. [#19921⁠](https://github.com/ruby/ruby/pull/19921)
- Share one thread/ractor scheduler between POSIX and Windows.
  This fixes various issues with Ractor on Windows and allows true parallel execution on Windows.
  [ruby#18552](https://github.com/ruby/ruby/pull/18552)

In addition to the well-known RubyInstaller there is now a ruby distribution of the ruby core team.
It is based on Microsoft Visual C++ and the vcpkg package distribution.
The preferred way to install the new Ruby distribution is by the [rbmanager](https://github.com/ruby/rbmanager).
It provides a similar interface like `rbinstall` or `rvm`.
More details are described in [Feature 22180](https://bugs.ruby-lang.org/issues/22180).

Please note, that some gems are not yet compatible with Ruby-4.1 on Windows.
In this case you might stay on 4.0 until 4.1 is well supported.

A previous RubyInstaller-4.0.x or 3.x installation <b>should not</b> be updated by installing RubyInstaller-4.1.x into the same directory.
This is because gems with C extensions are not compatible between ruby-4.1 and 4.2.
It's best to use a new directory for 4.1.x as proposed by the installer.

All binaries are available in the [Download section]({{ "/downloads/" | relative_url }})!
