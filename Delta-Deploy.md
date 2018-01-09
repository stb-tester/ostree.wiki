`ostree admin deploy` is implemented in [ot-admin-builtin-deploy.c](https://github.com/stb-tester/ostree/blob/master/src/ostree/ot-admin-builtin-deploy.c).

It does [`ostree_sysroot_deploy_tree`] and then [`ostree_sysroot_simple_write_deployment`].  `--retain-rollback` looks interesting.  Perhaps we could add `--overwrite-rollback` instead?

