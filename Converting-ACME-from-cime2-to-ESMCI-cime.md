This is on the general ESMCI wiki so everyone can review and spot potential problems.

# Guide for converting ACME from cime2 to the latest ESMCI cime

## Prior to doing the upgrade, work with ESMCI/cime standalone.

1. Do one last merge from ACME/cime to ESMCI/cime  (in progress)

1. Freeze development in ESMCI/cime as much as possible (will still need pe-layout updates for ongoing v1 work).

1. Verify that cime_config/acme/machines/config_grids.xml has needed low-res grids for testing ACME cases (ne30_ne30 and ne30_oEC30

1. Edit cime_config/acme/machines/config_files.xml to use one file for the active components for COMPSETS_SPEC_FILE, PES_SPEC_FILE, TEST_MODS_DIR.

## Doing the upgrade
After updating ACME master and creating/checking out a branch for the work:

1. Replace the existing subtree with the latest ESMCI CIME

1. Verify CIME-only cases still work (this is being extra-careful)

1. In each active component directory, more/rename content of cimetest subdir to cime_config

1. Try a simple land-only I-case. (the case that uses the least number of active components)

1. Try an F-case

1. Try a low-res WCYCLE case

1. If all working, add remaining grids for high res and MPAS cases

1. Get acme_developer and acme_integration to pass (at same level as with old CIME)

1. In parallel with above, machine POC's check that module/soft behavior is the same from the new config_machiens.xml 

## After merge of CIME5 to master

1. Break the component definitions up in to separate config_cime directories



