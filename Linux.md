### 1. Add swap file in Linux to increase vMemory   

```
 - sudo -s   
 - dd if=/dev/zero of=/swapfile1 bs=1024 count=524288 //(where 524288 is 512MB*1024)   
 - chown root:root /swapfile1   
 - chmod 0600 /swapfile1   
 - mkswap /swapfile1   
 - swapon /swapfile1   
 - vi /etc/fstab   // append /swapfile1 none swap sw 0 0   
 - free -m         // To check is active    
 - swapon -s       // To check is active   
```   
Then reboot.

Original link: http://www.cyberciti.biz/faq/linux-add-a-swap-file-howto/

### 2. Configure proxy for apt-get

```
 - sudo gedit /etc/bash.bashrc    
    - export HTTP_PROXY=http://username:password@proxyserver.net:port/
    - export FTP_PROXY=http://username:password@proxyserver.net:port/
 - sudo gedit /etc/apt/apt.conf.d/proxy    
    - Acquire::http::Proxy “http*://usuario:password@direccion_del_proxy:puerto”;    
    - Acquire::ftp::Proxy “ftp://usuario:password@direccion_del_proxy:puerto”;    
 - sudo gedit /etc/apt/apt.conf    
    - Acquire::http::proxy “http://usuario:password@direccion_del_proxy:puerto/”;    
    - Acquire::https::proxy “https://usuario:password@direccion_del_proxy:puerto/”;    
    - Acquire::ftp::proxy “ftp://usuario:password@direccion_del_proxy:puerto/”;    
    - Acquire::socks::proxy “socks://usuario:password@direccion_del_proxy:puerto/”;    
```   
Then reboot.

Original link: https://ubuntualways.wordpress.com/2012/12/11/como-usar-apt-get-y-el-resto-de-sistema-por-proxy/