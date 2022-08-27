[documentation (readthedocs.io)](https://psd2pngs.readthedocs.io/).

To build documentation, 

```shell
cd docs
sphinx-apidoc --force --output-dir source/ ../psd2pngs/ --module-first --no-toc
./make.bat html
```

To upload package to PyPI,

```shell
python setup.py sdist
twine upload dist/*.gz
```

To show licenses,

```shell
pip install -U pip-licenses
pip-licenses --order license --format markdown --output-file PackageLicenses.md -i pyinstaller pyinstaller-hooks-contrib
```