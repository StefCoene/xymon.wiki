# Client communication via xymoncgimsg.cgi

## Traditional transport
The traditional transport is done on port 1984 without encryption.

## Http / https transport
An alternative is xymoncgimsg.cgi. This can be hosted on a webserver with http / https and provides a way for clients to communicate with the xymon daemons.

Internally the transport is done on the traditional 1984 port.

The benefit is encryption if you use https. And you can specify a username/password for extra security.

## Apache2 integratie
* Configure xymoncgimsg.cgi as URL `/xymon-msg` so it can be used by the client. Changes to `etc/xymon-apache.conf`:
~~~
ScriptAlias /xymon-msg "/home/staf/xymon-server/server/bin/xymoncgimsg.cgi"
<Location "/home/staf/xymon-server/server/bin/xymoncgimsg.cgi">
   Options ExecCGI
   AuthType Basic
   AuthName "Xymon Monitoring Client"
   AuthUserFile "/home/staf/xymon-server/server/etc/clienthtpasswd"
   Require valid-user
</Location>
~~~
* Add users to `/home/staf/xymon-server/server/etc/clienthtpasswd` with the command `htpasswd`

## Client changes
* Verify the following variables to `etc/xymonclient.cfg`
~~~
XYMONMSGURL="/xymon-msg"
XYMONMSGURLPROTO="https"
XYMONMSGURLPORT="443"
~~~
* Add the credentials added to `clienthtpasswd` also to `etc/curl.cfg` and `etc/wget.cfg`
   * This is default prefilled with `client:client`
* **IF** you have a valid SSL certificate for you xymon server, you can remove `insecure` and `check_certificate=off` 
* Use `xymon-curl.sh` or `xymon-wget.sh` as dropin replacement for the `xymon` binary
   * The script `ext/configure.sh` can be used to automate this. Execute it with the correct environment: `./bin/xymoncmd ./ext/configure.sh`:
     * it will search for curl or wget and test the connection
     * it will rename the `xymon` binary to `xymon.bin`
     * it will symlink `xymon-curl.sh`, `xymon-wget.sh` or `xymon.bin` to `xymon`
