# Download

[[vsphere_screenshot.ps1|https://raw.githubusercontent.com/ondrejholecek/fortidebug/master/standalone/vsphere_screenshot.ps1]] 

# Summary

Connects to VMware vCenter (or ESXi) and saves the contents of the graphical VM console as PNG file every time it changes. 

It is useful to save the kernel crash dump when the FortiGate's kernel crashes and VM automatically reboots. Such output is not written to virtual serial port, so this seems to be the only way. FortiGate VM dims the screen after few minutes of inactivity, but it is not a problem in this case because it wakes it up when crash dump is generated.

It is PowerShell script that can run on Windows 10, Linux or Mac OSX (provided that PowerShell Core is installed on the later two). 

Required parameters are:
* `--VMhost` Hostname or IP address of VMware vCenter or ESXi host.
* `--VMname` Name of VM to monitor. Can contain `*` as wildcard, however only one VM is allowed to match.
* `--Username` Admin user name on vCenter/ESXi.

Optional parameters are:
* `--Password` Admin user password on vCenter/ESXi. If not specified it will be asked separately.
* `--Directory` Directory where to put the PNG files. By default it is directory `vmware-screenshot` on Desktop (Windows, Mac) or in user's home directory (Linux). It is automatically created if it does not exist.

The created PNG files in the specified directory have the name composed of VM ID (like `vm-1234`), year, month, day (like `20190301` for 1st of March), hour, minute, second, millisecond (like `140046.1234` for 2 PM, 0 minutes, 46 seconds and 1234 milliseconds) when the screenshot was captured. 

## Required libraries

If PowerCLI (VMware utilities library for PowerShell) hasn't been installed previously, following process is necessary to download and install it first:

1. Start `cmd` as Administrator
2. Run `powershell`
3. On PowerShell command line run `Install-Module -Name VMware.PowerCLI -Scope AllUsers`
4. Enter 'A' to accept installation of all packages if/when it asks
5. Wait for the whole installation to finish and PowerShell prompt to appear again
6. Close the `cmd` window. 

## Examples

### Running from command line via explicit call to PowerShell on Windows.  Password is included on the command line.

```
C:\Users\oho\Desktop> powershell -File vsphere_screenshot.ps1 -VMhost vcenter.somewhere.com -Username "administrator@somewhere.com" -VMname "vm001*" -Password "topsecret"
Capturing changes on VM console for machine 'vm001 [somemachine]'
Written by Ondrej Holecek <oholecek@fortinet.com>
2019-03-02 01:13:40 : .
New unique screenshot saved as C:\Users\oho\Desktop\vmware-screenshots\vm-7763-20190302-011340.8010.png
2019-03-02 01:13:41 : .......... .......... .......... .......... .......... ..........
2019-03-02 01:14:41 : ........
New unique screenshot saved as C:\Users\oho\Desktop\vmware-screenshots\vm-7763-20190302-011448.6991.png
2019-03-02 01:14:49 : ......
New unique screenshot saved as C:\Users\oho\Desktop\vmware-screenshots\vm-7763-20190302-011454.7436.png
2019-03-02 01:14:55 : ..
New unique screenshot saved as C:\Users\oho\Desktop\vmware-screenshots\vm-7763-20190302-011456.7813.png
2019-03-02 01:14:57 : ..
New unique screenshot saved as C:\Users\oho\Desktop\vmware-screenshots\vm-7763-20190302-011458.7346.png
2019-03-02 01:14:59 : .
New unique screenshot saved as C:\Users\oho\Desktop\vmware-screenshots\vm-7763-20190302-011459.7266.png
2019-03-02 01:15:00 : ..........
New unique screenshot saved as C:\Users\oho\Desktop\vmware-screenshots\vm-7763-20190302-011509.7283.png
2019-03-02 01:15:10 : .
New unique screenshot saved as C:\Users\oho\Desktop\vmware-screenshots\vm-7763-20190302-011510.7991.png
2019-03-02 01:15:11 : .
New unique screenshot saved as C:\Users\oho\Desktop\vmware-screenshots\vm-7763-20190302-011511.8051.png
2019-03-02 01:15:12 : ....
New unique screenshot saved as C:\Users\oho\Desktop\vmware-screenshots\vm-7763-20190302-011515.8024.png
2019-03-02 01:15:16 : ....
New unique screenshot saved as C:\Users\oho\Desktop\vmware-screenshots\vm-7763-20190302-011520.0217.png
2019-03-02 01:15:20 : .......... .......... ..
```

### Running on Windows by starting the PowerShell script with mouse click. Mandatory parameters are requested inside the program window and password is requested independently via the pop-up window.

```
cmdlet vsphere_screenshot.ps1 at command pipeline position 1
Supply values for the following parameters:
VMhost: vcenter.somewhere.com
Username: administrator@somewhere.com
VMname: vm001*
Capturing changes on VM console for machine 'vm001 [somemachine]'
Written by Ondrej Holecek <oholecek@fortinet.com>
2019-03-02 02:05:22 : .
New unique screenshot saved as C:\Users\oho\Desktop\vmware-screenshots\vm-7763-20190302-020523.1155.png
2019-03-02 02:05:23 : .......... .......... .......... .......... .......... ..........
2019-03-02 02:06:23 : .......... .......... .......... .......... .......... ..........
2019-03-02 02:07:24 : .....
```

### Running on MacOSX or Linux with parameters specified on command line, except the password, which is requested independently by the program.

```$ pwsh -File vsphere_screenshot.ps1  -VMhost vcenter.somewhere.com -User 'administrator@somewhere.com' -VMname 'vm001*'

PowerShell credential request
Please provide admin user and password for vCenter server
Password for user administrator@somewhere.com: **************************

Capturing changes on VM console for machine 'vm001 [somemachine]'
Written by Ondrej Holecek <oholecek@fortinet.com>
2019-03-02 01:05:35 : .
New unique screenshot saved as /Users/oho/Desktop/vmware-screenshots/vm-7763-20190302-010535.8557.png
2019-03-02 01:05:36 : .......... .......... .......... .......... .......... ..........
2019-03-02 01:06:36 : .......... .......... .......... .......... .......... ..........
2019-03-02 01:07:35 : .......... .......... .......... .......... .......... ..........
2019-03-02 01:08:35 : .......... ....
New unique screenshot saved as /Users/oho/Desktop/vmware-screenshots/vm-7763-20190302-010848.0602.png
2019-03-02 01:08:49 : .
New unique screenshot saved as /Users/oho/Desktop/vmware-screenshots/vm-7763-20190302-010849.0291.png
2019-03-02 01:08:50 : .....
New unique screenshot saved as /Users/oho/Desktop/vmware-screenshots/vm-7763-20190302-010854.0511.png
2019-03-02 01:08:55 : ..
New unique screenshot saved as /Users/oho/Desktop/vmware-screenshots/vm-7763-20190302-010855.9856.png
2019-03-02 01:08:56 : ..
New unique screenshot saved as /Users/oho/Desktop/vmware-screenshots/vm-7763-20190302-010857.9777.png
2019-03-02 01:08:58 : .
New unique screenshot saved as /Users/oho/Desktop/vmware-screenshots/vm-7763-20190302-010858.9849.png
2019-03-02 01:09:00 : ..........
New unique screenshot saved as /Users/oho/Desktop/vmware-screenshots/vm-7763-20190302-010908.8616.png
2019-03-02 01:09:09 : .
New unique screenshot saved as /Users/oho/Desktop/vmware-screenshots/vm-7763-20190302-010909.9517.png
2019-03-02 01:09:10 : ..
New unique screenshot saved as /Users/oho/Desktop/vmware-screenshots/vm-7763-20190302-010911.9764.png
2019-03-02 01:09:12 : ...
New unique screenshot saved as /Users/oho/Desktop/vmware-screenshots/vm-7763-20190302-010915.0608.png
2019-03-02 01:09:15 : .....
New unique screenshot saved as /Users/oho/Desktop/vmware-screenshots/vm-7763-20190302-010919.7993.png
2019-03-02 01:09:20 : .......... .......... .......... .......... .......... ..........
2019-03-02 01:10:20 : ......
```

## Details of operation

It does that by downloading the current screenshot every second, comparing to the previous one and keeping it only if those two differ.

That should be good enough, however due to 1 second screenshot interval, it cannot catch all the contents if the console is updating too quickly.


