# Quick Start

The chef-cuisine repository is just a template you are supposed to use
for your Infrastructure project. Our example project has codename
Tanabata so we will rename repo to tanabata-cuisine.

```bash
realloc@yuki:~$ git clone git@github.com:realloc/chef-cuisine.git tanabata-cuisine
realloc@yuki:~$ cd tanabata-cuisine
```
The fresh clone is empty. You have to run `rake` to populate
`cookbooks` directory with Berkshelf and pack a tarball for future use
with chef-solo.

```bash
realloc@yuki:~/tanabata-cuisine$ rake

```

One of the ideas of this project is to have the same code work in
development environment and in production. For local development
Vagrant and VirtualBox are used to create virtual machines. This pair
was chosen because it works on most Linux distributions and MacOS X.

Let's create a sample VM named `ryoko`. The basebox for it was already
created and should be downloaded from teh Interwebs.

```bash
realloc@yuki:~/tanabata-cuisine$ vagrant up ryoko

```
