"Bitbake" для mtu-03. Branch "**sumo**". Репозиторий "variscite-bsp-platform" создан как форк от [репозитория](https://github.com/varigit/variscite-bsp-platform), который был указан в [инструкции](http://variwiki.com/index.php?title=Yocto_Build_Release&release=RELEASE_SUMO_V1.1_VAR-SOM-MX6) на сайте [SOMa](http://variwiki.com/index.php?title=VAR-SOM-MX6_Yocto&release=RELEASE_SUMO_V1.1_VAR-SOM-MX6) для VAR-SOM-MX6.

Из инструкции, для создания локального "клона" :
> Download the latest revision (recommended)

> `$ repo init -u https://github.com/varigit/variscite-bsp-platform.git -b sumo`

> `$ repo sync -j4`

Собрал SDK(toolchain) 2.5 - скрипт fslc-x11-glibc-x86_64-meta-toolchain-armv7at2hf-neon-toolchain-2.5.sh.