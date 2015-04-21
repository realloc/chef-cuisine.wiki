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
Now test if you really have chef tool.

```bash
realloc@yuki:~$ chef -v
Chef Development Kit Version: 0.3.5
```

## RVM

Despite ChefDK may use it's internal Ruby in your shell, it's more
cosy to have [RVM](http://rvm.io/rvm/install) in case we are operating with few infrastructures.

```bash
realloc@yuki:~$ gpg --keyserver hkp://keys.gnupg.net --recv-keys D39DC0E3
realloc@yuki:~$ curl -sSL https://get.rvm.io | bash -s stable --ruby
realloc@yuki:~$ source /home/realloc/.rvm/scripts/rvm
realloc@yuki:~$ rvm list

rvm rubies

=* ruby-2.2.0 [ x86_64 ]

# => - current
# =* - current && default
#  * - default
```
It works!

## Vagrant

We will need Vagrant to setup local virtual machines to test and
develop infrastructure code. Version >= 1.7.1 is required ecause of
chef-zero support.
Use official [Debian packages](https://www.vagrantup.com/downloads.html).

```bash
realloc@yuki:~$ wget https://dl.bintray.com/mitchellh/vagrant/vagrant_1.7.2_x86_64.deb
realloc@yuki:~$ sudo dpkg -i vagrant_1.7.2_x86_64.debian
realloc@yuki:~$ vagrant --version
Vagrant 1.7.2
```

## Packer

Packer is a tool for building identical machine images for multiple
platforms from a single source configuration. Just
[download package](http://www.packer.io/downloads.html) and extract
binaries somewhere in your $PATH.

```bash
realloc@emiri:~$ packer version
Packer v0.7.5
```

Now we are ready to try using our cuisine repo!
