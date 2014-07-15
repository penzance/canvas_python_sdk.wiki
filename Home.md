# Welcome to the canvas_python_sdk wiki!

This will serve as a temporary home for sample code and documentation related to the SDK.

## How to install the SDK
```
git clone https://github.com/Harvard-University-iCommons/canvas_python_sdk.git

cd canvas_python_sdk

python setup.py install

```

## Use sphinx to auto generate documentation 

Sphinx was installed along with the SDK. Click here if you need to [reinstall Sphinx](http://sphinx-doc.org/)

```
cd canvas_python_sdk

sphinx-apidoc -F -e -o docs .

cd docs

make html
```