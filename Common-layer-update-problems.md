
**Note:** There is a separate page containing a [[step-by-step guide|layer update guide]] for performing layer updates.

Problems during this process will be almost inevitable. This section is an attempt to collect problems previously encountered and solutions that were found. It is, of course, far from being a complete list of all possible problems.

**Magic bullet approach:**  
Whenever you cannot figure out a problem, it may be beneficial to clean out your workspace by:
`rm -rf build/sstate-cache/ build/tmp-eglibc/ build/bitbake.lock build/pseudodone`  
Then re-run the build.

***
    The recipe <foo> is trying to install files into a shared area when those files already exist. 
    Those files and their manifest location are:
        <path1 >
        Matched in 
        <path2>
    Please verify which package should provide the above files.
This will probably be solved simply by re-running the build.