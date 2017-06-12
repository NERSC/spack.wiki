# Desired Features
Implementation of these features would be very helpful for us in the near future:
1. More control over the build stages of a package. 
    - Can execute a single phase or a dry run.
2. Better error message output
    - Current error messages are cryptic
3. Per machine compilers.yaml and packages.yaml support.
    - Helps with our shared filesystem and multiple machine support.  
    - Set up sensible defaults for users per machine.
4. Decide on directory tree structure  
    - current  is: _ARCH/PACKAGE/VER/COMPNAME/COMPVER/HASH_
    - Update: Decided to just use ${PLATFORM}/${OS}/${TARGET}/${PACKAGE}/${VERSION}/${COMPILERNAME}/${COMPILERVERSION}/${HASH:7}
5. Improvement of documentation 
    - Some UML diagrams would be helpful to trace path of package building.
6. Modulefiles
    - Better integration with Programming Environment.

## After Cray User Group (Late June/Early July)
Start preparation of training materials for NERSC consultants and users 
    - Spack documentation
    - Slides/Tutorial demos (Can use what LLNL already has)   
    - Set a separate event to advertise usage of Spack.

Edison Upgrade (No concrete timeline yet - After May is what we've been told).  
    - Good testing ground for consultants to maintain their stack using Spack.

Ask users to start using Spack for building their own software.  
    - Consultants will provide recipe to user and ask for them to install with Spack.

## Production
Set up Continuous Integration System.  
Nightly tests on Cori/Edison. (Cron job)




