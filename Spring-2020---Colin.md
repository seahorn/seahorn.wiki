# Colin Journal
## Week 1
* Mon: building seahorn
* Tues: I ended up getting LLVM built in Windows but I couldn't get seahorn built. When I tried to build seahorn, it couldn't find llvm. This seems to be fixed by installing, however by default it is installing the 32 bit version.
* Wed: I continued trying to set stuff up. It turned out that LLVM was built wrong so I fixed that. I then got seahorn built but ran into problems when trying to run unit tests. It seemed like it was trying to use the wrong compiler when I tried to build the unit tests. Eventually prof Arie decided to call it and I am now going to use linux instead of windows. 
* Thurs: Because it was decided that I would switch to linux from windows, I got an ubuntu machine set up. I'm now working on getting everything built. Unfortunately I've been running in to problems when trying to build seahorn. There seems to be a problem with finding the appropriate packages when I try to build. I also started to look at the type checker project so I have a bit of a background when I get everything built and working.
* Fri: Anton helped me get everything built and set up. I can now run the unit tests so everything seems good. I started to look at the type checker project in more detail. I looked into the background information to learn for the first part of the project (Refactor Type Checking to Operators).
## Week 2
* Mon: I started to look at the first part of the Type Checker project. I spent some time looking through everything to understand the flow and how it all works. I then worked on extending the type checker to booleans and started to look into the caching.
* Tues: I continued to work on extending the Type Checker to booleans. Isabelle and Siddharth helped me create expressions with type errors to test the type checker. I created some basic tests and realized that I had a few problems. One of the problems was that the type checker was visiting expressions of type fdecl and I couldn't figure out where that was coming from but I had some help from prof Arie. I also have another ongoing problem where it segfaults when I find a type mismatch. Its probably caused by how I'm trying to return after finding the mismatch.
* Wed: I continued to work on extending the type checker to booleans. It turns out that it was visiting children that I wasn't accounting for which was messing stuff up, so now it doesn't visit children on constants and variables. I created a pull request for this so I can get some feedback.
* Thurs: Continued working on the type checker. I worked on fixing the pr comments
* Fri: Worked on fixing the comments in the type checker and started to look into expanding it to a few more types
## Week 3
* Tues: Worked on expanding the type checker to num types and fixing pr comments
* Wed: Started to look into refactoring the type checking into operators. I spent some time figuring out how everything works with the operators and tried to get started refactoring. I keep on getting compile errors when trying to change stuff so I'm currently working on that.
* Thurs: Continued working on refactoring. I ran into a few problems such as circular dependencies when trying to include the typechecker but I believe most of them are sorted out so the basic refactored version should be ready soon
* Fri: Continued on refactoring and fixing the problems. I ended up refactoring the bool, num, and compare operators. I'll move them to the pr to get some feedback when I finish testing it to make sure that it actually works.

## Week 4
* Mon: Tested out and fixed what I worked on on friday and started to refactor and use templates to make the code more reusable
* Tues: fixed some templating problems that I was having yesterday and started to look at bitvector operators.
* Wed: Added in most bitvector operators
* Thurs: Added tests for the operators I added in yesterday, fixed some relating to that, added in more of the bv operators that were missing
* Fri: Added in the remaining bitvector operators and variant operator, and added tests relating to those. For the bv operators that aren't being used such as rotate left, I made it check for the exact same structure that z3 uses

## Week 5
* Mon + Tues: Continued on the typechecker
* Wed: Continued with the typechecker. I'm getting close to being ready to submit the pr but I still have a little bit that I want to do before that
* Thurs: Refactored to (hopefully) make everything more organized.
* Fri: Finished refactoring and worked on adding in the binder types (forall, exists, lambda). I've been having some problems with these so it threw me off track a bit.

## Week 6
* Mon: Finished up what I was working on with the typechecker. Submitted a pr
* Tues: Worked on pr fixes. I also got some stuff cleared up that I didn't really understand such as binders which should hopefully resolve some problems with the typechecker that I was having
* Wed - Fri: Continued working on the pr fixes. Also added in functional types and made it work with lambdas, and fdecls. Now I just need to rebase to resolve the merge conflicts and add in the new typechecking. 
I also noticed that there is some weird behavior when caching errors that I'll need to think about. Normally it will store the bottom most error that it finds but this doesn't always happen when you typecheck an expression that already has errors cached

## Week 7
* Mon-Fri: Finished up the type checker

## Week 8
* Mon: Started working on the hex dumper. Looked through everything to figure out where any relevant stuff was in the code and started a basic implementation of it.
* Tues: Fixed a bug with the type checker. It didn't account for different types of numbers being used together (eg. unsigned + mpz). Also continued on the hex dumper
* Wed - Fri: Continued with the hex dumper. I got some stuff clarified such as making it for more specific cases because making it too general would be hard. I worked on making it work for store with arrays. It'll map the indices mentioned in store to the values. I need to go through seahorn and find which expressions are used so I can see if there's anything else to expand it to

## Week 9
* Mon: Spent some time trying to track down a typechecker bug relating to set on finite maps that Isabelle showed me. It turns out that the test case might have not been well-formed so for the time being I'm not completely sure what the bug is. I also worked on the hex dumper.
* Tues: worked on the hex dumper. I cleaned up some stuff and added in the values for constant arrays. I'm planning on adding in finite maps, and I still have to search through seahorn to see if there's anything else that would fit in well with it. 