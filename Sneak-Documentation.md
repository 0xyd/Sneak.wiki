## class Session(TorSessionMixin)
*description*


*params*
**socks_port: <int>**
The port for SOCKS proxy.

**control_port: <int>**
Tor uses the control port to communicate.

**proxy_host: <string>**
The proxy host's ip address. 
The default is localhost because most of people run Tor on their local machines. 
Am I right?

**exit_country_code: <string>**
Decides where the exit nodes should be.

**ssl_version: <string>**
Choose a ssl_version. The default setting is tls_1_2. (TLS 1.3 is still a working draft.)\n
tls_1_2: Set curl to use TLS 1.2 \n
tls_1_1: Set curl to use TLS 1.1 \n
tls_1_0: Set curl to use TLS 1.0 \n
tls_1  : Set curl to use TLS 1.x \n
ssl_1  : Set curl to use SSL 1 (Not Recommend) \n
ssl_2  : Set curl to use SSL 2 (Not Recommend) \n
ssl_3  : Set curl to use SSL 3 (Not Recommend) \n

The list of SSL/TLS which are supported by curl are listed [here](https://curl.haxx.se/libcurl/c/CURLOPT_SSLVERSION.html).

**ssl_verifypeer: <bool>**
Verify all certicicates on the CA chian are recognizable to curl.

**ssl_verifyhost: <bool>**
Verify the certificate's name against host.
If the certificate cannot verify the host's name as it known, connection will fail.
[Reference](https://curl.haxx.se/libcurl/c/CURLOPT_SSL_VERIFYHOST.html)

**tor_path: <string>**
The working directory for the tor process.

**cookie_path: <string>**
The path of cookie file.

**redirect: <bool>**
Allow the redirect or not.

### Functions

#### _init_cUrl()
*description*
Prepare the curl for http operations.
About security settings.

*params*

#### _parse_header(header_line)
