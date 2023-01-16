On E3SM-supported machines (Cori, Perlmutter, Anvil, Chrysalis, Compy, and Chicoma), MALI dependencies are maintained in the compass python package, and instructions for compiling MALI on those machines are described on a [separate page](Cori, Perlmutter, Anvil, Chrysalis, Compy, and Chicoma).  **Running MALI on other machines is not supported, but this page describes instructions and advice for how users of other machines can try to compile and run MALI on their own.**

[fdskj](fdsjklfjdslkfsd)
develop branch
https://github.com/E3SM-Project/spack


spack --insecure install --dirty --keep-stage albany%gcc@8.3.0+mpas ^openmpi@3.1.4 %gcc@8.3.0


spack  install parallelio@2_5_2 %gcc@8.3.0 ^openmpi@3.1.4%gcc@8.3.0 this step installed parallelio