### Contents
- Summary of the repository organization
- Testing Overview

# 1. Summary of the repository organization

Along with the core [MOM6](https://github.com/NCAR/MOM6.git) repository, we maintain an interface repository, called [MOM_interface](https://github.com/ESCOMP/MOM_interface.git). The core MOM6 repository is a fork of GFDL's MOM6 repository and is shared with the greater MOM6 community, whereas the interface repository is specific to CESM only. This page describes the development and testing workflows for both repositories.

While more information can be found in [Repository Structure](Resources#repository-structure) section, we note here that this two-tier repository organization allows us to separate concerns and streamline the implementation of CESM-specific parameterization choices, test suites, tools, and mechanisms without interfering with the core MOM6 repository shared with the broader MOM6 community.

# 2. Testing overview

- **Automated CI tests:** Both MOM6 and MOM_interface repositories are equipped with Travis CI tests that are run automatically when a pull request is submitted. These tests are lightweight sanity checks that can be run on a very few numbers of cores. In the case of MOM6, the tests include idealized and simple standalone MOM6 runs. In the case of MOM_interface, the tests include consistency and linting tests for the parameterizations database located in `param_templates` and doctests for the `MOM_RPS` module located in `cime_config`. For a pull request to be evaluated, all Travis CI tests muss pass.

- **CESM Test suites:** ...

# 3. Development Workflow

...
