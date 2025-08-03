# SQL Server

## Install the SQL Server command-line tools


- Update Ubuntu
```sh
sudo apt-get update
```
```sh
sudo apt-get upgrade -y
```
```sh
sudo reboot
```


- Import the public repository GPG keys.
```sh
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | sudo apt-key add -
```


- Register the Microsoft repository.

```sh
wget -qO- https://packages.microsoft.com/config/ubuntu/18.04/prod.list | sudo tee /etc/apt/sources.list.d/msprod.list
```
```sh
wget -qO- https://packages.microsoft.com/config/ubuntu/18.04/mssql-server-2019.list | sudo tee /etc/apt/sources.list.d/msprod.list
```


- Update the sources list and run the installation command with the unixODBC developer package. 

For more information, see

```sh
sudo apt-get update
```
```sh
sudo apt-get install mssql-server
```
```sh
sudo apt-get install mssql-tools unixodbc-dev
```

-After the package installation finishes, run mssql-conf setup and follow the prompts to set the SA password and choose your edition.

```sh
sudo /opt/mssql/bin/mssql-conf setup
```
password : 
암호는 길이가 8자 이상이어야 하며 4가지 문자 집합인 영문 대문자, 영문 소문자, 숫자 및 기호 중 3가지를 포함해야 합니다.
SQLServer!@1234

- Optional: Add `/opt/mssql-tools/bin/` to your PATH environment variable in a bash shell.

To make `sqlcmd/bcp` accessible from the bash shell for login sessions, modify your PATH in the `~/.bash_profile` or `~/.zshrc` file with the following command:

```sh
echo 'export PATH="$PATH:/opt/mssql-tools/bin"' >> ~/.bashrc
source ~/.bashrc
# if your using ZSH Shell use this
# echo 'export PATH="$PATH:/opt/mssql-tools/bin"' >> ~/.zshrc
source ~/.zshrc
```


- Confirm SQL Server is running

```sh
systemctl status mssql-server --no-pager
# Service should be active
```

- Chect the listening port for MSSQL server

```sh
sudo netstat -tnlp | grep sqlservr
```

- Open up the firewall port 1433 to connect remotely
allow ssh and enable  firewall
```sh
sudo ufw allow 23
```
```sh
sudo ufw allow 1433
```
```sh
sudo ufw enable
```




## Using the database locally

### Connect locally


- Run `sqlcmd` with parameters for your SQL Server name (-S), the user name (-U), and the password (-P). In this tutorial, you are connecting locally, so the server name is `localhost`. The user name is SA and the password is the one you provided for the SA account during setup.
- SA stand for System Administrator

> You can omit the password on the command line to be prompted to enter it.

```sh
sqlcmd -S localhost -U SA -P 'SQLServer!@1234'
```


See [SQL_Server_cheat_sheet](https://gist.github.com/alphaolomi/6f8152e4fc5f697326f50feeeff8dc93)