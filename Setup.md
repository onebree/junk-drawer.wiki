# Setting up a working development environment

- [Git](#git)
- [Ruby](ruby)
- [PostgreSQL](#postgresql)
- [JavaScript runtime](#javascript-runtime)

## Git

```bash
$ sudo apt-get install git
```

## Ruby

The following packages must be installed before installing Ruby, or a version manager.

- `libssl-dev`
- `libreadline-dev`
- `zlib1g-dev`

### Version manager

It's possible that your system already has Ruby on it, but it may not be the version required for this project. Install the version manager chruby, so you can run the version of Ruby necessary for this project.

[chruby](https://github.com/postmodern/chruby) is the most simple Ruby version manager with the fewest moving parts.

See [chruby install and setup](chruby)

### RubyGems

Turn off documentation generation, run the following.

```bash
$ echo "gem: --no-ri --no-rdoc" > ~/.gemrc
```

## PostgreSQL

See: [PostgreSQL development setup](postgres)

## JavaScript runtime

ExecJS lets you run JavaScript code from Ruby. It requires a JS runtime to be present on the system.

To install Node.js for Ubuntu:

```bash
$ sudo apt-get install nodejs
```