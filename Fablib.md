This section describe fablib.

fablib is libraly for fabscript.

## Create helloworld fablit.
```
$ cd fabkit-repo/fablib

# Clone sample fablib, and rename from sample to helloworld, and git init
$ fablib=helloworld
$ git clone https://github.com/fabrickit-fablib/sample.git $fablib; \
cd $fablib; \
sed -i "s/sample/$fablib/g" test-repo/fabscript/test/base.py; \
sed -i "s/sample/$fablib/g" test-repo/nodes/centos7/job.yml; \
sed -i "s/sample/$fablib/g" test-repo/nodes/centos7/job.yml; \
sed -i "s/sample/$fablib/g" tools/fabtest.sh; \
sed -i "s/sample/$fablib/g" README.md; \
sed -i "s/Copyright (c) .*/Copyright (c) `date +%Y` `whoami`/g" LICENSE; \
rm -rf .git; git init
```


## Run sample by test-repo
Follow these steps.
```
$ fab test:l=helloworld,p='bootstrap|setup'
...
Done.
Disconnecting from 192.168.122.101... done.

$ ssh fabric@192.168.122.101
Warning: Permanently added '192.168.122.101' (ECDSA) to the list of known hosts.
fabric@192.168.122.101's password:
Last login: Sat Mar 11 06:21:04 2017 from gateway
[fabric@helloworld-1-hostname ~]$ hostname
helloworld-1-hostname
```

## Test by tox
This library can be tested with tox.
Follow these steps.
```
$ tox
...
...
Done.
Disconnecting from 192.168.122.101... done.
Name          Stmts   Miss  Cover   Missing
-------------------------------------------
__init__.py       7      0   100%
__________ summary ________________________
  py27: commands succeeded
  congratulations :)
```
