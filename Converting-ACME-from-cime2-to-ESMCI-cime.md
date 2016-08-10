

# Guide/steps for converting ACME from cime2 to the latest ESMCI cime

## Prior to doing the upgrade, work with ESMCI/cime standalone and ACME source.  The following can be done in any order

1. Create tool for converting ACME/cime/scripts/Tools/config_grid.xml to ESCMI/cime/cime_config/acme/config_grid.xml and apply tool.  DONE

1. Create tool for converting ACME/cime/machines-acme/config_pes.xml to ESMCI/cime/cime_config/acme/allactive/config_pes.xml  DONE

1. Remove any tests using pop because we don't want to upgrade that component to CIME5.  DONE

1. Move ACME/cime/scripts-acme/pointclm to ACME/components/clm/tools/shared/PTCLM   DONE

1. In each active component, create a cime_config directory  DONE
    1.  git mv cimetests to cime_config/testdefs"
    1.  Seed cime_config with config_compsets.xml, config_component.xml from conversion done by Mariana using the May 22 version of the combined ACME cime2 config_compsets.xml. 
    1.  Issue a PR for the above for each model.   Ask spokes to check content of new config_component.xml and config_compsets.xml
    1.  Update contents of cime_config during the test merge.

1. Perform test upgrades.  See Issue #228 for updates and discussion.  - Assigned to Jacob
    1. Make PRs to update CIME as necessary for ACME to work.

1. Port remaining officially-supported machines.
    1.  Mira/Cetus - DONE
    1.  Edison/Cori - DONE
    1.  Titan, including Openacc support -  Assigned to Wilke
    1.  Eos - Assigned to Sarich

1. POC's for unsupported machines start porting.  TASKS HAVE BEEN ASSIGNED to ACME POCs

1. Fix HOMME testing functionality - Assinged to Foucar

1. Fix SAVE_TIMING functionality - Assigned to Foucar.

## Doing the upgrade

Everything needed for ACME to work with ESCMI CIME should already be in CIME when the merge starts.  The only changes will be to switch out the subtree and do the final changes in the components.

1. After an alpha tag, freeze all development in ACME/cime.

1. Do one last merge from ACME/cime to ESMCI/cime  (Development up to 6-3 merged in PR #217; Need to do one more)
    1. This might be done by-hand, bringing in each change to config_grids or config_compsets.

1. Replace the existing subtree with the latest ESMCI CIME

1. Verify CIME-only cases still work (this is being extra-careful)

1. In each active component directory, finish the content of cime_config
    1. "git mv" bld/usr_nl_ _model_ to cime_config/
    1. "git rm" bld/_model_.cpl7.template

1. Try a simple land-only I-case. (the case that uses the least number of active components)

1. Try an F-case

1. Try a G-case

1.  Try a D-case

1. Try to run a low-res WCYCLE case

1. Try to compile a high-res WCYCLE case.

1. Get acme_developer and acme_integration to pass (at same level as with old CIME) on skybridge

1. Issue PR.

## After merge of CIME5 to master

1. Re-implement omitted features.
The following features were not merged from ACME to ESMCI cime and need to be reimplemented:

    1. Module loading/unloading hacks.  Was needed on NERSC machines.  Mods to ModuleLoader.pm.

