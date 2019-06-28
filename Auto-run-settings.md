* Make fiskeCube_sendImageSerial.py executable
* (Ubuntu 18.04) Make a file named something.conf and add it to /etc/init:

`start on runlevel [2345]`

`stop on runlevel [!2345]`

`exec /path/to/fiskeCube_sentImageSerial.py`
