# Setting up working environments

To start working with cuisine you have to install all required tools.
In this tutorial we use Debian stable (7.8 at the moment) but process
will be almost the same on Ubuntu.

You will need a user with sudo privileges. Please don't use `root` for
everything.

## ChefDK

Download debian package from
[ChefDK site](https://downloads.chef.io/chef-dk/) and install it.

```bash
realloc@yuki:~$ wget https://opscode-omnibus-packages.s3.amazonaws.com/debian/6/x86_64/chefdk_0.3.5-1_amd64.deb
realloc@yuki:~$ sudo dpkg -i chefdk_0.3.5-1_amd64.deb
```

