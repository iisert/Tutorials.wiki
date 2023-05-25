# Requirements:

1. MATLAB 2016 ISO file for your platform.
2. network.zip containing ```FIK.txt``` and ```network.lic```
3. Access to intranet, since this is a network installer, it requires connection to Intranet. [Follow this](https://github.com/iisert/Tutorials/wiki/How-to-browse-Intranet-from-home-without-institute-VPN-for-Linux) to establish connection.

# Method:

1. Download the required files from [here](https://drive.google.com/drive/folders/1tWeOPXYyjKKKdNR3AwEOKXaLGrKZbNNi?usp=sharing). User institute ID to access the contents.

2. Mount the ISO.

3. Open a terminal and run
```
sudo /run/media/$USER/MATHWORKS_R2016B/install
```

4. You should see something like this:
![image](https://github.com/iisert/Tutorials/assets/125633071/e6ffc1eb-1704-4896-ba20-3b55ef805b27)

5. Select **Use a *File Installation Key* ** and click on Next>

6. Accept agreement

7. Select **I have file installation key for my license:** and copy-paste the contents of **FIK.txt**

8. Select all the default options and click next untill you are asked **Select which products to install**, you may select all.

9. You will be presented with the following screen:

![image](https://github.com/iisert/Tutorials/assets/125633071/3ce3c537-f4f1-4b71-97cb-5d361f1463aa)

Browse to the **network.lic** file and carry on

10. Select **Create symbolic links to MATLAB** and Next

11. Finish the installation.

12. Start ```sshuttle``` in a new terminal before starting matlab since its a network installation, it needs to be connected to the intranet for license verification. Use
```
sshuttle -r <username>@singh 0/0
```
to use intranet.

13. Open yet another terminal and type
```
matlab
```
to finally run the program.