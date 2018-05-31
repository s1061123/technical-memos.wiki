# How to setup Multus-CNI phase1 demo environment

This document describes how to setup lab environment for [Multus-CNI phase1 demo at k8s Network-SIG meeting](https://www.youtube.com/watch?v=X-ZflPIYEx8).

## Requirement

- CentOS with libvirt/kvm environment (i.e. virsh)

  In this document, VMs (for kube-master and nodes) will be created in this CentOS machine.
- Ansible
- [Kube-ansible](https://github.com/redhat-nfvpe/kube-ansible)

## Procedure

### 1) Get kube-ansible and some preparation

```
$ sudo -i
$ cd <working directory>
$ git clone https://github.com/redhat-nfvpe/kube-ansible.git
$ cd kube-ansible
$ ansible-galaxy install -r requirements.yml
$ cat << EOM >> inventory/virthost.inventory 
vmhost ansible_host=127.0.0.1 ansible_ssh_user=root

[virthost]
vmhost
EOM
```

### 2) Run ansible-playbook to setup virtual machine

```
$ ansible-playbook -i inventory/virthost.inventory \
  -e "network_type=npwg-poc1" playbooks/virthost-setup.yml
```
Once run ansible successfully, `./inventory/vms.local.generated` is created.

### 3) Run ansible-playbook to install kubernetes into it

```
$ ansible-playbook -i inventory/vms.local.generated \
  -e @"./inventory/examples/npwg-demo-1/extra-vars.yml" \
  -e "multus_version=dev/network-plumbing-working-group-crd-change" \
  playbooks/kube-install.yml
```
