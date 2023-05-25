# Requirements:
1. Tailscale VPN logged in with group email ID.
2. An account on the already running workstation at transit campus
3. Linux/MacOS
4. Might work in Windows, however its way too complicated and out of the scope of this tutorial

# Method

1. Verify that you are logged into tailscale and can access your account on the lab-workstation. [Follow this](https://github.com/iisert/Tutorials/wiki/How-to-connect-remotely-from-to-Lab-workstation-from-anywhere) to connect.

2. Open a terminal and issue 

```
ssh <username>@singh
```
to verify access

3. Open a new terminal window and install ```sshuttle``` using

```
pip install sshuttle
```

4. Issue command

```
sshuttle -r <username>@singh 0/0
```

and leave the terminal window alone.

5. You will be first asked to enter your local sudo password, and then your ssh password for the lab-workstation. After success, it should display

![image](https://github.com/iisert/Tutorials/assets/125633071/ca36bd67-b13e-450d-b6e1-e791ebdb06ed)


6. This will route all the intranet traffic to you laptop, visit ``` 172.27.1.51 ``` to confirm.

# Windows:

See [this](https://sshuttle.readthedocs.io/en/stable/windows.html)