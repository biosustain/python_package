# Example Python package

All design principles are explained in the [developing.md](developing.md) file.
The Python package template was created by Jakob Nybo Nissen and Henry Webel.

## How to use

Can be used as GitHub template repository,
see [GitHub documentation](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template).

You will need to find and replace occurences of

- `python_package` -> `your_package_name`
  - also the folder `src/python_package`
- `biosustain` -> `GitHub_user_name` (or `organization`)
  with the name of your package and GitHub user name (or organization).

- look for `First Last` to see where to replace with your name
- choose a license, see [GitHub documentation](https://docs.github.com/en/repositories/creating-and-managing-repositories/licensing-a-repository)
  and [Creative Commons](https://creativecommons.org/chooser/).
  Replace [`LICENSE`](LICENSE) file with the license you choose.
- Update the `CITATION.cff` file with your information.
- once you change the code under `src`, please make sure to update
  - `docs/tutorial/tutorial.ipynb` (add your usage example)
  - `tests/test_mockup.py` (delete file and add your own tests following the
    naming conventions `test_<filename>.py`)

## Development environment

Install package so that new code is picked up in a restared python interpreter:

```
pip install -e ".[dev]"
```

Then you want to run locally the commands which are check in the CI/CD pipeline 
(using GitHub Actions). You can type

```bash
# run unittests
pytest tests
# format code and sort imports
ruff check --select I --fix .
ruff format .
# lint code and check for obvious errors
ruff check src
```

## Basic usage

> works using this template

```python
from python_package import hello_world

print(python_package.__version__)
print(hello_world(4))
```

## Readthedocs

The documentation can be build using readthedocs automatically. A new project needs to
[be registered on
 ReadTheDocs](https://docs.readthedocs.com/platform/stable/intro/add-project.html). You
can see a preview at the Sphinx documentation hosted via GitHub: [Sphinx
documentation](https://python-package-template-biosustain.readthedocs.io/).

On ReadTheDocs, you need to
- make sure to enable build from PRs in the settings (advanded settings)
- checkout configuration file: [`.readthedocs.yaml`](.readthedocs.yaml)
