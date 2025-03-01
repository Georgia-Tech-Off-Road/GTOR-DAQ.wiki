# Potential Future Projects TODO List

## Rewrite data translator code (non live time) .txt to .csv

Current data translation code is found in DataTranslator.cpp and related files in the ProcessingPrograms subfolder. This program is written and C++ and is ~ 15-20 faster than the legacy code written in python. Because of its simplicity the code that translate from .bin to .txt remains in python. This code could potentially be made to be multi threaded for faster performance. A rewrite to Golang is also a possibility. The current C++ is battle tested but does not handle problems gracefully when they happen. For example, if one line in the input .txt does not have the proper number of entries, it throws a very menacing looking std exception.  