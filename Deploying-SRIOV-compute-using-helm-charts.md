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

Sample `multinode-vars.yaml`. Refer to `${OSH_INFRA_PATH}/tools/gate/devel/sample-contrail-multinode-inventory.yaml` for much more options

```yaml
version:
 kubernetes: v1.9.3
 helm: v2.7.2
 cni: v0.6.0

docker:
 insecure_registries:
   - "10.84.5.81:5000"
nodes:
  labels:
    primary:
    - name: openstack-helm-node-class
      value: primary
    - name: openstack-control-plane
      value: enabled
    - name: ceph-mon
      value: enabled
    - name: ceph-osd
      value: enabled
    - name: ceph-mds
      value: enabled
    - name: ceph-rgw
      value: enabled
    - name: ceph-mgr
      value: enabled
    - name: opencontrail.org/controller
      value: enabled
    all:
    - name: openstack-helm-node-class
      value: general
    openstack-compute:
    - name: openstack-compute-node
      value: enabled
    contrial-vrouter-kernel:
    - name: opencontrail.org/vrouter-kernel
      value: enabled
    contrail-vrouter-dpdk:
    - name: opencontrail.org/vrouter-dpdk
      value: enabled
    contrail-vrouter-sriov:
    - name: vrouter-sriov
      value: enabled
```

### Deploy kubernetes