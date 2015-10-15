The current amazon ec2 url we're using is http://ec2-52-89-168-70.us-west-2.compute.amazonaws.com/

### Copying the required files

1. Package the backend and web frontend into a jar with `mvn package`
1. When in the backend directory, run `scp -i ~/group1ec2.pem target/backend-1.0-SNAPSHOT.jar conf.yml ec2-user@ec2-52-89-168-70.us-west-2.compute.amazonaws.com:~`

    (change `~/group1ec2.pem` to wherever the key file is located in your computer)

### Starting/Stopping the server

1. Once uploaded to server, run `ssh -i ~/group1ec2.pem ec2-user@ec2-52-89-168-70.us-west-2.compute.amazonaws.com` to log in to the server.

    (change `~/group1ec2.pem` to wherever the key file is located in your computer)

1. To start the server; run `./start_server.sh` 
1. To stop the server; run `./stop_server.sh`