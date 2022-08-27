[documentation (readthedocs.io)](https://psd2pngs.readthedocs.io/).

To build documentation, 

```shell
cd docs
sphinx-apidoc --force --output-dir source/ ../psd2pngs/ --module-first --no-toc
./make.bat html
```
