# Development environment setup

To facilitate the setup of a development environment, [Vagrant](https://www.vagrantup.com/) support has been implemented. In particular there 3 shell scripts that helps to setup the dev environment:
* `vagrant/00-install-consul-deps.sh` : this script is automatically executed when the vagrant VM is provisioned. Installs Ruby all the SO dependencies needed to install ruby gems. (Only required to be executed once)
* `vagrant/01-setup-database.sh` : Installs PostgreSQL 9.4 RPM and configure a consul user to access the database. In addition install and compiles the needed user defined functions. (Only required to be executed once)
* `vagrant/02-setup-dev-env.sh` : Install all ruby gems, and instantiates database.yml with the defined used and populates database with seeds. (Only required to be executed once)

# Fork management
* master: branch that can be put into production.
* vanilla-upstream: <https://github.com/consul/consul> master branch used to update the fork.
* development: Current development branch.