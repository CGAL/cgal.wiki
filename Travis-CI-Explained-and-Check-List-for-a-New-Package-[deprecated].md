Every GitHub Pull Request made in `CGAL/cgal` will trigger a Continuous Integration tool named Travis CI, which will perform a series of tests in an Ubuntu environment. If successful, a green check will be added next to the last tested commit on the GitHub page of the PR, if failed a red cross. The orange dot indicates that the tests are ongoing. Clicking on the result mark will open a dialog containing a link redirecting to the tests page on Travis.
On this page, there is a list of jobs. The first one is named CHECK, the other ones test several packages, and each line reports if there are errors or not using the same mark system as used in GitHub. You can click on the job line to access its logs and look for any interesting information, most of the time the error(s) that caused the job to fail.

This article aims to explain the causes of failure of the CHECK job, and how to make it work.

# What Is Tested in the CHECK Job

This job tests the overall sanity of the pull request. The following checks will be made:
- The travis.yml file is up to date
- The permissions are coherent
- The licenses are OK
- All the CMakeLists are present and the projects names are correct
- All the documented headers compile independently
- The dependencies reported in package_info are up to date
- The Travis PACKAGES Matrix is up to date
- Non standard CGAL installation works
- CGAL used in a minimal external project works

# Fixing a Failing Travis Job

Here is a list of possible fixes if your pull request is failing the Travis job:

## Update Travis Configuration File
If a new package is being added, Travis' configuration file must be updated:

- Go to the cgal_root/.travis directory and call generate_travis.sh. It will parse the directories of the cgal_root directory and report every one of them that contains a PACKAGE/package_info/PACKAGE/maintainer file as a package, and rebuild its own PACKAGE matrix accordingly. It will then use it to generate a new .travis.yml file. If the new file differs from the previous one, it will be stated in the console. If the packages list has been updated, it is expected to change, so if the .travis.yml file does not change, check the structure of your package.
- Commit the modified .travis.yml file.

Note that if the .travis.yml logic has to be modified (unlikely), edit the template.txt file instead, and run genereate_travis.sh again.

## Permissions
If you are working on windows, the permissions of your new files will probably be wrong. You can run `cgal_root/Scripts/developer_scripts/detect_wrong_permissions` to find out which files are concerned, and correct it with chmod. On windows it will probably mean run `chmod -x` on all new files.

## Licenses
Every file needs to have a license header stating the intellectual owner, the authors and most of all the `SPDX-License-Identifier`. You can take any CGAL header as example and adapt to your situation. Files under the GPL-3+ license will need to include a specific header, as explained [here](https://github.com/CGAL/cgal/wiki/License#including-license-headers-in-package-header-files).

## Package Structure
Make sure that the [package directory structure](https://github.com/CGAL/cgal/wiki/Directory-Structure-for-Packages) has been respected, especially the `package_info` part: the file `PACKAGE/package_info/PACKAGE/dependencies` must be up to date. To find all the needed dependencies, you can use the travis report, that will state which dependencies are missing or which ones are not needed. You can also call the script yourself before pushing the PR. To do so, run `cmake` (using the CGAL's CMakeLists) with options `CGAL_ENABLE_CHECK_HEADERS` and `CGAL_COPY_DEPENDENCIES` enabled, and make the target `packages_dependencies` (or simply `make pkg_[yourpackage]_deps`). It will report the problems.

If you still have trouble with errors in Travis, feel free to ask for help in your pull request.
