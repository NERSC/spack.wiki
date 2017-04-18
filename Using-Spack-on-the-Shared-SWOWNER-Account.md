## Introduction
We will use a single Spack instance on the shared swowner account, ``/global/homes/s/swowner/spack``. The spack command is in the default _PATH_ on the swowner account. Please do **not** update the ``/global/homes/s/swowner/spack`` directory without letting Mario and Zhengji know until we are all set. In addition, please do not modify any configuration files under the ``/global/homes/s/swowner/spack/etc`` directory, instead put all your configuration files to your sub home directory (``/global/homes/s/swowner/<YourUsername>/.spack``).

Our software installations for all systems will be under the /global/common/sw directory.
We will ask CSG to maintain a link from ``/sw`` -> ``/global/common/sw`` for all machines later for convenience.
 
Note, since all staff (UEG, APG, DAS) share the swowner account, it is important to follow the instructions below EXACTLY, so that we do not interfere with other people’s software build processes. 

Before setting up your Spack environment on the swowner account, make sure that you have a github account that can access the https://github.com/NERSC/spack-packages.git.

## Steps to use Spack on SWOWNER
First time setup:
1) Login to Edison or Cori, then
1) usgrsu swowner
2) setup_spack.sh
3) exit
                               	
Once the initial Spack setup is done, do
1) usgrsu swowner
2) cd
3) cd spack-packages ; git pull    # make sure you have everyone’s latest changes
4) Then use spack to work on your own software packages 
5) if the <PackageName>.py is ready to share with other people, please upload it to the NERSC spack-packages repo.

### setup-spack.sh
The setup_spack.sh does the following three things:
Creates a subdirectory on the swowner’s home directory with your own username, and set it to your new HOME for Spack to read configuration files from, then put the following config.yaml file in the new ``$HOME/.spack directory``:

    swowner@cori02:~/.spack> cat config.yaml  

 
    config:
         install_path_scheme: "${ARCHITECTURE}/${PACKAGE}/${VERSION}/${COMPILERNAME}/${COMPILERVER}/${HASH:7}"
         install_tree: /global/common/sw
         build_stage:
             - /scratch2/scratchdirs/swowner/$SUSER/swbuild   #SUSER is your username
 
which makes the installations go to the`` /global/common/sw`` instead of the default location (``/global/homes/s/swowner/spack/opt/spack/<os-target>``) . Please follow the directory structure as indicated in this config.yaml file for all your production builds, for instance, zlib built with a gnu compiler would be installed in the directory like the following:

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
| /global/common/sw/cray-cnl5-ivybridge | Edison |
| /global/common/sw/cray-cnl6-ivybridge | Edison (for CLE6) |
| /global/common/sw/cray-cnl6-haswell   | Cori Haswell |
| /global/common/sw/cray-cnl6-mic_knl   | Cori KNL |
| /global/common/sw/linux-debian6-x86_64 | Genepool |
| /global/common/sw/linux-scientific6-x86_64 | PDSF | 

**Please put the modulefiles to ``/global/common/sw/<os-target>/modulefiles``**
We will add this module path on each system when we are ready, until then please make modulefiles also available on the ``/usr/common/software/modulefiles`` directory (as you would do currently).

## How to Build Packages for Each System  
### To compile on Edison (for CLE 5, the current CLE version):
1)Use ``–host=x86_64`` as a configure option (so to skip compiler checks) to cross compile for Edison compute nodes. (for intel compiler)
2)If the package does not provide the ``–host`` configure option, please compile on a compute node
 
### To compile for Edison CLE6 now: We can compile from a Cori login node before Edison CLE 6 upgrade
    module swap craype-haswell craype-ivybridge
    spack install  <PackageName> target=ivybridge

### To compile for Cori Haswell:
    spack install <PackageName>

### To compile for Cori KNL:
    spack install <PackageName> target=mic_knl

In addition need to use ``--host=x86_64`` option or compile on KNL nodes to work around the cross compilation issue (the same issue as on Edison. Currently to compile on KNL nodes, you need to do the following before compiling:

    module unload udreg dmapp
    module use ~swowner/private-modules/modulefiles
    module load udreg dmapp static_libs
 
 
 
### To compile on PDSF and Genepool: 
    spack install <PackageName>
