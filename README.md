# WIP

Verbose flag (-v) not implemented yet

# Setup

It is recommended to make a new user on the external server with read access for the files you want to transfer, without sudo. 
Make a separate ssh key without a passphrase on your storage server and add the public key to the authorized keys on the external server you want to back up. 

WARNING: DONT change the file ownerships or permissions under /etc or you might break stuff.

It is also recommended to make use of the ~/.ssh/config file to make it easier to use the external argument.
