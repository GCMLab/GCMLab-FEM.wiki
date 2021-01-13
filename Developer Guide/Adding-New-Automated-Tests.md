Automated testing can be run using the _RunTests.m_ script in the main file directory. When adding a new feature to the code, the implementation of that new feature should be accompanied by a new test which checks that new feature.

# Organization

All of the functions necessary for automated testing are stored in the Test Files directory. Each individual test is associated with:
* A config file
* A mesh file
* A check file
* A run file

# Config and mesh files
Config and mesh files determine the loads, mesh, and geometry of each test. Config files contain the direction to the appropriate mesh files. Config and mesh files may be shared by multiple tests for efficiency. Config files are stored in Test Files\Config Files, while mesh files are stored in Test Files\Mesh Files. 

# Check files
Check files take the output from the finite element analysis and calculate some kind of error measurement. The error measurement will depend on the feature and type of test being run. For example, a patch test might calculate the error norm between the finite element displacements and stresses and the known linear displacement field and and constant stresses. Check files may be shared by multiple tests for efficiency. Check files are stored in Test Files\Check Files.


# Run Files
Run files are individual scripts for each test which are run by the RunTests script. The run files do the following:
1. Direct the script to the appropriate config file
2. Run the finite element analysis
    * Depending on the type of test, run files may be used to run multiple analyses - such as in the case of a convergence study.
3. Direct the script to the appropriate check file
4. Check whether the error measurement calculated by the check file meets some set pass criterion.
    * For example, a patch test might check that the calculated error norm between the finite element and exact solution is 0 (i.e, that the solution is exact).

# Adding a new test from the templates
To add a new test, use the template run file, _RunTest_Template.m_.

1. Save the template with a descriptive name.
   * Example: RunPatchTestT6.m
2. Fill out the header with a short description of what the test runs
   * Template:
>[[/Developer Guide/images/header_template.PNG]] 
   * Example:
>[[/Developer Guide/images/header_example.PNG]] 
3. Update the output test name
   * Template:
>[[/Developer Guide/images/testname_template.PNG]] 
   * Example:
>[[/Developer Guide/images/testname_example.PNG]] 
4. Direct the run file to the appropriate config files and run the analysis.
   * Template:
>[[/Developer Guide/images/run_template.PNG]] 
   * Example:
>[[/Developer Guide/images/run_example.PNG]] 
5. Direct the run file to the appropriate check file, and set a check criterion.
   * Template:
>[[/Developer Guide/images/check_template.PNG]] 
   * Example:
>[[/Developer Guide/images/check_example.PNG]] 
6. Update _RunTests.m_ to run the test. Provide a descriptive test name, and a brief description of the pass condition.
   * _Tests can be re-ordered in this file to group similar tests together!_
   * Template:
>[[/Developer Guide/images/runtest_template.PNG]] 
   * Example:
>[[/Developer Guide/images/runtest_example.PNG]] 
7. Create a Wiki page with details of the geometry, loads, material properties, and the solution against which the finite element results are checked.
