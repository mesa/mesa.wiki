(IN PROGRESS)

**Presetup**

Make sure you have twine: `pip install twine`.   


**Instance Deploy**

1. Update the version number in [Mesa's __init__.py](https://github.com/projectmesa/mesa/blob/master/mesa/__init__.py).

2. Create a wheel and upload to pypitest.
```
python setup.py bdist_wheel upload -r pypitest
```