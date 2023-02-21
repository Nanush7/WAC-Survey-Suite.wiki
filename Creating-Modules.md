# Creating Modules

## Mandatory structure of a module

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

    def run(self):
        """
        This method will be executed when the module is chosen from the main interface.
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