# Deploying SRIOV compute using helm charts

### Preparing multinode-inventory.yaml and multinode-vars.yaml

In `multinode-inventory.yaml`, make sure that you have `contrail-vrouter-sriov` group. 

Sample `multinode-inventory.yaml` file. Refer to `${OSH_INFRA_PATH}/tools/gate/devel/sample-contrail-multinode-inventory.yaml` for much more options

```yaml
all:
  children:
    primary:
      hosts:
        node1:
          ansible_port: 22
          ansible_host: 10.10.10.13
          ansible_user: ubuntu
          ansible_ssh_private_key_file: /home/ubuntu/.ssh/insecure.pem
          ansible_ssh_extra_args: -o StrictHostKeyChecking=no
    nodes:
      children:
        openstack-compute:
           children:
             contrail-vrouter-sriov:
               hosts:
                 node7:
                   ansible_port: 22
                   ansible_host: 10.10.10.19
                   ansible_user: ubuntu
                   ansible_ssh_private_key_file: /home/ubuntu/.ssh/insecure.pem
                   ansible_ssh_extra_args: -o StrictHostKeyChecking=no
```

Sample `multinode-vars.yaml`