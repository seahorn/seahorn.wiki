# Colin Journal
## Week 1
* Mon: building seahorn
* Tues: I ended up getting LLVM built in Windows but I couldn't get seahorn built. When I tried to build seahorn, it couldn't find llvm. This seems to be fixed by installing, however by default it is installing the 32 bit version.
* Wed: I continued trying to set stuff up. It turned out that LLVM was built wrong so I fixed that. I then got seahorn built but ran into problems when trying to run unit tests. It seemed like it was trying to use the wrong compiler when I tried to build the unit tests. Eventually prof Arie decided to call it and I am now going to use linux instead of windows. 
* Thurs: Because it was decided that I would switch to linux from windows, I got an ubuntu machine set up. I'm now working on getting everything built. Unfortunately I've been running in to problems when trying to build seahorn. There seems to be a problem with finding the appropriate packages when I try to build. I also started to look at the type checker project so I have a bit of a background when I get everything built and working.
* Fri: Anton helped me get everything built and set up. I can now run the unit tests so everything seems good. I started to look at the type checker project in more detail. I looked into the background information to learn for the first part of the project (Refactor Type Checking to Operators).
## Week 2
* I started to look at the first part of the Type Checker project. I spent some time looking through everything to understand the flow and how it all works. I then worked on extending the type checker to booleans and started to look into the caching.
...