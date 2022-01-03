## Can't view the Pacscript/install anything after installation
Run `sudo chown -R $USER:$USER /tmp/pacstall && sudo chown -R $USER:$USER /var/log/pacstall`

## Can't install an apt package after installing one of the same name from Pacstall
This is because Pacstall will set a pin to not upgrade that package, but if you do wish to install the apt version, remove the Pacstall version, then install the apt one (`pacstall -R $name && sudo apt install $name`)