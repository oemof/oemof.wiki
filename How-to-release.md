### Preparation
* Start a reminder issue some time before the release (e.g. [issue #29](../issues/29))
Leave this issue open until the release is done and close it with a comment to inform the other developers.
* Test the examples and start an issue for non working examples.
* Keep an eye on open issues that are set to your release but seem to be forgotten.
* Make sure you have a pypi account with the rights to update [oemof](https://pypi.python.org/pypi/oemof) or ask somebody to upload the release for you.
* For a first release of a new package, make sure that there is a Zenodo hook before you release such that the new release can trigger a new DOI on Zenodo

### Day of release
* Close "forgotten" issues with a recapitulatory comment or set them to a later release if they are still important.
* Optional: Open a release branch to avoid conflicts with other uses while the release progress.
* Run examples and tests, check that all the checks at github actions pass
* If you have failing test fix them or postpone the release. (Also run "examples/check_examples.py" if present.)
* Check the whatsnew-file and create a new one for the next release in the [whatsnew-folder](../tree/dev/docs/whatsnew).
* Check if the *latest* documentation looks right at [readthedocs](http://oemof.readthedocs.org).
* Change the version number everywhere!!! [TODO] (e.g. from 0.2.1dev to 0.2.1)
* If everything seems to work, merge the release branch into the master branch. (--no-ff)
* Open a working python3 virtual environment.
* Make sure that the release tools are up-to-date: ```pip install --upgrade setuptools wheel twine build```
* Make sure you are on the commit you want to release and create the package: ```python -m build .``` (for packages not updated to the new build scheme, it is still ```python setup.py sdist bdist_wheel```)
* Check the package with twine: ```twine check dist/*```
* If errors occur fix them or postpone the release.
* Set a [release on github](../releases). Select the **master** branch (default: dev)! A label is set automatically.
* Use `git fetch` to see the label in your local master branch.
* Test the upload (optional) 
    - Run Twine to upload all of the archives under dist to TestPyPI (you need to register at TestPyPI first) ```twine upload --repository-url https://test.pypi.org/legacy/ dist/*```
    - Before uploading to PyPI you can now test the uploaded package by installing it from TestPyPI and check if everything works correctly (e.g. run an example): ```pip install --index-url https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple oemof-solph```

* Upload the package as release candidate (rc) to test the correct installation by changing the version number e.g. to v0.0.1rc1 (optional. See e.g. https://the-hitchhikers-guide-to-packaging.readthedocs.io/en/latest/specification.html#pre-releases for hints on how pre-releases can be organized.)
* If everything works as expected you can now upload the package version to PyPI: ```twine upload dist/*```
* Merge the release branch into the dev branch. (--no-ff)
* Remove the obsolete release branch.
* Prepare the dev branch for further development: Adapt the version number at [VERSION](../blob/dev/VERSION) and [__init__py](../blob/dev/oemof/__init__.py) (e.g. from 0.2.1 to 0.2.2dev). Also add a link in the [whatsnew.rst file](../tree/dev/doc/whats_new.rst). Open the file locally or use the *RAW* button to see the links.
* Write a post in the [website's news](https://oemof.org/).
* Close the release issue with informations for the community and relax (e.g. [issue #29](../issues/29), [issue #108](../issues/108)).