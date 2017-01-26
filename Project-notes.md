# Build notes
When building use the following command:

    go get -u -v github.com/01org/ciao/...

Handles "No build able go source files" error

# Everything above is wrong.

By following the automated build script, we set the group variables in ``group_vars/all`` and the hosts in the ``hosts`` file.

We had been running from the Ubuntu OS (we, uh, switched from Clear Linux...). This was wrong, we had to run it from the docker container. The docker container was spun up with the following command.

```
docker run --privileged -v /dev/:/dev/ \
             -v /path/to/your/.ssh/:/root/.ssh/ \
             -v $(pwd)/ciao:/root/ciao \
             -it clearlinux/ciao-deploy
```

This is slightly different from the documentation about this. We want to mount the entire `.ssh` folder so the `known_hosts` file gets copied over, not just the private key. This allows the build to be fully automated with no interaction to allow connection to a new host.