The MPAS-Albany Land Ice (MALI) ice sheet model is 3d higher-order ice sheet model developed by the US Department of Energy at Los Alamos National Laboratory and Sandia National Laboratories.  The model makes use of the [MPAS](https://mpas-dev.github.io/) and [Albany](https://github.com/SNLComputation/Albany) modeling frameworks.  MALI is the ice-sheet component of the Energy Exascale Earth System Model ([E3SM](https://e3sm.org/)), and as of May 2021, MALI source code is developed within the E3SM repository.  The MALI-Dev GitHub organization is the primary location for MALI development and uses a fork of the [primary E3SM repository](https://github.com/E3SM-Project/E3SM).  This document provide guidelines for working with MALI in the development fork.

# Code Organization #
* MALI code is located within the E3SM repository at `components/mpas-albany-landice/src`.
* MALI can be compiled as a standalone executable independent of E3SM by using the Makefile located at `components/mpas-albany-landice/Makefile`.
* Directions for how to compile on machines currently supported can be found within the [COMPASS documentation](https://mpas-dev.github.io/compass/legacy/). 
* Prior to May 2021, MALI lived with the [MPAS-Dev/MPAS-Model](https://github.com/MPAS-Dev/MPAS-Model/pulls) repository.  Old Pull Requests can be found there by using the `Land Ice` PR label.

# Development Workflow #
* The primary branch used for collecting features branches in `MALI-Dev/E3SM` is `develop`.  The MALI team will do our development here and then periodically update MALI in E3SM by opening Pull Requests for merging `MALI-Dev/E3SM` back into `master` on `E3SM-Project/E3SM`.
* TODO: Decide if we will use forks or all push to the same repo.
* Branches for new features should always be made off of `develop`.  Similarly, new Pull Requests should be made to `develop`.  This will be the default when you open a PR.
* Name your branch `$user/mali/$feature` where `$user` is your Github username and `$feature` is a short phrase describing your feature.  Example: `matthewhoffman/mali/hydro_channel_CFL`.  This naming convention is required by E3SM, and we have to follow it in our fork of E3SM to ensure uniformity when we merge MALI developments back to the primary E3SM repo.
* **Important:** When doing your MALI development, your code changes should only touch the `components/mpas-albany-landice` directory.  If you find you need to modify other files, your branch needs to be coordinated with E3SM development and a Pull Request to the primary E3SM repo is likely the more appropriate workflow.
* After opening a PR assign a reviewer and tags as appropriate.

# Automated Testing System #
[Configuration Of Model for Prediction Across Scales Setups (COMPASS)](https://github.com/MPAS-Dev/compass/) is an automated system to set up test cases for MALI and MPAS-Ocean.  COMPASS is currently undergoing a transition to conda package.  Detailed instructions are available [here](https://mpas-dev.github.io/compass/latest/).  Nightly testing of MALI is performed on Cori three times per week.  The test suite should also be run manually before merging any PRs to `develop`.  Instructions for this will be added here once the COMPASS workflow has stabilized.