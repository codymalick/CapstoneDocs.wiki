## Build notes
When building use the following command:

    go get -u -v github.com/01org/ciao/...

Handles "No build able go source files" error

## Everything above is wrong.

By following the automated build script, we set the group variables in ``group_vars/all`` and the hosts in the ``hosts`` file.

We had been running from the Ubuntu OS (we, uh, switched from Clear Linux...). This was wrong, we had to run it from the docker container. The docker container was spun up with the following command.

```
docker run --privileged -v /dev/:/dev/ \
             -v /path/to/your/.ssh/:/root/.ssh/ \
             -v $(pwd)/ciao:/root/ciao \
             -it clearlinux/ciao-deploy
```

This is slightly different from the documentation about this. We want to mount the entire `.ssh` folder so the `known_hosts` file gets copied over, not just the private key. This allows the build to be fully automated with no interaction to allow connection to a new host.

## OVS
# General Steps for creating a bridge
- Create an isolated bridge for VM connectivity

    `ovs-vsctl add-br <bridge-name>`

<bridge-name> is only for human consumption. There are no restrictions on the name

- Create a GRE tunnel endpoint on each hypervisor

     `ovs-vsctl add-port <bridge-name> <endpoint-name> -- set interface <endpoint-name> type=internal`

<endpoint-name> is also purely for ease of human use. Once the internal interface is established, assign it with an IP address using 'ifconfig' or 'ip'. Example:

     `ifconfig <endpoint-name> 192.168.200.20 netmask 255.255.255.0`

IP address and netmask should correspond to our environment. One important note: don’t use the same subnet as you’ve assigned to other interfaces on the hypervisor, or else you can’t control that the GRE tunnel will originate (or terminate) on the interface you specify. This is because the Linux routing table on the hypervisor will control how the traffic is routed.

Repeat this process on the necessary nodes.

- Add a GRE interface and establish the GRE tunnel

`ovs-vsctl add-port <bridge-name> <tunnel-name> -- set interface <tunnel-name> type=gre options:remote_ip=<destination-ip>`

References:
- http://blog.scottlowe.org/2013/05/07/using-gre-tunnels-with-open-vswitch/
- http://blog.scottlowe.org/2012/11/07/using-vlans-with-ovs-and-libvirt/

## Ciao logs

Ciao logs to /var/lib/ciao/logs.
