Welcome to the OpenPaaS wiki!

# Installation
## PaaS node
`# apt-get install lxc lxctl`


`# edit /etc/lxc/default.conf`

    - lxc.network.link = lxcbr0
    + lxc.network.link = br0

`# lxc-checkconfig`

`# lxc-create -n repository -t ubuntu`

`# lxc-ls --fancy`

    NAME       STATE    IPV4  IPV6  AUTOSTART  
    -----------------------------------------
    repository STOPPED  -     -     NO       

`# lxc-start -n repository -d`

`# lxc-console -n repository`


`$ passwd`

`# edit /etc/ssh/sshd_config`

`# service ssh restart`

`# edit /etc/network/interfaces`



## Repository

`# apt-get install git gitolite`