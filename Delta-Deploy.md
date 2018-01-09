`ostree admin deploy` is implemented in [ot-admin-builtin-deploy.c](https://github.com/stb-tester/ostree/blob/master/src/ostree/ot-admin-builtin-deploy.c).

It does [`ostree_sysroot_deploy_tree`](https://github.com/ostreedev/ostree/blob/d76840d0c1e6e23ab54cee7a5142671e2cc4fae2/src/libostree/ostree-sysroot-deploy.c#L2284-L2298) and then [`ostree_sysroot_simple_write_deployment`](https://github.com/ostreedev/ostree/blob/d76840d0c1e6e23ab54cee7a5142671e2cc4fae2/src/libostree/ostree-sysroot.c#L1479-L1511).  `--retain-rollback` looks interesting.  Perhaps we could add `--overwrite-rollback` instead?

