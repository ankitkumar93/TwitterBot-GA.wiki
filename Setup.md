# Language
The only language we would be using throughout the project is python. We would be using python 2.7 only (no python 3).

# Installing
We need python 2.7 and pip.
For OSX: (You need Homebrew)
```
brew install python
python get-pip.py
```

For Ubuntu:
```
sudo apt-get install python
python get-pip.py
```

For Windows:
Use the python installer to install python 2.7. Then to install pip open command line and run:
```
python get-pip.py
```
# Structure
Each component must have it's own class. In python creating classes can be done as below:
```
class Demo:
    def __init__(self):
        '''
        Constructor: Init
        self: The class's instance
        '''
    def custommethod(self):
        # A custom method for the class
```

One python file must only contain one class. There can be *classless* files, but all functionality must be wrapped in classes, as much as possible.