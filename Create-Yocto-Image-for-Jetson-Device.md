# HOWTO

**! Still a W.I.P. !**

Here are the steps to create the Yocto Image for your jetson device:

1. Pull the repository containing the Yocto Layers:

        $ git clone https://github.com/TommasoLabieni/MMR-Yocto-Image

2. CD to `tegra-mmr-distro` directory and execute:

        $ git submodule update --init
        $ . ./setup-env --machine <your-jetson-device>

   To get a complete list of devices, execute:

        $ . ./setup-env --help

3. After that, create the Image using:

        $ bitbake tegra-mmr-image
