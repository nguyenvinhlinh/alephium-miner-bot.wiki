# How to setup develop environment?
`alephium-miner-bot` is developed on Fedora with ASDF - language version control. I strongly recommend using [ASDF](https://github.com/asdf-vm/asdf) because it can save a tons of time. `alephium-miner-bot` requires the following dependencies:

- Erlang: 22.3
- Elixir: 1.12

# Step 1: Install `ASDF`
The full tutorial can be found [here](http://asdf-vm.com/guide/getting-started.html#_1-install-dependencies). Inside the `alephium-miner-bot`, it's a file named `.tool-version`. This file will be used as a reference for `asdf` choosing version of `erlang` and `elixir`.

# Step 2: Install erlang with `ASDF`
## a. Install erlang dependencies ([reference](https://github.com/asdf-vm/asdf-erlang#before-asdf-install))
 I am using Fedora 34, this is what I execute before erlang installation.
```sh
sudo yum groupinstall -y 'Development Tools' 'C Development Tools and Libraries';
sudo yum install -y autoconf;
sudo yum install -y ncurses-devel;
sudo yum install -y wxGTK3-devel wxBase3;
sudo yum install -y openssl-devel;
sudo yum install -y java-1.8.0-openjdk-devel;
sudo yum install -y libiodbc unixODBC-devel.x86_64 erlang-odbc.x86_64;
sudo yum install -y libxslt fop;
```

For ubuntu, you need to execute this command:
```sh
apt-get -y install build-essential autoconf;
apt-get -y install m4;
apt-get -y install libncurses5-dev;
apt-get -y install libwxgtk3.0-dev libgl1-mesa-dev libglu1-mesa-dev libpng-dev;
apt-get -y install libssh-dev;
apt-get -y install unixodbc-dev;
apt-get install xsltproc fop;
```


## b. Install `ASDF` plugin named `erlang`
Execute the following command
```sh
asdf plugin-add erlang
```

## c. Install `erlang`
Execute the following command
```sh
asdf install erlang 22.3
```

# Step 3: Install elixir with `ASDF`
## a. Install `ASDF` plugin named `elixir`
Execute the following command
```sh
asdf plugin-add elixir
```
## b. Install elixir 
Execute the following command
```sh
asdf install elixir 1.12
```

# Step 4: Test
Go to the `alephium-miner-bot` directory and execute the following command:
```sh
asdf reshim;
asdf current;
```
And it should output something like this, and you are 100% ready to dev or make a release yourself.
```text
$ asdf current
elixir          1.12            /home/nguyenvinhlinh/Projects/alephium_miner_bot/.tool-versions
erlang          22.3            /home/nguyenvinhlinh/Projects/alephium_miner_bot/.tool-versions
```


## References:
- ASDF, asdf-erlang, [https://github.com/asdf-vm/asdf-erlang#before-asdf-install](https://github.com/asdf-vm/asdf-erlang#before-asdf-install)


