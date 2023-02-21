# Mandatory structure of a module

You can do virtually anything inside your module, but you must add the following elements:

```python3
from src.modules import builder


class Name(builder.BaseModule):
    """
    The class name should be the module name.
    """
    def __init__(self, **kwargs):
        name = 'ModuleNameHere'
        description = 'Some relevant description of the module.'
        version = '1.0'  # Note that this is a string.
        authors = 'Author1, Author2, Author3'

        super().__init__(name, description, version, authors, **kwargs)

        # You can add anything else down here.

    def run(self) -> None:
        """
        This method will be called when the module is chosen from the main interface.
        """
        # ...

```

**Don't forget to add `**kwargs` as shown above! kwargs are used internally.**

After running `super().__init__(...)`, the following attributes will be available:
* name: str.
* description: str.
* version: str.
* authors: str.
* file: file object. For example, you can create a pandas data frame from this file: `df = pandas.read_csv(self.file)`.
* out: this object provides several output and logging methods. You can use it to display colored and/or prefixed output, clear the screen and other things. For more information see "Output" below.
* startup_completed: bool. This is mostly used for internal purposes. This attribute indicates if the module was started up successfully (more information below).

# Optional built-in methods

The following methods are not required.

## Startup

```python3
def startup(self) -> bool:
    """
    This method will be called right before running the module for the first time.
    It must return True if the setup was successful, otherwise return False.
    """
    # Some startup task.
    # If startup is successful:
    return True
    # Else:
    return False
```

If this method returns a [falsy](https://developer.mozilla.org/en-US/docs/Glossary/Falsy) value, the `self.run()` method won't be called. If the return value is [truthy](https://developer.mozilla.org/en-US/docs/Glossary/Truthy), the module will be executed and the `self.startup_completed` will be set to `True`, so this method (startup) won't be executed again.

Why would I want to use this method?

When you first open the CLI (`$ python3 main.py`), modules are loaded by instantiating their classes (the `__init__` method of each class is called). On the other hand, the `startup` method of each module is called before running the module for the first time only. This way, if the module is never used in a session, the `startup` method won't be executed at all.

## Close

```python3
def close(self) -> None:
    """
    This method will be called automatically upon exiting the suite
    at the main interface menu.
    """
    # ...
```

This might be useful if you want to do any last thing (i.e. close a file).

## On File Change
```python3
def on_file_change(self, file) -> None:
    """
    This method will be called upon changing the survey CSV file
    from the main CLI interface, and BEFORE changing the `self.file` attribute.
    """
    # ...
```
If you change the survey file using the "c" option in the main interface, the CLI will let every module know that the file changed by calling their respective `on_file_change` method, providing the new file as an argument.

**Warning:** It is not recommended to change the file attribute manually, use the main interface option instead.

**Caveat:** Each time you get the `file` attribute (i.e. `x = self.file`), `self.file.seek(0)` will be called behind the scenes. This is to return the cursor to the beginning of the file. For this reason, you shouldn't use methods like `self.file.readline()`, because it will always read the same line; use `self.file.read()` instead.