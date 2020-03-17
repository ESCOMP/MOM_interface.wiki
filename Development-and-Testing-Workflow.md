### Contents
- Review of the repository organization
- Testing Overview
- Development and Testing Workflow
- Tagging workflow

# 1. Review of the repository organization

Along with the core [MOM6](https://github.com/NCAR/MOM6.git) repository, we maintain an interface repository, called [MOM_interface](https://github.com/ESCOMP/MOM_interface.git). The core MOM6 repository is a fork of GFDL's MOM6 repository and is shared with the broader MOM6 community, whereas the interface repository is specific to CESM only. This page describes the development and testing workflows for both repositories.

While more information can be found in [Repository Structure](Resources#repository-structure) section, we note here that this two-tier repository organization allows us to separate concerns and streamline the implementation of CESM-specific parameterization choices, test suites, tools, and mechanisms without interfering with the core MOM6 repository shared with the broader MOM6 community.

# 2. Testing overview

- **CESM Test suites:** The following two test suites are routinely tested to evaluate MOM6 pull requests and create tags to be incorporated in CESM releases. In summary, the testing workflow consists of (1) running one of the test suites below to generate baseline results, (2) applying changes to MOM6 and/or MOM_interface repositories, (3) running the test suite again to compare against the baseline, and, if all tests pass, (4) submitting pull request(s) to NCAR's MOM6 and/or MOM_interface repositories.

  - `aux_mom`: A comprehensive test suite for creating MOM6 tags or merging pull requests that bring in substantial changes. This test suite consists of about 10 tests and takes about an hour to complete on cheyenne.
  - `pr_mom`: A lightweight test suite for pull requests with small changes, e.g., pull requests with only a couple of changed files and a few hundred lines at most. The author of the pull request must ensure that the brought in changes are covered by this test suite. Otherwise, the more comprehensive `aux_mom` test must be run. This test suite consists of about 4 tests and takes around 40 minutes to complete on cheyenne.

  Note: Currently, `aux_mom` and `pr_mom` test suites can be run on the following machines: [Available machines](What's-Available#machines). Collaborators working on other machines must extend the above test suites to their machines.

- **Automated CI tests:** Both MOM6 and MOM_interface GitHub repositories are equipped with Travis CI tests that are run automatically when a pull request is submitted. These tests are auxiliary lightweight sanity checks that can be run on a very few numbers of cores. In the case of MOM6, the tests include idealized and simple standalone MOM6 runs. In the case of MOM_interface, the tests include consistency and linting tests for the parameterizations database located in `param_templates` and doctests for the `MOM_RPS` module located in `cime_config`. For a pull request to be evaluated, all Travis CI tests muss pass.

# 3. Development and Testing Workflow

The following are the five steps of the development workflow for NCAR's MOM6 and MOM_interface repositories. Note that the instructions in this section are very general and need to be adapted depending on your local CESM sandbox configuration, personal conventions, and development needs.

## Step 1: Check out the latest MOM6 and MOM_interface branches 

- **Note:** In the below instructions, it is assumed that your local CESM is in the current working directory, and is named `CESM`. It is also assumed that the remote alias `origin` points to NCAR's forks of MOM6 and MOM_interface repositories, whose URL's are https://github.com/NCAR/MOM6.git, and https://github.com/ESCOMP/MOM_interface.git, respectively. Otherwise, make sure to adapt below commands accordingly.

- If you don't have a local copy of a recent CESM sandbox, download CESM+MOM6 as described in the following section: [Downloading CESM with MOM6](Detailed-Instructions#1-downloading-cesm-with-mom6)

- Run the following commands to check out the latest main branches of MOM_interface and MOM6 repositories. As reflected in the commands, the main MOM_interface branch is `master`, while the main MOM6 branch is `dev/ncar`.
  ```
  cd CESM/components/mom
  git fetch origin
  git checkout master
  git pull origin master
  cd MOM6
  git fetch origin
  git pull origin dev/ncar
  git checkout dev/ncar
  ```

## 3.2 Create a test baseline

**Note**: **When to create a baseline?** Developers need to create a new baseline only after an answer changing commit gets introduced in MOM6 or MOM_interface. An old baseline may be re-used if an answer changing commit was not introduced since it was generated. 

After having checked out the latest MOM_interface and MOM6 branches, you can create a baseline for `aux_mom` and/or `pr_mom` test suites using the `create_test` script of CESM. (Refer to [Testing Overview](Development-and-Testing-Workflow#2-testing-overview) section to determine which test suite to use.)

- To create an `aux_mom` baseline on cheyenne, for example, run the following command. Make sure to change `[MY-TEST-ROOT]` and `[MY-BASELINE_ROOT]` in the below command with a test root path and a baseline root path of your choice. You will need to specify a new test root and a baseline root each time you create a new baseline. Therefore, it is advisable to create a *tests* and a *baselines* directories, possibly in your scratch space, since these can take large disk space and may need to be recreated once or twice a month. 
  ```
  qcmd -- CESM/cime/scripts/create_test --xml-category pr_mom --xml-machine cheyenne --test-root [MY-TEST-ROOT] --generate [MY-BASELINE_ROOT]
  ```

Once the tool finishes creating all the tests, you can check out the status of each test by running



## 3.3 Apply your changes

## 3.4 Run a comparison test against the baseline

## 3.5 Submit a pull request

# 4. Tagging workflow
