## Welcome to the nDPI/netfilter wiki!

### Useful links
* [Debian buster 10 docker build container](https://github.com/elico/debian10-dev-ndpi-vel) from @elico
* [Debian stretch 9 docker build container](https://github.com/elico/debian9-dev-ndpi-vel) from @elico
* [Debian jessie 8 docker build container](https://github.com/elico/debian8-dev-ndpi-vel) from @elico
* [Ubuntu Xenail 16.04 docker build container](https://gist.github.com/elico/13b25804aa8d3dc7d8f15e43f6df2448) from @elico
* [OpenSUSE Leap 42.3 docker build container](https://github.com/elico/osuse-ndpi-docker) from @elico
* [Alipne Linux docker build container](https://github.com/elico/alipnelinux-ndpi-docker) from @elico
* [CentOS 7 docker build container](http://gogs.ngtech.co.il/elicro/centos7-dev-ndpi-vel) from @elico
* [CentOS 7 kmod docker build container](http://gogs.ngtech.co.il/elicro/centos7-dev-ndpi-vel-kmod-rpm) from @elico , I have tested the module on a tiny server and it seems to work fine. We need more testers for this.
* [CentOS 7 kmod repository details, it's the same for Squid-Cache Latest Stable](https://wiki.squid-cache.org/KnowledgeBase/CentOS#Squid-3.5) from @elico package name is "kmod-xt_ndpi"
 * [Fedora 26 kmod docker build container](http://gogs.ngtech.co.il/elicro/fedora26-dev-ndpi-vel-kmod) from @elico , I have tested the module on a tiny server and it seems to work fine. We need more testers for this.

### Useful examples
* [Ubuntu 16.04 nDPI bridge setup](https://github.com/vel21ripn/nDPI/issues/26#issuecomment-338062088) from @elico , An example on how to use nDPI on a bridge machine/interface (ie a switch).

### Listing compiled protocols one liner
`iptables -m ndpi --help |tail -n +$(( 1 + $(iptables -m ndpi --help |grep -n "Enabled protocols"|tail -n1|cut -d: -f1) )) |xargs -n1`
