# Anton Journal

## Week 1
- **Monday:** attempting to build seahorn, had some technical issues missing libstdc++, was unable to build it today.
- **Tuesday:** Finished building seahorn, was able to build muslc with gllvm from https://github.com/SRI-CSL/musllvm and was able to analyze the bitcode with seadsa. Currently reading more about llvm bitcode, sea-dsa, and LibC.
- **Wednesday:** Continued researching PTA/sea-dsa background as well as briefly reading the past attempt at this project. I then began to identify commonly used libc functions in the specified projects. Suggested solution #2 (clangd) seems to only be able to be used in plugins to editors, which seems like it would be tedious. Suggested solution #1 is fast enough and works, but it only returns the files in which a given function is referenced, not the number of times it is referenced. I wrote a short script that runs GNU GLOBAL then greps the returned files to count the number of references. The execution speed of this solution seems more than reasonable so far. I extracted the defined functions of muslc from the muslc bitcode, and compiled a file with all of the functions. An issue I am having is getting GNU GLOBAL to recognize references to libc functions, but I haven't looked very deeply into this and there should be a way to do it.
- **Thursday:** Was able to compile a list of references to libc functions in some projects using GNU GLOBAL. Script is here: https://github.com/agurfinkel/libc-stubs/tree/master/scripts. Then I continued educating myself on PTA and sea-dsa.
- **Friday:** Studied PTA some more, had a meeting talking about next steps, helped colin get his seahorn built, started working on spec task.
## Week 2
- **Monday:** Continued working on spec task, going through the procedure manually one time with strlen to gain a better understanding
- **Tuesday:** Continued looking at manually creating strlen spec function. I have a good understanding now of what I'm doing
- **Wednesday:** Working on script to automate much of the work done in running clang + seadsa + pdf converter + etc commands so it's much easier to create new stubs quickly. I will push this strlen stub to github probably tomorrow morning at some point.
- **Thursday:** Working on using the python library we have to help out with automating a lot of the stub creation process.
- **Friday:** Continuing with making a script, additionally in the meantime have created specs for strlen and memcpy, and almost done memset. 
## Week 3
- **Monday:** Victoria Day
- **Tuesday:** Added some node attribute setters to code / spec language
- **Wednesday:** addressing pr comments and refactoring
- **Thursday:**
- **Friday:**

## Week 4
- **Monday:** Computer issues, couldn't get much done
- **Tuesday:** Manually going through libc functions and trying to create specs
- **Wednesday:** Manually going through libc functions and trying to create specs
- **Thursday:** Trying to automatically generate the specs. Had to get a data structure of the function declarations in order to make it completely automatic. This is the way to go for now since we can expand the spec pretty easily later and just regenerate the functions
- **Friday:** continuing to try to generate the spec code automatically. Good progress.
- **Saturday:** Continuing to try to generate the spec code automatically. Almost there

## Week 5
- **Monday:** Managed to generate specs using this small program: https://github.com/agurfinkel/libc-stubs/blob/master/scripts/mksea_spec.cpp
- **Tuesday:** Had a bit of trouble compiling the specs, tried some different things, almost all specs are compiling by eod. Looked around seadsa to see how I would go about identifying and replacing calls to libstdc functions with the specs I had generated.
- **Friday:** Began work on replacing external library calls' analysis with local analysis from spec

## Week 6
- **Monday:** Continuing implementing replacing functions with their specs. I have a good idea of how to do this after some brief reading of how the analysis is performed and I expect that things should be completed pretty smoothly.
- **Tuesday:** Continued with the SpecGraphInfo pass. Today was mostly getting the pass up and running (proper dependencies, initialization, etc). and making sure the pass is available to the BottomUp analysis. There isn't much need at the moment to have it as a proper llvm::Pass but I think in the future once we start generating specs ourselves, having the ability to say which passes depend on these specs being generated, and letting the pass manager take care of everything will be useful.  
- **Wednesday:** Added an option for the user to be able to pass a directory into seadsa telling it where to look for specs. Was able to implement the the local analysis for the SpecGraphInfo pass, and am able to generate and cache a graph from a spec bitcode file (implementation similar to Local). Things seem to be working w.r.t analyzing and storing the spec graph. However, for a simple unlinked test, bottom-up analysis seems to skip the call. There's probably a conditional somewhere that checks for a definition before it resolves the caller and callee. I'll check if a linked test works before I start searching, but I'll do that tomorrow since it's getting late now.

## Week 6
- **Monday:** Continue with specgraphinfo, testing, finding bugs, fixing
- **Tuesday:** Looked for bug related to LLVMContext being destroyed (which destroyed the module I needed). Turned my pass into an immutablepass. when the program isn't linked with the function which we have a spec for, the call to it seems to get pruned before bottomupanalysis occurrs. looking at where this happens and changing the logic.