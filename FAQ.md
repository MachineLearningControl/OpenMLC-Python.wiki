# FAQ
In this section you will find common questions that comes to one's mind when using MLC. If you think of a good question to be inserted here, please send us a mail to expand the section :)

## Why does MLC take so long to start the first time I execute it?
This is something usual in any Python project. The first time Python execute a piece of code, it tries to generate .pyc and .pyo compiled bytecode files to boost the load performance of the application in further executions. This also will happen with every portion of the program that will be used for the first time.