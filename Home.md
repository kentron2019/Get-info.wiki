![](https://avatars3.githubusercontent.com/u/49557446?s=460&v=4)

**Welcome to the Get-info wiki!**

This script is to obtain a list of interfaces and their IPs (Private and Wan) in detail or abbreviated. It also provides the type of device operating system installed.

This script can be used as a tool to make a query from another python script using popen() method

`# !/usr/bin/python`

`import os, sys`

`data_interfaces = str(os.popen('python3 /home/user/Get_proyect/Get-info.py list').read())`

`print(data_interfaces)`

