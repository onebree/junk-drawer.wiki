# chruby

[chruby](https://github.com/postmodern/chruby) is the most simple Ruby version manager with the fewest moving parts.

## Requirements

- bash >= 3.x

## Install

Run the following commands:

```bash
wget -O chruby-0.3.9.tar.gz https://github.com/postmodern/chruby/archive/v0.3.9.tar.gz
tar -xzvf chruby-0.3.9.tar.gz
cd chruby-0.3.9/
sudo make install
```

Add the following to your `~/.bashrc`:

```bash
source /usr/local/share/chruby/chruby.sh
```

Now, enable auto-switching, so the Ruby specified in `.ruby-version` is automatically loaded.

Load `auto.sh` in `~/.bashrc`:

```bash
source /usr/local/share/chruby/chruby.sh
source /usr/local/share/chruby/auto.sh
```

## Installing Rubies

Please see [ruby-install usage](ruby-install#usage) for instructions.

After that, select the Ruby you wish to use in the current directory:

```bash
$ chruby ruby-2.4.0
 * ruby-2.4.0
```