# How to use HP Z2 G9 Workstation remotely:
1. Create your user/pass on the workstation.
2. Install SSH Client on your local machine. 
3. Install Tailscale on your local machine.
4. Sign in using the group Gmail id and pass.
5. Connect using the command: 
'''
$ ssh (user)@workstation
'''
6. You are now in the workstations terminal

# How to use HP Z2 G9 Workstation for Jupyterlab/notebook remotely:
1. SSH into the Workstation using the above guide
2. Use **1.** of https://docs.anaconda.com/anaconda/user-guide/tasks/remote-jupyter-notebook/ to run jupyter notebook 
3. Open a new terminal window, without closing the previous one, and proceed to step 2 of above link.
4. This has created a SSH Tunnel to the remote server. Now copy paste the link from step 1 in the browser of the local machine.
5. Another guide for the same: https://towardsdatascience.com/connecting-to-a-jupyter-notebook-on-a-remote-linux-machine-277cef04abb7
