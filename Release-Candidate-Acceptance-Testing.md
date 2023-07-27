## Release Candidate Acceptance Testing Checklist:

**General PARETO Testing**

* Confirm all tests on GitHub Actions Pass
* Check that PARETO Documentation appears without obvious formatting errors

**Jupyter Notebook Testing**

* All Jupyter notebooks should run without error (test locally)
* Note:  Jupyter Notebooks are located in the [example directory](https://github.com/project-pareto/project-pareto/tree/main/pareto/examples)

**PARETO UI Testing**

* User can successfully upload a strategic input spreadsheet from [case_study directory](https://github.com/project-pareto/project-pareto/tree/main/pareto/case_studies)
* User can successfully run model with default settings to optimality (Gurobi license okay)
* Results are visible in the output