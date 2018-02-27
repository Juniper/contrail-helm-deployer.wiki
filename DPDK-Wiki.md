## DPDK Wiki

#### System requirements on compute node for dpdk

* OS: Ubuntu 16.04.2
* Linux version: 4.4.0-62-generic
* CPU's: 32
* Socket(s): 2
* NUMA node(s): 2
* RAM: 132GB
* 10GB physical NIC


#### Instructions to bring up vrouter dpdk

* Label your node as "opencontrail.org/vrouter-dpdk=enabled"
  ```bash
  kubectl label node <node-name> opencontrail.org/vrouter-dpdk=enabled
  ```
* In contrail-vrouter/values.yaml file set .Values.manifests.daemonset_dpdk to `true`
  ```yaml
  manifests:
    daemonset_dpdk: true
  ```

* Set the environment variable needed for dpdk container in contrail-vrouter/values.yaml
  ```yaml
  PHYSICAL_INTERFACE: p1p2
  CPU_CORE_MASK: "0xf"
  DPDK_UIO_DRIVER: uio_pci_generic
  HUGE_PAGES: 32000
  AGENT_MODE: dpdk
  HUGE_PAGES_DIR: /dev/hugepages
  VROUTER_GATEWAY: 8.0.0.254
  CONTROLLER_NODES: 10.87.65.248
  LOG_LEVEL: SYS_NOTICE
  CLOUD_ORCHESTRATOR: openstack
  AAA_MODE: cloud-admin
  ```
Note: Check hugepages mount with following command and use that in "values.yaml", in below example it is "/dev/hugepages"
```
# mount | grep huge
cgroup on /sys/fs/cgroup/hugetlb type cgroup (rw,nosuid,nodev,noexec,relatime,hugetlb)
hugetlbfs on /dev/hugepages type hugetlbfs (rw,relatime)
```
* Then install the vrouter charts

#### Re-Deploying vrouter charts for dpdk
* unbind interface from dpdk driver
  ```bash
  export PHYSICAL_INTERFACE=p6p1
  PCI_ADDRESS=$(ethtool -i ${PHYSICAL_INTERFACE} | grep bus-info | awk '{ print $2 }')
  docker run  --entrypoint /opt/contrail/bin/dpdk_nic_bind.py -v /lib/modules:/lib/modules/ \
  -t opencontrail/contrail-agent-vrouter-dpdk:5.0.0-20180220070035-centos7-newton \
  --force --bind=ixgbe $PCI_ADDRESS
  ```
* Bring up the interface
  ```bash
  ifup p6p1
  ifdown p6p1
  ```

## Additional Notes:

### vRouter Kernel env variables

  ```yaml
  contrail_env:
  ANALYTICS_NODES: 172.17.0.1
  CONTROLLER_NODES: 172.17.0.1
  LOG_LEVEL: SYS_NOTICE
  AGENT_MODE: nic
  CLOUD_ORCHESTRATOR: openstack
  AAA_MODE: cloud-admin
  ```

### vRouter DPDK env variables


  ```yaml
contrail_env:
ANALYTICS_NODES: 172.17.0.1
CONTROLLER_NODES: 172.17.0.1
LOG_LEVEL: SYS_NOTICE
CLOUD_ORCHESTRATOR: openstack
AAA_MODE: cloud-admin
CPU_CORE_MASK: “0xf”
DPDK_UIO_DRIVER: uio_pci_generic
HUGE_PAGES: 32000
AGENT_MODE: dpdk
HUGE_PAGES_DIR: /hugepages
  ```

* Note: After installing nova charts for Kernel vRouter, below command needs to be executed, for the VM set  conf.nova.libvirt.virt_type-qemu and for BMS set conf.nova.libvirt.virt_type=kvm
  ```bash
  helm upgrade nova nova --set images.tags.compute=docker.io/kolla/ubuntu-source-nova-compute:3.0.3 -f tools/overrides/mvp/nova-opencontrail.yaml --set conf.nova.libvirt.virt_type=qemu
  ```