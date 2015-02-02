Welcome to the OpenPaaS wiki!

# Installation
## PaaS node
`# apt-get install lxc lxctl`


`# edit /etc/lxc/default.conf`

    - lxc.network.link = lxcbr0
    + lxc.network.link = br0

`# lxc-checkconfig`

`# lxc-create -n repsitory -t ubuntu`