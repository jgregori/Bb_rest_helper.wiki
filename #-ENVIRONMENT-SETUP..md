Once you have the right credentials in place and your application is registered (if needed). You need to set up your environment:

**OPTIONAL: Create a python3 virtual environment.** A virtual environment will provide you with a separate and clean instalation of Python just for the project you are working on, this is really helpful to avoid issues with libraries and dependencies across projects. You can create a virtual environment by installing the virtualenv python library:


```shell
python3 -m pip3 install --user virtualenv
```

Then you create a virtual environment by navigating to the desired folder for your application and using the command:

```shell
python3 -m venv env
```

You can activate this virtual environment by using the command:

```shell
source env/bin/activate
```

You may need to update you pip install as the virtualenv usaully is set to default:

```shell
pip3 install --upgrade pip
```

Ensure that you install all the requirements:

```shell
pip3 install -r ./requirements.txt
```

You may recieve conflit errors when if you already have some dependencies installed:

```shell

ERROR: Cannot install -r ./requirements.txt (line 9) and cryptography==3.3.2 because these package versions have conflicting dependencies.

The conflict is caused by:
The user requested cryptography==3.3.2
jwt 1.0.0 depends on cryptography<3.* and >=2.2.2

```

To fix this you could try to:

1. loosen the range of package versions you've specified
2. remove package versions to allow pip attempt to solve the dependency conflict

```python
# from
cryptography=3.3.32

#to
cryptography

```

*Note* that the `=3.3.2` was removed from the line in the `requirements.txt` file.

Once you are done working on your project, you can just deactivate the virtual environment by using:

```shell
deactivate
```

**Install the Bb_rest_helper package from PYPI (using PIP).** To do this, simply use the PIP command or PIP3, depending on how your python  was installed.

```shell
pip3 install Bb-rest-helper
```

*Note*: For convenience, this was already added to the requirements.txt file.

&nbsp;
