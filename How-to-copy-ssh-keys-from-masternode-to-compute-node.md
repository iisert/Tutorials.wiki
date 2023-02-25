# How to fix the problem if you ever delete your ssh keys by mistake (on hpc):

1. SSH into your master node
  
2. Create new keys using `ssh-keygen`. no passphrase would be better for ease of access
  
3. Copy the public keys to compute nodes using `ssh-copy-id $USER:10.10.10.101` (*$USER* is your username, example *prateek*)
  
4. `10.10.10.101` is the ip address of the first node fetched from the `/etc/hosts/` file from masternode. We don't need to copy to other nodes, as that happens itself.
  
5. Now you will be prompted to enter password for `$USER:10.10.10.101`, that would be simply `"$USERNAME@123"`, for example mitanshu@123 (Your default password)