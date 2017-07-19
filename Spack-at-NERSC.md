## Introduction
NERSC consultants will have access to a pseudo-user by the name of swowner. The purpose of swowner is to install packages under /global/common/sw/ or other areas where software is installed under admin permissions. This guide will highlight some of the features available in Spack and also run you through an example workflow. The goal of this guide is to help consultants develop some kind of workflow as well as become a reference guide to users.

# git clone method of installing spack
To begin using this guide make sure Spack is installed (aka cloned) into your home directory. Installation is as easy as: 

```bash
$ git clone https://github.com/NERSC/spack.git
```  

# using spack_setup.sh
We have provided a spack_setup.sh script for consultants to use. This will create a directory with your user name and make $HOME point to that directory. It will also do a git sparse-checkout of the package repo. 

```bash
$ sh spack_setup.sh
```

## Spack Packages  
Hopefully your package is popular enough to already have a `package.py` already written. If you're not sure whether your package is already in the Spack repo then do:   
```bash
$ spack list
```
Spack has about > 1400 packages available (as of 6/12). Let's assume that you are lucky and your package is available, we'll go through the basics of package writing in a different section but just be aware that package file writing can get pretty complicated if your package's install is complicated. Like all things software, you're better off avoiding package file development and let someone else do it but sometimes you'll be that someone else.

## Detecting Compilers on Your System
Spack has the ability to automagically detect the compilers present on your system. It does this via modules on our Cray system and then points them to the Cray compiler wrappers so you don't have to worry about bypassing them. To find all the compilers present on your system run:  

``$swowner: spack compiler find``  

With no arguments and it will detect both the front-end and back-end compilers for you. To confirm this run:  

``$swowner: spack compilers``  

which will then produce this output:


## Installing Your Package (A workflow example)
Let's assume that Alyssa P. Hacker is trying to install `gromacs` for each of the programming environments. She will first login as swowner
  
``$aphacker: usgrsu swowner``  

She should enable shell-support from Spack by using the setup-env.sh script provided within the shared directory of Spack.

``$swowner: . $SPACK_ROOT/share/spack/setup-env.sh``  

This will enable shell support from Spack that allows for shell commands through the Spack wrapper. 

She is now logged in as the swowner account and invoke the Spack command to install `gromacs`.  

``$swowner: spack install gromacs target=ivybridge``  
 
**NOTE: This example is for the Edison upgrade. We cross compile to ivybridge to target for Edison**

Alyssa could have specified the compiler, but Spack is able to choose some defaults. Spack's default compiler of choice is the GNU compilers but this can be changed under the `packages.yaml` configuration file (More on this later).  

Once this command is generated Spack will then download and install each package that your package depends on. In other words, Spack will install all the dependencies of gromacs as well as the dependencies of those dependencies. 

Spack will notify once the package has been installed. You can check this by running the command:

``$swowner: spack find -p``  

which will produce this output:  
```bash  
==> 8 installed packages.                                                                                                               │
-- cray-cnl6-ivybridge / gcc@6.3.0 --------------------------------                                                                       │
    cmake@3.8.1        /global/common/sw/cray/cnl6/ivybridge/cmake/3.8.1/gcc/6.3.0/tft5myv                         │
    fftw@3.3.6.1       /opt/cray/pe/fftw/3.3.6.1/ivybridge                                                                                │
    gromacs@2016.3     /global/common/sw/cray/cnl6/ivybridge/gromacs/2016.3/gcc/6.3.0/nygucva                      │
    mpich@7.4.4        /opt/cray/pe/mpt/7.4.4/gni/mpich-gnu/5.1                                                                         │
    ncurses@6.0        /global/common/sw/cray/cnl6/ivybridge/ncurses/6.0/gcc/6.3.0/g5ryw7v                         │
    openssl@1.0.2k     /global/common/sw/cray/cnl6/ivybridge/openssl/1.0.2k/gcc/6.3.0/yvdij4x                      │
    pkg-config@0.29.2  /global/common/sw/cray/cnl6/ivybridge/pkg-config/0.29.2/gcc/6.3.0/4mgeofl                   │
    zlib@1.2.11        /global/common/sw/cray/cnl6/ivybridge/zlib/1.2.11/gcc/6.3.0/hmujgbu
```  
The command with the `-p` flag allows us to see the path for the installation of all these packages. One of the cool things about Spack is that you never have to remember these paths. If you are interested in moving to the location and have enabled shell-support you can 'cd' into the directory quite easily.  

``$swowner: spack cd -i gromacs`` 

This will then cd you into the installed directory.  

Like every good consultant, Alyssa is lazy and doesn't want to repeat commands over and over again. She instead creates a bash script to install for each of the programming environments:  

```bash
#!/bin/sh
compilers=(
    %gcc
    %intel
    %pgi
)

for compiler in "$(compilers[@]}"
do
    spack install gromacs $compiler
done
```  

She then takes a sip of her coffee, answers e-mails/tickets and then waits for the install to complete. 

## Building for Other Platforms
At NERSC, software is maintained for all systems. Currently NERSC maintains software on Cori (Cray-XC40), Edison (Cray-XC30), Genepool (debian6 -> sles12), PDSF (sles11). Systems at NERSC have a shared home directory which means that only one instance of Spack needs to exist. However, since Spack is smart enough to avoid interfering with other builds, consultants can feel free to have their own install of Spack available on their home directory. To build for a specific platform just ssh into that platform and begin using Spack. 
                             
### setup-spack.sh
The setup_spack.sh does the following three things:
Creates a subdirectory on the swowner’s home directory with your own username, and set it to your new HOME for Spack to read configuration files from, then put the following config.yaml file in the new ``$HOME/.spack directory``:

    swowner@cori02:~/.spack> cat config.yaml  

    config:
         install_path_scheme: 
                 "${PLATFORM}/${OS}/${TARGET}/${PACKAGE}/${VERSION}/${COMPILERNAME}/${COMPILERVER}/${HASH:7}"
         install_tree: /global/common/sw
         build_stage:
             - /scratch2/scratchdirs/swowner/$SUSER/swbuild   #SUSER is your username
 
which makes the installations go to the ``/global/common/sw`` instead of the default location (``/global/homes/s/swowner/spack/opt/spack/<os-target>``) . Please follow the directory structure as indicated in this config.yaml file for all your production builds, for instance, zlib built with a gnu compiler would be installed in the directory like the following:

    /global/common/sw/zlib/1.2.11/gcc/6.4.1/abdsdjf/

Creates a repos.yaml file in your ``/global/homes/s/swowner/<YourUserName>/.spack/cray`` directory:

    swowner@cori01:~/.spack/cray> cat repos.yaml
    repos:
        - /global/homes/s/swowner/zz217/spack-packages
        - /global/homes/s/swowner/spack/var/spack/repos/builtin

Runs ``git clone https://github.com/NERSC/spack-packages.git`` from your sub home directory. 

**Note**: you can put your own shell settings in your sub home directory:  
    
    /global/homes/s/swowner/\<YourUserName\>/\<YourUserName\>.bash_profile.ext  
    /global/homes/s/swowner/\<YourUserName\>/\<YourUserName\>.bashrc.ext  

These two files are sourced automatically when you do usgrsu swowner account. 

## Spack software installation directories for NERSC platforms:
                                      
| Installation Directory | System*  |   
| ---------------------- | -------- |  
| /global/common/sw/cray/cnl5/ivybridge | Edison |
| /global/common/sw/cray/cnl6/ivybridge | Edison (for CLE6) |
| /global/common/sw/cray/cnl6/haswell   | Cori Haswell |
| /global/common/sw/cray/cnl6/mic_knl   | Cori KNL |
| /global/common/sw/linux/debian6/x86_64 | Genepool |
| /global/common/sw/linux/scientific6/x86_64 | PDSF | 

**Please put the modulefiles to ``/global/common/sw/<platform>/<os>/<target>/modulefiles``**
We will add this module path on each system when we are ready, until then please make modulefiles also available on the ``/usr/common/software/modulefiles`` directory (as you would do currently).

## How to Build Packages for Each System  
### To compile on Edison (for CLE 5, the current CLE version):
1)Use ``–host=x86_64`` as a **configure option** (so to skip compiler checks) to cross compile for Edison compute nodes. (for **intel compiler**)

2)If the package does not provide the ``–host`` configure option, please compile on a compute node
 
### To compile for Edison CLE6 now: We can compile from a Cori login node before Edison CLE 6 upgrade
```sh
    module swap craype-haswell craype-ivybridge
    spack install  <PackageName> target=ivybridge
```

### To compile for Cori Haswell:
```sh
    spack install <PackageName> # haswell is default target
```

### To compile for Cori KNL:
```sh
    spack install <PackageName> target=mic_knl
```

In addition need to use ``--host=x86_64`` option or compile on KNL nodes to work around the cross compilation issue (the same issue as on Edison. Currently to compile on KNL nodes, you need to do the following before compiling:

```sh
    module unload udreg dmapp
    module use ~swowner/private-modules/modulefiles
    module load udreg dmapp static_libs
```
 
 
 
### To compile on PDSF and Genepool:
```sh 
    spack install <PackageName>
```
