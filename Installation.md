# Installing the fastest way

This is the best way to make it working if you don't want to spend too much time with that.

## Windows 

1. Download [the latest compressed version of FortiDebug project](https://github.com/ondrejholecek/fortidebug/archive/master.zip)
2. Extract it to its final location.
3. Navigate to "init" sub-directory and double-click on "setup.bat".
   - Depending on your settings you may need to run this "As Administrator" (to install Python to C:\Python2.7).
   - This will install Python with libraries, and create icons on your desktop.

## Linux

1. Download [the latest compressed version of FortiDebug project](https://github.com/ondrejholecek/fortidebug/archive/master.zip)
2. Extract it to its final location.
3. Use package manager to install Python 2.7 (which most probably is already installed) and the necessary libraries:

   On Debian:
   ```
   apt-get install python2.7 python-paramiko python-requests python-crypto python-pytz
   ```

## MacOS

1. Download [the latest compressed version of FortiDebug project](https://github.com/ondrejholecek/fortidebug/archive/master.zip)
2. Extract it to its final location.
3. Use [Homebrew](https://brew.sh/) to install Python.
4. Then use Pip to install Paramiko and Requests:

   ```
   brew install python
   pip install paramiko requests
   ```


# Manual way of installation 

This is not recommended way for non-experienced users.

## Windows

1. Download and install [Python 2.7 for Windows 64bit installer](https://www.python.org/ftp/python/2.7.15/python-2.7.15.amd64.msi) or [Python 2.7 for Windows 32bit installer](https://www.python.org/ftp/python/2.7.15/python-2.7.15.msi).
2. Use Pip (`c:\python27\scripts\pip.exe` by default) to install all necessary libraries.

## Linux 

```
apt-get install python2.7 python-pip python-dev libssl-dev
pip install paramiko requests python-crypto python-pytz
```

