# Setting up a development environment

- [Git](#git)
- [Ruby](#ruby)
- [PostgreSQL](#postgresql)
- [JavaScript runtime](#javascript-runtime)
- [Environment variables](#environment-variables)

## Git

```bash
$ sudo apt-get install git
```

## Ruby

The following packages must be installed before installing Ruby, or a version manager.

- `libssl-dev`
- `libreadline-dev`
- `zlib1g-dev`

It's possible that your system already has Ruby on it, but it may not be the version required for this project. Install the version manager chruby, so you can run the version of Ruby necessary for this project.

See: [chruby install and setup](chruby)

Now install the Bundler gem for your current Ruby version. This step needs to be repeated with every new Ruby you install.

```bash
$ gem install bundler
```

## PostgreSQL

See: [PostgreSQL development setup](postgresql)

## JavaScript runtime

ExecJS lets you run JavaScript code from Ruby. It requires a JS runtime to be present on the system.

To install Node.js for Ubuntu:

```bash
$ sudo apt-get install nodejs
```

## Environment variables

See: [Setting up env variables](env-variables)