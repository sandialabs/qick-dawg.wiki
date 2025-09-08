## Git Submodules

Git submodules are a way to include one Git repository inside another. They’re typically used when you want to include an external project in your repository while keeping the submodule version history separate.

When you add a submodule, your main repository points to that specific commit in the submodule’s repository. That version stays fixed unless you manually update the submodule reference (in the .gitmodules file).

To have the latest version of the submodule than the one referenced by the main repository, you must either update the submodule reference within the main repository (in the .gitsubmodule file) or manually clone and check out the latest changes directly within the submodule directory.

## QICK Submodule

This qick-dawg repository includes an embedded, independent version of QICK as a Git submodule.

When cloning or pulling this repository, make sure to also initialize and update the submodules. 
Run the following command after cloning or pulling the qick-dawg repo:

     git submodule update --init --recursive

#### First-Time Installation

To install the qick-dawg libraries for the first time, follow the instructions in the Jupyter notebook link: [QICK-DAWG Installation Guide](https://github.com/sandialabs/qick-dawg/blob/submodule/installation/Install_Packages.ipynb)