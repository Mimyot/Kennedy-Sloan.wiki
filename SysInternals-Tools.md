#  **SysInternals Tools**

## PSInfo:

PSInfo PStools download-
https://download.sysinternals.com/files/PSTools.zip

Running psinfo within the directory command prompt shows information that could be useful to a system administrator who needs to deploy new software. This could help them know what type/speed of processor, video drive, etc. that the computer/system already has so that they may use said information to upgrade/fix/deploy new software.

Running the command "pslist>%userprofile%\desktop\processes.txt" within the command prompt creates a file that opens a notepad. It is useful to save the output of this command in a text file. It's a list of everything running on the computer, this file would give you identification and usage information on each of the processes.

## Disk Utility:

DU download- https://docs.microsoft.com/en-us/sysinternals/downloads/du

Putting the following line into the command prompt in the folder with DU, du-c"c:\Program Files\*" , will 