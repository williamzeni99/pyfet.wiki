# Introduction

Installing Pyfet should be very easy for Ubuntu like systems. In detail, pyfet is a python tool that implements [poetry](https://python-poetry.org/docs/) as package manager, it uses the [Italian CIE library](https://github.com/italia/cie-middleware-linux) for signing documents and [libsslkeylog](https://github.com/leo9800/libsslkeylogfile) to store sessionkeys while sniffing traffic during acquisition. In addition, it downloads the emails from google and microsoft domains with their respective api applying OAuth scheme, according to the latest directives. 

# install.sh 
To install pyfet please cd where you want pyfet to be installed (**$HOME** is suggested) and download the repo by doing:

```
git clone https://github.com/williamzeni99/pyfet
```

then do
```
cd pyfet
chmod +x install.sh
./install.sh 
```

At this point the installation will start asking for `sudo` privileges. Please **do not** run `sudo ./install.sh` , the script will run `sudo` when needed.

## Script in the detail  
The script will do the following instruction:
1. It installs the needed dependencies with `sudo apt install`
2. It checks for `pyenv`, if not installed it runs the pyenv installation as described [here](https://github.com/pyenv/pyenv?tab=readme-ov-file#linuxunix)
3. It checks for `poetry`, if not installed it runs the poetry installation as described [here](https://python-poetry.org/docs/)
4. It installs python 3.11 with pyenv if not already present
5. It sets as default behavior for poetry to create virtual enviroments directly in the project folder (look [here](https://python-poetry.org/docs/configuration/#local-configuration))
6. It sets as local version for the poetry project python 3.11
7. It appends to `~.bashrc` the path for the execution (**WARNING:** this means that if you move pyfet in another directory the `pyfet` command will break)
8. It downloads and installs `libiconv.so` from [here](https://www.gnu.org/software/libiconv/)

Note that install.sh is thought for virgin machines, as for acquisition the best practice is to use a clean machine. If you have strange configurations for poetry or pyenv the install.sh will probably fail. Anyway the project is "easy" thanks to poetry, so if you read the install.sh file you should be able to manually install pyfet without any problems. Feel free to open an Issue if necessary. 

## Other shells
Currently, pyfet installation work just for `bash` terminal. If you want `pyfet` to work in other shells as well you probably just need to append the path of the installation in your terminal configuration. For instance, if you want to add pyfet in `zsh` just execute the following code

```
echo "export PATH=\"\$PATH:$install_dir/.venv/bin\"" >> ~/.zshrc
```

where `$install_dir` is your installation directory (where you have place the repo folder)


# Post installation
After the installation `pyfet` should work from your terminal. Most of the commands should work without any further setup steps but for the acquisition it is not the same. The acquisition process can be made with the classical IMAP protocol, but for security reasons most domains block this practice and ask to use their apis. 
To setup `pyfet` to work with google api or microsoft api please read [Setup config.json](https://github.com/williamzeni99/pyfet/wiki/Setup-config.json)

# unistall.sh
You can unistall `pyfet` whenever you want by cd in your `pyfet_dir` and by doing:
```
chmod +x uninstall.sh
./uninstall.sh 
```

The script will ask if you want do uninstall Pyenv (eventually python 3.11) and Poetry and it will remove the venv of `pyfet`. It will not remove the installed packages. So the downloaded repository will remain untouched (also the `config.json` file). 
