# Ansible Role - AdguardHome

[![GitHub last commit](https://img.shields.io/github/last-commit/ursinn-ansible/role-adguardhome?logo=github&style=for-the-badge)](https://github.com/ursinn-ansible/role-adguardhome/commits)
[![License](https://img.shields.io/github/license/ursinn-ansible/role-adguardhome?style=for-the-badge)](https://github.com/ursinn-ansible/role-adguardhome/blob/main/LICENSE)

Docker Image: https://hub.docker.com/r/adguardhome/adguardhome

## Options

| Option | Default Value |
| ---- | ---- |
| role_adguardhome_image | docker.io/adguard/adguardhome |
| role_adguardhome_container | adguard |
| role_adguardhome_volume | adguard |
| role_adguardhome_network | app-network |
| role_adguardhome_dir | /opt/app-adguardhome |
| role_adguardhome_force | false |
| role_adguardhome_config_server_name | "{{ inventory_hostname }}" |

## License

This project is under the MIT License. See the [LICENSE](https://github.com/ursinn-ansible/role-adguardhome/blob/main/LICENSE) file for the full license text.
