# ruby-install

[ruby-install](https://github.com/postmodern/ruby-install) is used to install additional Rubies, and does not need to be updated if newer versions of Ruby are released.

## Requirements

- bash >= 3.x
- wget > 1.12 or curl
- `md5sum`, `md5` or `openssl md5`.
- `tar`
- `bzip2`
- gcc >= 4.2 or clang

## Install

Run the following commands to install ruby-install.

```bash
wget -O ruby-install-0.6.1.tar.gz https://github.com/postmodern/ruby-install/archive/v0.6.1.tar.gz
tar -xzvf ruby-install-0.6.1.tar.gz
cd ruby-install-0.6.1/
sudo make install
```

## Usage

All Rubies will be installed in `/opt/rubies/` for root, and `~/.rubies/` for users.

Install a specific version of Ruby.

```bash
$ ruby-install ruby 2.4.0
```