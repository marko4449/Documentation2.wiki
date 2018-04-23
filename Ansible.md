# Ad-Hoc commands

## pinging all hosts

ansible all -m ping 

## sending a file to servers

ansible webserver:database -m copy -a "src=/home/marko/test dest=/tmp/"

## adhoc command for installing dhcp on debian

ansible 10.10.4.110 -b --ask-sudo-pass -m apt -a "name=isc-dhcp-server state=latest"

## getting node information

ansible <hostname> -m setup