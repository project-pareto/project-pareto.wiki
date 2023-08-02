# Working with the PARETO documentation

We use [Sphinx](https://www.sphinx-doc.org/) for writing and building our online documentation.
This is a tool that translates a set of plain text `.rst` ([reStructuredText](https://docutils.sourceforge.io/rst.html)) files into various output formats, such as HTML or PDF
(via LaTeX).

## Building the documentation locally

1. Clone the repository and create a Conda environment for development as per the [developer section of the Getting Started](https://pareto.readthedocs.io/en/latest/getting_started/index.html#core-dev) guide.
2. Navigate to the local clone of the repository and activate the `pareto-dev` environment
  ```sh
  cd project-pareto
  conda activate pareto-dev
  ```
3. Run the `make html` command to build the HTML version of the documentation locally, specifying `docs` as the working directory through the `-C` option:
  ```sh
  make -C docs html
  ```
4. If needed, the `make clean` command can be used to remove the HTML build output folder:
  
  ```sh
  make -C docs clean
  ```

## More information

Visit the [Sphinx Style Guide](https://www.sphinx-doc.org/en/master/usage/restructuredtext/basics.html) for information on
syntax rules, tips, and FAQ.


