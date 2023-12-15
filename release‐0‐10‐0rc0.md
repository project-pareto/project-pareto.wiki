# PARETO: cutting release `0.10.0rc0`

## Create and/or update `0.10_rel` release branch

- [ ] **1: Clone repository in a fresh directory**

  ```sh
  pushd "$(mktemp -d)"
  git clone git@github.com:project-pareto/project-pareto.git && cd project-pareto
  ```

- [ ] **2: Switch to release branch if it exists, else create it**

  ```sh
  git checkout "0.10_rel" || git checkout -b "0.10_rel"
  ```

- [ ] **3: Review differences with the default branch**
  - [ ] Go to compare URL https://github.com/project-pareto/project-pareto/compare/0.10_rel...main
- [x] ~~**4: Cherry-pick commits onto the release branch**~~ (N/A)
- [x] ~~**5: Update version and dependencies in `./setup.py` (WaterTAP, DISPATCHES)**~~ (N/A)
- [x] ~~**6: Update version and dependencies (FOQUS)**~~ (N/A)
- [x] ~~**7: Update version (IDAES)**~~ (N/A)
- [x] ~~**8: Update version (IDAES examples)**~~ (N/A)
- [x] ~~**9: Update version (IDAES examples-pse)**~~ (N/A)
- [ ] **10: Update version and dependencies in `./setup.py` (PARETO)**
  - [ ] Open `./setup.py`
  - [ ] Search for VERSION and set it to `VERSION = "0.10.0rc0"`
  - [ ] Save and exit
  - [ ] Open `./docs/conf.py`
  - [ ] Search for `version =` and set `version = "0.10.0rc0"`
  - [ ] Search for `release =` and set `release = "0.10.0rc0"`
  - [ ] Save and exit
  - [ ] `git add setup.py docs/conf.py`
- [ ] **11: Check that the local modifications to the version are as they should**

  ```sh
  git status      # there shouldn't be any other unstaged files
  git status -vv  # the changes with the version should be there
  ```

- [ ] **12: Commit the changes to the `0.10_rel` branch**

  ```sh
  # check that we're on the correct release branch
  test "$(git branch --show-current)" = "0.10_rel" && git commit -m "0.10.0rc0"
  ```

- [ ] **13: Review the changes before pushing**

  ```sh
  git log --oneline -n 5  # it should show only one commit which is not pushed
  git push --set-upstream git@github.com:project-pareto/project-pareto.git "0.10_rel" --dry-run
  ```

- [ ] **14: Push the changes**

  ```sh
  git push --set-upstream git@github.com:project-pareto/project-pareto.git "0.10_rel"
  ```

## Updating default branch with next dev version

- [ ] **1: Clone repository in a fresh directory**

  ```sh
  pushd "$(mktemp -d)"
  git clone git@github.com:project-pareto/project-pareto.git && cd project-pareto
  ```

- [x] ~~**2: Update version and dependencies in `./setup.py` (FOQUS)**~~ (N/A)
- [x] ~~**3: Update version (IDAES)**~~ (N/A)
- [x] ~~**4: Update version (IDAES examples)**~~ (N/A)
- [x] ~~**5: Update version (IDAES examples-pse)**~~ (N/A)
- [x] ~~**6: Update version in `./docs/source/conf.py`**~~ (N/A)
- [ ] **7: Update version and dependencies in `./setup.py` (PARETO)**
  - [ ] Open `./setup.py`
  - [ ] Search for VERSION and update it to `0.11.dev0`
  - [ ] Save and exit
  - [ ] `git add setup.py`
- [x] ~~**8: Update version and dependencies in `./setup.py` and `docs/conf.py` (WaterTAP, DISPATCHES)**~~ (N/A)
- [ ] **9: Check that the local modifications to the version are as they should**

  ```sh
  git status      # there shouldn't be any other unstaged files
  git status -vv  # the changes with the version should be there
  ```

- [ ] **10: Commit the changes to the default branch**

  ```sh
  # check that we're on the default branch
  test "$(git branch --show-current)" = "main" && git commit -m "0.11.dev0"
  ```

- [ ] **11: Review the changes before pushing**

  ```sh
  git log --oneline -n 5  # it should show only one commit which is not pushed
  git push --dry-run
  ```

- [ ] **12: Push the changes**

  ```sh
  git push
  ```

## Creating the GitHub release

- [ ] **1: Generate release notes and create GitHub draft release**
  Copy and paste the following release notes into a file named `release-notes-0.10.0rc0.md`:

  ```markdown
  # 0.10 Release Candidate #0

  Start with our [online documentation](https://pareto.readthedocs.org/en/0.10.0rc0) to get started with install instructions, examples, etc.

  ## PARETO 0.10.0rc0 Release Highlights


  ```

  Or, run the following shell command to create the file in the local directory:

  ```sh
  cat <<'EOF' > release-notes-0.10.0rc0.md
  # 0.10 Release Candidate #0

  Start with our [online documentation](https://pareto.readthedocs.org/en/0.10.0rc0) to get started with install instructions, examples, etc.

  ## PARETO 0.10.0rc0 Release Highlights



  EOF
  ```

  Run this command to create a draft release using the `gh` CLI tool

  ```sh
  gh release create "0.10.0rc0" --repo "project-pareto/project-pareto" --target "0.10_rel" --title "0.10 Release Candidate #0" --notes-file "release-notes-0.10.0rc0.md" --prerelease --draft
  ```

- [x] ~~**2: Create a ZIP file for the examples and attach it to the release as an asset**~~ (N/A)
- [x] ~~**3: Update the compatibility file on `main`**~~ (N/A)
- [ ] **4: Check that the GitHub release was created successfully**
  - [ ] Go to https://github.com/project-pareto/project-pareto/releases/tag/0.10.0rc0
  - [ ] If "Draft", click on https://github.com/project-pareto/project-pareto/releases/edit/0.10.0rc0 to remove the "Draft" marker
- [ ] **5: Check that the release tag has been created in the repo**

  ```sh
  curl -sL https://github.com/project-pareto/project-pareto/archive/0.10.0rc0.zip | sha256sum
  ```

  > **NOTE**
  > - The release needs to be undrafted for this to work
  > - Use `wget` if `curl -sL` doesn't work

## Deleting the release (if needed)

- [ ] **1: Delete the release on GitHub**

  ```sh
  # add the --yes flag to skip confirmation prompt
  gh release delete --repo project-pareto/project-pareto "0.10.0rc0"
  ```

- [ ] **2: Delete the tag on the remote**

  ```sh
  pushd "$(mktemp -d)"
  git clone --depth 1 --branch "0.10_rel" https://github.com/project-pareto/project-pareto && cd project-pareto
  git push --delete git@github.com:project-pareto/project-pareto.git "refs/tags/0.10.0rc0"
  ```

- [ ] **3: Delete the tag locally**

  ```sh
  git tag --delete "0.10.0rc0"
  ```

## Checking the docs (ReadTheDocs)

- [ ] **1: Check the ReadTheDocs build**
  - [ ] Go to https://www.readthedocs.org/projects/pareto/builds and check that the build for `0.10.0rc0` has been run successfully
  - [ ] If not, edit the version at https://www.readthedocs.org/dashboard/pareto/version/0.10.0rc0/edit so that it starts building
  - [ ] If the previous step didn't work, go to https://www.readthedocs.org/projects/pareto/versions, search for the `0.10.0rc0` version, and click on "Edit"
- [ ] **2: Check that the `0.10.0rc0` tag is available on ReadTheDocs**
  - [ ] Manually, at https://pareto.readthedocs.org/en/0.10.0rc0
  - [ ] `curl -sL "https://pareto.readthedocs.org/en/0.10.0rc0" | grep "/0.10.0rc0/"`
  - [ ] `curl -sL "https://pareto.readthedocs.org/en/0.10.0rc0" | grep "Versions" --after 10 | grep "/0.10.0rc0/"`
- [ ] **3: Check that the ReadTheDocs revision (commit) on `latest` matches the release tag**

  ```sh
  curl -sL "https://pareto.readthedocs.org/en/0.10.0rc0" | grep "Revision"
  curl -sL "https://pareto.readthedocs.org/en/latest" | grep "Revision"
  curl -sL "https://pareto.readthedocs.org" | grep "Revision"
  ```

- [x] ~~**4: Check that the ReadTheDocs revision (commit) on `stable` matches the release tag**~~ (N/A)

## Creating the `project-pareto` Python package distribution

- [ ] **1: In a clean directory, clone the repo and switch to the release branch**

  ```sh
  pushd "$(mktemp -d)"
  git clone --depth 1 --branch "0.10_rel" https://github.com/project-pareto/project-pareto && cd project-pareto
  # check that the branch is at the 0.10.0rc0 tag
  git tag --list | grep "0.10.0rc0"
  ```

- [ ] **2: Create a new Conda environment for building the package and activate it**

  ```sh
  # bash/zsh
  _build_env_name="build-project-pareto-0.10.0rc0"
  conda create --yes python=3.9 pip setuptools wheel twine --name "$_build_env_name" && conda activate "$_build_env_name"
  # test that the pip executable is the one from the environment
  which pip | grep "$_build_env_name"
  ```

- [ ] **3: Install the package (**NO EDITABLE MODE**)**

  ```sh
  pip install --no-cache-dir .
  ```

- [ ] **4: Check that the installed package has the proper tags**

  ```sh
  pip list | grep "0.10.0rc0"
  pip show project-pareto | grep "0.10.0rc0"
  ```

- [ ] **5: Run "smoke tests" for the installed package (**once uploaded to PyPI, IT CANNOT BE DELETED!**)**

  ```sh
  pushd "$(mktemp -d)" && pip install pytest && pytest --pyargs pareto ; popd
  ```

- [x] ~~**6: Remove large directories to avoid exceeding size limits**~~ (N/A)
- [ ] **7: Build the `sdist` and `bdist_wheel` distributions**

  ```sh
  python setup.py sdist bdist_wheel
  ```

- [ ] **8: Check that the directory size is below PyPI's maximum**

  ```sh
  ls -lh dist/*
  _maxsize=100000  # 100 MB
  _dirsize=$(du -s dist/ | cut -f 1) ; echo $_dirsize
  [ "$_dirsize" -lt "$_maxsize" ]
  ```

- [ ] **9: Upload the distributions to the test PyPI**

  ```sh
  # bash/zsh
  # assumes that the ~/.pypirc config file exists and defines the "testpypi" repository
  grep "\[testpypi\]" ~/.pypirc && twine upload --repository testpypi dist/*
  ```

  > **NOTE**  It might take a while for the uploaded package to become available for `pip install`

- [ ] **10: Test package from test PyPI in a dedicated temp Conda environment**

  ```sh
  _test_env_name="test-project-pareto-0.10.0rc0"
  conda create --yes python=3.9 --name "$_test_env_name" && conda activate "$_test_env_name"
  which pip | grep "$_test_env_name"
  pip install -i https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple "project-pareto==0.10.0rc0"
  pushd "$(mktemp -d)" && pip install pytest && pytest --pyargs pareto ; popd
  conda deactivate && conda env remove --name "$_test_env_name"
  ```

- [ ] **11: Upload the distributions to the **real** PyPI**

  ```sh
  conda activate "$_build_env_name"
  # assumes that the ~/.pypirc config file exists and defines the "realpypi" repository
  grep "\[realpypi\]" ~/.pypirc && twine upload --repository realpypi dist/*
  ```

  > **NOTE**  It might take a while for the uploaded package to become available for `pip install`

- [ ] **12: Install package from real PyPI and generate requirements/environment files**

  ```sh
  # bash/zsh
  _rel_prefix="project-pareto-0.10.0rc0"
  _env_name="${_rel_prefix}-env"
  _conda_file_name="environment-${_rel_prefix}.yml"
  _pip_file_name="requirements-${_rel_prefix}.txt"
  conda create --yes python=3.9 --name "$_env_name" && conda activate "$_env_name"
  which pip | grep "$_env_name"
  pip install "project-pareto==0.10.0rc0"
  pushd "$(mktemp -d)"
  conda env export -n "$_env_name" -f "$_conda_file_name"
  pip freeze > "$_pip_file_name"
  gh release upload "0.10.0rc0" "$_conda_file_name" "$_pip_file_name" --repo "project-pareto/project-pareto"
  conda deactivate && popd
  ```

## ~~Build and deploy examples using containers~~ (N/A)

## ~~Build and deploy examples~~ (N/A)

## Collect environment info for the release

- [ ] **1: Install from PyPI**

  ```sh
  # bash/zsh
  _rel_prefix="project-pareto-0.10.0rc0"
  _env_name="${_rel_prefix}-env"
  _conda_file_name="environment-${_rel_prefix}.yml"
  _pip_file_name="requirements-${_rel_prefix}.txt"
  conda create --yes python=3.9 --name "$_env_name" && conda activate "$_env_name"
  which pip | grep "$_env_name"
  pip install "project-pareto==0.10.0rc0"
  ```

- [ ] **2: Save environment info**

  ```sh
  pushd "$(mktemp -d)"
  conda env export --no-builds -n "$_env_name" -f "$_conda_file_name"
  pip freeze > "$_pip_file_name"
  cat "$_conda_file_name" "$_pip_file_name"
  ```

- [ ] **3: Upload as GitHub release assets**

  ```sh
  gh release upload "0.10.0rc0" "$_conda_file_name" "$_pip_file_name" --repo "project-pareto/project-pareto"
  conda deactivate && conda env remove -n "$_env_name" && popd
  ```

- [ ] **4: Check that the assets are available**
  - [ ] <https://github.com/project-pareto/project-pareto/releases/tag/0.10.0rc0>

## Announce the release

- [ ] **1: Internally**
  Summary text (in `markdown`):

  ```markdown
  Release 0.10.0rc0 is up!

  - GitHub: https://github.com/project-pareto/project-pareto/releases/tag/0.10.0rc0
  - PyPI: https://pypi.org/project/project-pareto/0.10.0rc0/
  - ReadTheDocs: https://pareto.readthedocs.org/en/0.10.0rc0
  ```

  ---
  Release 0.10.0rc0 is up!

  - GitHub: https://github.com/project-pareto/project-pareto/releases/tag/0.10.0rc0
  - PyPI: https://pypi.org/project/project-pareto/0.10.0rc0/
  - ReadTheDocs: https://pareto.readthedocs.org/en/0.10.0rc0
  ---
- [ ] **2: Announce the release**
  - [ ] Via an email to the leadership, lab and users list (**TODO**: add template)
