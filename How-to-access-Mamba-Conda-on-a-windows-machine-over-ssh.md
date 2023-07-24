# The tutorial

1. SSH into the windows machine
2. Verify/find your Anaconda/Mambaforge installation path
3. type in the cmd
```
{Anaconda/Mambaforge installation path}\\Scripts\\activate.bat
```
4. This will activate the conda/mamba base environment in your cmd

# Bonus: Install *nano* the command line editor.

1. Install Chocolatey using Powershell:
```
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```
(See also [chocolatey.org](https://chocolatey.org/install#install-step2) for more info)

2. Run ```choco install -y nano```.
3. Run nano: ```nano```.

OR
1. Type in cmd:
```
winget install GNU.Nano
```
2. Run nano: ```nano```.