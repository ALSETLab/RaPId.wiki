
Check the  [Software requirements](https://github.com/SmarTS-Lab/iTesla_RaPId/wiki/User-doc-dependencies) to verify that you have all necessary software before installing RaPId.

## Step-by-step guide
1. To get access to RaPId, you can either:
  1. Download a release from [Releases](https://github.com/SmarTS-Lab/iTesla_RaPId/releases) and un-zip it to a folder, or
  2. Clone the repository using Git from [RaPId home](https://github.com/SmarTS-Lab/iTesla_RaPId) folder and chose a commit that you would like to use as a working copy.
2. After creating a local copy on your computer in step 1, open Matlab.
3. Run the script ``setup_rapid.m`` located in the ``Rapid/Source``-folder where ``Rapid`` is the name given to the base-folder in step 1.
4. Check that the dependency check didn't prompt any warning.
5. The GUI of the toolbox will be launched upon successful installation.

RaPId should now be succesfully installed and the scripts ``run_rapid_gui`` and ``run_rapid_cmd`` can be executed from any workspace in Matlab.

If you have followed this guide, but still expericenced any issue with the installation of RaPId, feel free create a issue at [Issues](https://github.com/SmarTS-Lab/iTesla_RaPId/issues).
