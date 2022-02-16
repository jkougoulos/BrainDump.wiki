Describe ChangeDefaultUmask here.

/etc/logindefs -> umask 077

/etc/profile.d -> add 600-umask.sh -> #!/bin/sh ; umask 077
