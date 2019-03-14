Suppose your directory is look like this:
```
ubuntu@ip-172-31-11-45:~/pchain/prepare$ ls
nodekey              priv_validator.json
```
And you need to transfer these two files to your server, which we suppose the ip is 111.111.111.111 and the user name is ubuntu.
If you can connect to your server with password, please run
```
rcp nodekey ubuntu@111.111.111.111:~/
rcp priv_validator.json ubuntu@111.111.111.111:~/
```
Otherwise if you can connect to your server only with private key file such as aws's pem files, please run
```
rcp -i yourpemfile nodekey ubuntu@111.111.111.111:~/
rcp -i yourpemfile priv_validator.json ubuntu@111.111.111.111:~/
```
Now these two files are on your sever's home directory. Please connect to your server and follow the steps below:
```
mkdir -p ~/pchain/prepare
cp ~/nodekey ~/pchain/prepare
cp ~/priv_validator.json ~/pchain/prepare 
```