# Updating PIP Module (Requires PIP Access)
Running the following commands, with a correct setup.py file present will update the module.
```
python setup.py sdist bdist_wheel      
twine upload dist/*     
```