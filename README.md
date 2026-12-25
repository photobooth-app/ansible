# Ansible Installer for the Photobooth-App and Multicam-Nodes

**[Photobooth-App](https://photobooth-app.org/)** - **[Wigglecam-Camera](https://photobooth-app.org/wigglegramcamera/)**

## What is this about?

xxx

## How to use?

Use ansible to automate the installations of the photobooth-app and the wigglecam-nodes.
The playbooks target 64-bit Raspberry Pi OS Trixie and reject other releases before making changes.
The photobooth setup requires the labwc desktop; camera nodes can use Trixie Lite.

You need to use ansible first, check their instructions and test it is available on your host computer.
`ansible --version`

Also, you need the host computer setup to login the nodes/photobooth-devices using passwordless ssh.

You may want to check if all hosts in the inventory are online:

```sh
ansible wigglenode -i inventories/hosts.ini -m ping
ansible photobooth -i inventories/hosts.ini -m ping
```

```sh
ansible-playbook playbooks/install_nodes.yaml -i inventories/hosts.ini
ansible-playbook playbooks/install_photobooth.yaml -i inventories/hosts.ini
ansible-playbook playbooks/install_photobooth.yaml -i inventories/hosts.ini --limit photobooth-wigglecam
```

The versions to install are set in `playbooks/roles/photobooth/defaults/main.yaml` (`photobooth_version`) and
`playbooks/roles/node/defaults/main.yaml` (`node_wigglecam_version`). To install another one once:

```sh
ansible-playbook playbooks/install_photobooth.yaml -i inventories/hosts.ini -e photobooth_version=10.0.0b3
ansible-playbook playbooks/install_photobooth.yaml -i inventories/hosts.ini -e photobooth_version=github
```

## Time of the camera nodes

The camera synchronization needs the clocks of all nodes to agree. The node with `software_sync_role=server` is the time server for
the others, exactly one node needs to have that role. After boot it gets the time from the internet once and waits up to 15 seconds
for it. Without internet the time may be wrong, but it is the same on all nodes.

The nodes find the time server by its inventory name with `.local` appended. Set `node_time_server` if that name is not reachable.
