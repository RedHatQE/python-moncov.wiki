## Coverage with python files over sshfs
The goal is to get coverage stats from bunch of remote nodes while executing application test suite.
Actually, the stats themselves are kept in the common Redis store but the python application modules are a different story  --- one would need to copy all the sources to the node on which the stats are being dumped.
Luckily enough, this isn't necessary anymore since the introduction of the `ned --mountponits` option to `moncov`

### Situation
The product being measured is a back-end/front-end multinode python application

master node
  - runs automation suite
  - runs the Redis store
  - OS Version: Fedora21
  - python version 2.7

service nodes
  - report coverage stats to master node Redis store
  - OS Version: RHEL6
  - python version: 2.6
  - some service modules overlap between front-end and back-end

### Solution
To avoid installing all the app modules on the master node, we'll `sshfs mount` particular nodes to the master to make the app modules available to `moncov` through the `mountpoints` option:

On each node
  - configure `moncov` to report stats to master node Redis store
  - `moncov enable` and restart relevant services

On Master node
Run the automation test suite to exercise the application while the coverage stats are being pumped to master Redis store, then:
  - `sshfs mount backend1.example.com /mnt/backend`
  - `sshfs mount frontend1.example.com /mnt/frontend`
  - `moncov ned --report --mountpoints /mnt/frontend /mnt/backend`

### Notes
`moncov` puts all code stats into the store under the same path from all the nodes:
`/usr/lib/python2.6/site-packages/my_app/hello.py: {lines: [...], arcs: [...]}`
When the `--mountpoints` option is used, all the stat records are linked to all the node mount-points.

If the application has multiple front- and back-end nodes, it should suffice to mount only a single front- and back-end; the application code is assumed to be the same on all nodes of the same type.

There are further options to the `moncov ned` command, all come from Ned Batchelder's awesome [Coverage module](http://nedbatchelder.com/code/coverage/)
Especially, the `--xml` and `--html` options are interesting; with the former one `moncov` generates a Cobertura xml report usable in e.g. Jenkins, while the later causes `moncov` to generate beautiful code-coverage annotations in html.
All credit goes to Ned!

