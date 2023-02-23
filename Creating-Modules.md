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
* out: this object provides several output and logging methods. You can use it to display coloured and/or prefixed output, clear the screen and other things. For more information see "Output" below.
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

Why would you want to use this method?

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

**Note:** The close method will be called only if there was a successful startup and it won't be called if the program terminated because of an exception.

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

# Interface building utilities

## Menu class

This class provides methods to easily create menus. To create a menu you just need to create an instance of this class:

```python3
from src.modules import builder

# ...

my_menu = builder.Menu()

# ...

```
There are three arguments you can set upon instantiating the Menu class:
* `extra_start: str`, defaults to `''` (empty string). Here you can tell the Menu object to display some additional text **before** the options.
* `extra_end: str`, defaults to `''` (empty string). Here you can tell the Menu object to display some additional text **after** the options, but before the prompt prefix (the `-->` arrow indicating that the CLI is waiting for some input).
* `back_option: bool`, defaults to `False`. This will automatically add a 'back' string option (explained below) that will return 'back' if chosen.

### Displaying a menu

To display the menu and prompt the user for a choice, you just need to add the following line to your code:
```python3
choice = my_menu.display()
```

### Adding options

When you first create an instance of the Menu class, it won't include any option (unless you used the back_option), so now we will see how to add options to the menu, and then I will show you an usage example.

There are two types of options: "numbered" options and "string" options. Two things can happen when you call `my_menu.display()` and the user chooses an option:

1. The display method returns the option selected by the user, which may be a string with the number of the option (numbered options) or a string with the name of the option (string options).
2. If you specified a callback method for the selected option, the display method will be in charge of returning the result of the callback (see "Using Callbacks" below).

**String options:** Options of this type will be displayed before the numbered options, and they are selected by using a letter or a word (the option name). To create a string option you have to use the `my_menu.add_string_option` method, which has the following [signature](https://stackoverflow.com/a/72789014):
```python3
def add_string_option(self, name, description, callback=None, *args, **kwargs) -> None:
    """
    These options will be displayed with the following format:
        => '{name}' to {description}.
    """
    # ...
```

**Numbered options:** Options of this type will be selected by using a number (starting at 1). To create a numbered option you have to use the `my_menu.add_numbered_option` method, which has the following signature:
```python3
def add_numbered_option(self, description, callback=None, *args, **kwargs) -> None:
    """
    These options will be displayed with the following format:
    >> [{option_number}] {description}.
    """
    # ...
```

Here you have an example using both options:

```python3
# Create Menu class instance.
my_menu = builder.Menu()

my_menu.add_string_option(name='test',
                          description='test string options')

my_menu.add_numbered_option(description='Test numbered options')

choice = my_menu.display()
print(choice)
```

![1](https://user-images.githubusercontent.com/59543882/221009837-5de8ad2a-e85d-4f78-8669-b7b306eb0f60.png)

### Using Callbacks

If you want to call a function (or method) when the option is selected, you can provide a callable object to the `callback` argument. Any argument you want to pass to the callback object must be provided as `*args` and/or `**kwargs`.

Here you have an example (the `text` argument is a keyword argument):

```python3
def say_hello(*args, **kwargs):
    print('Hello ' + kwargs['text'] + '!')
    return 'Hi!'

# ...

my_menu = builder.Menu()
my_menu.add_string_option(name='test',
                          description='test string options')

my_menu.add_numbered_option(description='Test numbered options', callback=say_hello, text='World')

choice = my_menu.display()
print('The callback returned: ' + choice)
```
This is the result of the previous code:

![2](https://user-images.githubusercontent.com/59543882/221009870-775260ed-cf16-45b7-b999-a4ec073d4742.png)

### The 'back' Option
If you used `my_menu = builder.Menu(back_option=True)`, then this option will be added to the bottom of the menu, and it will just return 'back' when selected. So, if you wanted to create a main menu for your module, you could just do something like this:

```python3
while True:
    choice = my_menu.display()
    if choice == 'back':
        break
    # else ...
```

### Enabling and Disabling Options

You can enable or disable options temporarily.

As you have seen, string and numbered options are displayed with `=>` and `>>` prefixes respectively. When options are disabled, the CLI will display them with the following prefixes: `=X` for string options, and `>X` for numbered options.

**Note:** Options will be enabled by default.

**To enable** an option you can use the `enable_option` method, which has the following signature:
```python3
def enable_option(self, name=None, index=None) -> None:
    """
    Enable a previously disabled menu option.
    Raises: ModuleError if name or index is invalid.
    """
```
If you want to enable a string option, you have to use the name argument, otherwise provide the index (starting at 1) of the numbered option you want to enable.

**To disable** an option you can use the `disable_option` method:
```python3
def disable_option(self, name=None, index=None) -> None:
    """
    Disable menu option, this will cause the option to print a message and prompt for choice again.
    Raises: ModuleError if name or index is invalid.
    """
```
Again, if you want to disable a string option, you have to use the name argument, otherwise provide the index (starting at 1) of the numbered option you want to disable.

### Removing options from the menu

You can use the following methods to remove options:

```python3
def remove_string_option(self, name: str) -> None:
    """
    Remove menu option with the provided name.
    """

def remove_numbered_option(self, index: int) -> None:
    """
    Remove menu option with the provided index (index starts at 1).
    """

def remove_numbered_all(self) -> None:
    """
    Remove all numbered options.
    """

def remove_string_all(self) -> None:
    """
    Remove all string options.
    """
```

**Note:** `remove_numbered_option` will not change the number of the other options.

## Table Class

You can create ASCII tables using the built-in `builder.Table` class, which is simply a wrapper around the [PrettyTable](https://github.com/jazzband/prettytable) package.

Example:

![3](https://user-images.githubusercontent.com/59543882/221009907-a188fc0d-4e21-46f5-8f65-49a75606e151.png)

### Create a Table

To create a table you just need to create an instance of the Table class passing a list of columns:
```python3
from src.modules import builder

my_table = builder.Table(['Column 1', 'Column 2', 'Column3'])
```

### Add Rows

To add a row to your list you have to use the `add_row` method passing a list with all the columns of your row:
```python3
my_table.add_row(['Value 1', 'Value 2', 'Value 3'])
```
You can also add rows upon creating the table, like this:
```python3
my_table = builder.Table(['Column A', 'Column B'], [['Row 1 A', 'Row 1 B'], ['Row 2 A', 'Row 2 B']])
```

**Note:** A row with less fields than columns in the table will be appended with empty spaces to fill the missing columns.

### Display the Table

Just do `print(my_table)`.

### Other Methods

WAC Survey Suite version 1.0 does not have any further Table methods, but remember that the Table class is just a wrapper around the PrettyTable class, so you con use the methods included there.

## Output

At the beginning of this page you saw that your module will have a `self.out` attribute. This attribute object provides the following methods you can use for output purposes:

With prefixes:

* `self.out.l_verbose(message)`: Message will be printed with `[DEBUG]` prefix.
* `self.out.l_info(message)`: Message will be printed with `[INFO]` prefix.
* `self.out.l_warning(message)`: Message will be printed with `[WARNING]` prefix, in yellow.
* `self.out.l_error(message)`: Message will be printed with `[ERROR]` prefix, in red.

Without prefixes:

* `self.out.p_red(message)`: Message will be printed in red.
* `self.out.p_green(message)`: Message will be printed in green.
* `self.out.p_blue(message)`: Message will be printed in blue.
* `self.out.p_yellow(message)`: Message will be printed in yellow.

Other:

`self.out.clear()`: Clear the screen.

## Other Utilities

### query_yes_no

This function will simply ask a yes/no question to the user, and it will return either True (yes) or False (no).

```python3
def query_yes_no(question, default=None) -> bool:
    """
    Ask a yes/no question via input() and return the answer.

    "question" is a string that is presented to the user.
    "default" is the presumed answer if the user just hits <Enter>.
        It must be "yes", "no" or None (meaning
        an answer is required).

    The "answer" return value is True for "yes" or False for "no".
    """
```

```
>>> from src.modules import builder
>>> answer = builder.query_yes_no('Are you sure you want to continue?', default='yes')
# Output: Are you sure you want to continue? [Y/n]
```
