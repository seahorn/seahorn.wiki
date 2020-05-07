# Developer's Corner

Random useful information for developers of SeaHorn

* Submit PR for complex tasks and validate them on CI before merging
* Use `git rebase` instead of `git merge`
* Use `git reabase -i` to clean your history before merging to main branch
* We prefer `.cc` for source, and `.hh` for header files (maybe should be re-evaluated)
* **All** class fields start with `m_`, as in `m_foo`, `m_bar`, etc.
* Use anonymous namespaces to hide local implementation
* Minimize what is exposed in the header file
* Use camel case (no underscores)
* Learn how to use `cmake`
* C++14 can be used with llvm10
* [LLVM Coding Standards](https://llvm.org/docs/CodingStandards.html)
* [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html)
* [Google C++ Style Guide is No Good](https://eyakubovich.github.io/2018-11-27-google-cpp-style-guide-is-no-good/)
* [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
* llvm has binary packages for ubuntu
* [LLVM Programmer's Manual](https://llvm.org/docs/ProgrammersManual.html) has good practices and LLVM specific data structures
* Format all code with `clang-format`. This can be automated with most IDEs
* Use CLion, Emacs (spacemacs), or VSCode to edit code
* Use [ag](https://github.com/ggreer/the_silver_searcher) -- Silver Searcher
* Consider using the [zsh](https://en.wikipedia.org/wiki/Z_shell) shell and its [auto-completions and auto-suggestions](https://github.com/ohmyzsh/ohmyzsh) for a superior shell experience
* Use [Bashhub](https://bashhub.com/) to save bash history to the cloud, accessible across machines, reinstalls etc.
* Save your frequent SSH hosts under short [aliases](https://makandracards.com/makandra/1242-defining-host-aliases-in-your-ssh-config), e.g., `ssh my-machine` instead of `ssh username@my-machine.cs.uwaterloo.ca`
* Use [SSH jump hosts](https://wiki.gentoo.org/wiki/SSH_jump_host) to avoid having to run SSH in SSH, e.g., `ssh private-server` to connect `laptop -> public-server -> private-server`. This gets automatically picked up by VSCode
* Use [SSHFS](https://wiki.archlinux.org/index.php/SSHFS) to mount a remote directory to your local file system
* [byobu](https://www.byobu.org/) -- terminal window manager with good defaults on top of tmux. See [byobu community help](https://help.ubuntu.com/community/Byobu), or press `Shift + F1` to get all keybindings
* [C++ Reference](https://en.cppreference.com/w/)
* Book on C++: [C++ Primer](https://www.amazon.ca/Primer-5th-Stanley-B-Lippman/dp/0321714113)
* [pImpl Idiom](https://en.cppreference.com/w/cpp/language/pimpl)
* Use `#pragma once`
* [SMACK](https://github.com/smackers/smack) -- the other LLVM-based verifier
* [CBMC](https://www.cprover.org/cbmc/) -- the other Bounded Model Checker for C
* [SVF](https://github.com/SVF-tools/SVF) -- the other points-to analysis for LLVM
* [Phasar](https://github.com/secure-software-engineering/phasar) -- the other static analysis for LLVM
* [SV-COMP](https://sv-comp.sosy-lab.org/2020/) -- Software Verification Competition
* [C++ FAQ](https://isocpp.org/faq)
* [How can I avoid linker errors with my template classes?](https://isocpp.org/wiki/faq/templates#separate-template-class-defn-from-decl)