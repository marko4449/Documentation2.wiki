# Ad-Hoc commands

## pinging all hosts

ansible all -m ping 

## sending a file to servers

ansible webserver:database -m copy -a "src=/home/marko/test dest=/tmp/"