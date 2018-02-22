## DPDK Wiki

#### System requirements on compute node for dpdk

* OS: Ubuntu 16.04.2
* Linux version: 4.4.0-62-generic
* CPU's: 32
* Socket(s): 2
* NUMA node(s): 2
* RAM: 132GB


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
  HUGE_PAGES_DIR: /hugepages
  VROUTER_GATEWAY: 8.0.0.254
  CONTROLLER_NODES: 10.87.65.248
  LOG_LEVEL: SYS_NOTICE
  CLOUD_ORCHESTRATOR: openstack
  AAA_MODE: cloud-admin
  ```
* Then install the vrouter charts

