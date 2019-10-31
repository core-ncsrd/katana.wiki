# User Guide
## Requirements 
Install the Slice Manager on any Linux running system with the following software installed:
* docker version >= 18.09.6
* docker-compose version >= 1.17.1
## Install Katana
To install katana download the katana repository and run the `./install.sh`. Note that you need root privileges:
```
git clone https://gitlab.fokus.fraunhofer.de/5genesis/slice-manager.git
cd slice-manager
sudo ./install.sh
```
This will build three docker container images on the system: katana, katana-cli and mongodb. It will also install an application for using the katana CLI tool on the system.
## Start katana
You can run katana with or without the web UI module. To start the katana slice manager without the web UI, run the `./start.sh`. To start both katana and web UI, run the `./start-ui.sh`. Note that you might need root privileges, depending on whether the user can run docker commands or not. This will run the container images that were built during the previous step.
## Use katana
> There are two ways to interact with Katana Slice Manager. Refer to [katana-cli tool](cli.md) and [NBI](nmi.md) pages for documentation.
### Katana Configuration
Before start using katana for the creation of network slices, you have to:
1. Register MANO layer components to the slice manager:
- VIMs
- NFVO
- WIM (Optional)
- EMS (Optional)
> Refer to [SBI Documentation Page](sbi.md) for details
2. Register End-to-End Network Services that are supported by the infrastructure (optional)
> Refer to [Registered End-to-End Services Documentation Page](services.md) for details
### Slice Creation
Create a NST file based on the [Network Slice Template](https://github.com/medianetlab/katana/blob/master/NBI-Templates/slice_template.json) and pass it to the slice manager via the CLI tool or the REST API to start the creation of a slice. Katana returns a slice ID for slice monitoring and management purposes.
## Stop katana
Stop katana but keep the databases records with any associated data: `./stop.sh`
Stop katana and clear any associated data: `./clear.sh`
