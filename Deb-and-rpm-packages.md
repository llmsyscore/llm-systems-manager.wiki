**The package refuses to install, or the install script refuses a machine that has the package.**
Install methods do not mix on one machine. See [Mixing install methods](https://github.com/llmsyscore/llm-systems-manager/blob/main/docs/DEPLOYMENT.md#mixing-install-methods) for how to switch.

**The alarm engine is enabled but does not start after a package install.**
It waits until `[influxdb.tokens]` is filled in. See [Installing from native packages](https://github.com/llmsyscore/llm-systems-manager/blob/main/docs/DEPLOYMENT.md#installing-from-native-packages-deb--rpm).

**llama.cpp settings after a .deb or .rpm agent install.**
The package uses the settings it finds on the machine. If `llama-server` was not running during the install, check the [llama.cpp settings](https://github.com/llmsyscore/llm-systems-manager/blob/main/docs/DEPLOYMENT.md#settings-to-check) afterwards.
