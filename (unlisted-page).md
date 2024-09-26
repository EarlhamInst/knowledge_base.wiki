Notes for pages that need to be fleshed out:

Browser based routes to access EI resources
* ood.hpc.nbi.ac.uk
* nbidropoff
* https://winrds.nbi.ac.uk/RDWeb/webclient/


sudo mount.cifs //nbi-hpc-data/HPC-Home/ /usr/users/ga002/aylingm/hpc-home/ -o domain=nr4,user=$(id -un),uid=$(id -u)
sudo mount.cifs //nbi-hpc-data.ac.uk/HPC-Home/ /usr/users/ga002/aylingm/hpc-home/ -o domain=nr4,user=$(id -un),uid=$(id -u)
sudo mount.cifs //ei-hpc-data.nbi.ac.uk/hpc-home/ /usr/users/ga002/aylingm/hpc-home/ -o domain=nr4,user=$(id -un),uid=$(id -u)
sudo mount.cifs //ei-hpc-data.nbi.ac.uk/projects/ /usr/users/ga002/aylingm/projects/ -o domain=nr4,user=$(id -un),uid=$(id -u)
sudo mount.cifs //ei-hpc-data.nbi.ac.uk/projects-scratch/ scratch/ -o domain=nr4,user=$(id -un),uid=$(id -u)
