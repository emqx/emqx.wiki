## Overview 

Simple Linux Kernel Tuning for the broker to support one million concurrent connections.


## /etc/sysctl.conf

```
# max file descriptor
fs.file-max = 1000000

# Increase number of incoming connections
net.core.somaxconn = 65536
```

## /etc/security/limits.conf

```
*		 soft	nofile		1000000
*		 hard	nofile		1000000
```

Notice: restart server after the kernel parameters changed.

