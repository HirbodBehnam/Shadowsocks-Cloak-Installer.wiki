In this tutorial we can test that if the cloak server have problems or it is the shadowsocks server.
1. At first add a new rule to cloak to a random port. For example I pick port 12345. Apply the new rule via script.
2. Copy the config file that script creates for you on your own PC.
3. On your server run `nc -l 12345`. Note that upon running, the program will not print any lines. Keep the SSH window open.
4. On your own PC, run cloak with the config file that you have copied from step 2.
5. If you are using a Unix based OS or if you are using WSL, you can run `nc 127.0.0.1 1080` where the 1080 is the port that the cloak is using. Type anything on your own terminal and hit enter. The same text must pop up on server's terminal. If you are using windows you can use [ncat](https://nmap.org/ncat/)

Continue typing stuff on both terminals to see if the connection is ok or not.