Previous notes here: https://gist.github.com/wmanley/ea88e4ffc67eda8fef9c6ddd9e901276

`ostree admin deploy` is implemented in [ot-admin-builtin-deploy.c](https://github.com/stb-tester/ostree/blob/master/src/ostree/ot-admin-builtin-deploy.c).

It does [`ostree_sysroot_deploy_tree`](https://github.com/ostreedev/ostree/blob/d76840d0c1e6e23ab54cee7a5142671e2cc4fae2/src/libostree/ostree-sysroot-deploy.c#L2284-L2298) and then [`ostree_sysroot_simple_write_deployment`](https://github.com/ostreedev/ostree/blob/d76840d0c1e6e23ab54cee7a5142671e2cc4fae2/src/libostree/ostree-sysroot.c#L1479-L1511).  `--retain-rollback` looks interesting.  Perhaps we could add `--overwrite-rollback` instead?

`ostree_sysroot_deploy_tree` uses `checkout_deployment_tree` to check out the tree onto disk and then `merge_configuration` to do the 3 way merge of `/etc`. `checkout_deployment_tree` uses [`ostree_repo_checkout_at`](https://github.com/ostreedev/ostree/blob/1222c2271b6a552054dcccf51199ed3314f9c66b/src/libostree/ostree-repo-checkout.c#L1132-L1153) to do the actual checkout.

[`checkout_tree_at`](https://github.com/ostreedev/ostree/blob/1222c2271b6a552054dcccf51199ed3314f9c66b/src/libostree/ostree-repo-checkout.c#L747-L772) is the function we want to change.

`checkout_tree_at_recurse` checks out a directory.  It can be modified to take a second checksum - that of the previous directory.  This can be a new overwrite_mode: `OSTREE_REPO_CHECKOUT_OVERWRITE_REPLACE`.

Here's a PR with the ability to update a checkout: https://github.com/ostreedev/ostree/pull/1408 now to make the deploy changes.

Before a deploy ostree admin deploy calls:

    if (!ostree_sysroot_prepare_cleanup (sysroot, cancellable, error))
      return glnx_prefix_error (error, "Performing initial cleanup");

Which in turn calls:

    /* As the bootloader configuration changes, we will have leftover deployments
     * on disk.  This function deletes all deployments which aren't actively
     * referenced.
     */
    static gboolean
    cleanup_old_deployments (OstreeSysroot       *self,
                             GCancellable        *cancellable,
                             GError             **error)

Sounds like we want this function to give us an old deployment to modify rather than deleting it.