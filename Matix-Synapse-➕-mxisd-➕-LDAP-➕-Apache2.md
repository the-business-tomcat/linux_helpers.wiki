# Matrix

[https://github.com/matrix-org/synapse/blob/master/INSTALL.md#platform-specific-instructions](https://github.com/matrix-org/synapse/blob/master/INSTALL.md#platform-specific-instructions)  
[https://www.howtoforge.com/tutorial/how-to-install-matrix-synapse-on-ubuntu-1804/](https://www.howtoforge.com/tutorial/how-to-install-matrix-synapse-on-ubuntu-1804/) (Ubuntu)  
[https://www.natrius.eu/dokuwiki/doku.php?id=digital:server:matrixsynapse](https://www.natrius.eu/dokuwiki/doku.php?id=digital:server:matrixsynapse) (Ubuntu)

## Installation on openSUSE

This guide is primarily to use with openSUSE Leap 15.0, Apache 2.4, matrix-synapse build from sources and run as user and mxisd to run as jar file as user.

Use [https://github.com/matrix-org/synapse/blob/master/INSTALL.md#platform-specific-instructions](https://github.com/matrix-org/synapse/blob/master/INSTALL.md#platform-specific-instructions), but also every Python package with `python3-...`

# mxisd

[https://github.com/kamax-matrix/mxisd/blob/master/docs/getting-started.md](https://github.com/kamax-matrix/mxisd/blob/master/docs/getting-started.md)

## Authentication with LDAP

[https://github.com/kamax-matrix/mxisd/blob/master/docs/features/authentication.md](https://github.com/kamax-matrix/mxisd/blob/master/docs/features/authentication.md)

Installation of REST provider needed:
[https://github.com/kamax-matrix/matrix-synapse-rest-password-provider](https://github.com/kamax-matrix/matrix-synapse-rest-password-provider)

## Directory listing with LDAP

[https://github.com/kamax-matrix/mxisd/blob/master/docs/features/directory.md](https://github.com/kamax-matrix/mxisd/blob/master/docs/features/directory.md)

# Configuration files

Not complete, only important or changed parts.

## Apache 2

[https://github.com/the-business-tomcat/linux_helpers/blob/master/matrix.org/vhost-matrix.conf](https://github.com/the-business-tomcat/linux_helpers/blob/master/matrix.org/vhost-matrix.conf)

## mxisd

[https://github.com/the-business-tomcat/linux_helpers/blob/master/matrix.org/mxisd.yaml](https://github.com/the-business-tomcat/linux_helpers/blob/master/matrix.org/mxisd.yaml)

## matrix

[https://github.com/the-business-tomcat/linux_helpers/blob/master/matrix.org/homeserver.yaml](https://github.com/the-business-tomcat/linux_helpers/blob/master/matrix.org/homeserver.yaml)
