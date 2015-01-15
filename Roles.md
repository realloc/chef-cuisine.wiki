# Run lists

Each node has a run-list. When using Chef-Server, chef-client gets
run-list from server on each run. Chef-cuisine is designed to use
chef-solo for may reasons, so we have to manage run-list in our
repository and get it from resulting tarball from `nodes` directory.

For each node there must be a json file named after node's FQDN.

Example for `nodes/ryoko.tanabata.dev.json`

```json
{
    "run_list": [ "role[tanabata-base]",
                  "role[solo-env-dev]",
                  "role[ryoko_tanabata_dev]"
                ]
}
```

Try not to include in run-list anything but roles. If you want to add
specific recipe it should go to node's personal role. Otherwise it
will create a mess hard to understand and debug by others. We will
describe different role types later.

# Role types

Roles in chef-cuisine are artificially divided into different types.
They are all equal technically, but have logical difference.

![Chef attribute precedence](pic/overview_chef_attributes_precedence.png)
![Chef attribute table](pic/overview_chef_attributes_table.png)

## Basic roles
