First download the source code. Make sure to download it either from the main branch or from the [releases section](https://github.com/Nanush7/WAC-Survey-Suite/releases).

## Requirements

* Python 3.8 or higher.

## UNIX Like Systems (MacOS, Linux)

1. `cd` inside the directory that contains the project files you downloaded (i.e. `~/Downloads/WAC-Survey-Suite/`).
2. (Optional) Create a virtual environment: `python3 -m venv venv`. If you follow this step, you have to source venv every time you want to use the Suite: `source venv/bin/activate`.
3. Install requirements: `pip3 install -r requirements.txt` or `python3 -m pip install -r requirements.txt`.
4. Make sure that the information inside src/metadata/metadata.py is correct.
5. Put the survey CSV files inside the Suite directory.
6. Run the suite: `python3 main.py` or `python3 main.py -f <survey_file>`.

## Windows Systems

**Warning:** This program has not been tested on Windows.

1. Open a cmd window (PowerShell may not work).
2. `cd` inside the folder that contains the project files you downloaded (i.e. `C:\...\Downloads\WAC-Survey-Suite\`).
3. (Optional) Create a virtual environment: `python -m venv venv`. If you follow this step, you have to source venv every time you want to use the Suite: `venv\Scripts\activate.bat`.
4. Install requirements: `pip install -r requirements.txt` or `python -m pip install -r requirements.txt`.
5. Make sure that the information inside src\metadata\metadata.py is correct.
6. Put the survey CSV files inside the Suite directory.
7. Run the suite: `python main.py` or `python main.py -f <survey_file>`.