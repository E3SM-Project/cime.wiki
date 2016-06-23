This is on the general ESMCI wiki so everyone can review and spot potential problems.

# Guide for converting ACME from cime2 to the latest ESMCI cime

## Prior to doing the upgrade, work with ESMCI/cime standalone.

1. Do one last merge from ACME/cime to ESMCI/cime  (in progress)

1. Freeze development in ESMCI/cime as much as possible (will still need pe-layout and mapping updates for ongoing v1 work).

1. Verify that cime_config/acme/machines/config_grids.xml has needed low-res grids for testing ACME cases (ne30_ne30 and ne30_oEC30

1. Edit cime_config/acme/machines/config_files.xml to use one file for the active components for COMPSETS_SPEC_FILE, PES_SPEC_FILE.

1. Remove any tests using pop or cice because we don't want to upgrade those components to CIME5.

1. Move ACME/cime/scripts-acme/pointclm to ACME/components/clm/tools/shared/PTCLM

1. In each active component, "git mv" the currently unused "cimetest" directory to "cime_config".
    1.  In the new cime_config, create a directory called "testdefs"
    1.  git mv the existing teslist_ _model_.xml, ExpectedTestFails.xml and "testmods_dirs" to the "testdefs" subdir.
    1.  Seed cime_config with config_compsets.xml, config_component.xml and config_pes.xml from cesm1.5beta6  OR
    1.  Convert content of current config_compsets.xml to new config_compsets.xml, config_component.xml
    1.  Issue a PR for the above for each model.   Ask spokes to check content of new config_component.xml and config_compsets.xml

1.  Test upgrades can now start

1. Finish converting ACME grids (high res and MPAS and other(?)) to new format.

1. Machine POC's check that module/soft behavior is the same from the new config_machiens.xml using CIME standalone and A,X cases.


## Doing the upgrade
The following all takes place on a single branch.

1. Replace the existing subtree with the latest ESMCI CIME

1. Verify CIME-only cases still work (this is being extra-careful)

1. In each active component directory, finish making the content of cime_config
    1. "git mv" bld/_model_.buildlib to cime_config/buildlib
    1. "git mv" bld/_model_.buildnml to cime_config/buildnml
    1. "git mv" bld/usr_nl_ _model_ to cime_config/
    1. "git rm" bld/_model_.cpl7.template

1. Try a simple land-only I-case. (the case that uses the least number of active components)

1. Try an F-case

1. Try a low-res WCYCLE case

1. If all working, add remaining grids for high res and MPAS cases (if not done already).

1. Get acme_developer and acme_integration to pass (at same level as with old CIME)

1. Issue PR.

## After merge of CIME5 to master

1. Break the compset definitions up in to separate files in config_cime directories

1. Break the pe_layouts up in to separate files in config_cime directories.

## Features to re-implement

The following features were not merged from ACME to ESMCI cime and need to be reimplemented:

1. "Convenient way to run OpenACC from create_newcase".  advice:  use "--compiler" to set the compiler on titan.  Implement "CAM_TARGET" using CAM_CONFIG_OPTS or an additional CPPDEF in config_compilers.

1. Module loading/unloading hacks.  Was needed on NERSC machines.  Mods to ModuleLoader.pm.

