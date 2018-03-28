## DPDK Wiki

#### System requirements on compute node for dpdk

* OS: Ubuntu 16.04.2
* Linux version: 4.4.0-87-generic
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
* **Note for DPDK Compute**: Tempoary Workaround before start installing the OSH charts, if DPDK compute is used and "/hugepages" is your hugepages directory then use below command to mount.

```bash
(k8s-master)> mkdir /hugepages
(k8s-master)> mount -t hugetlbfs hugetlbfs /hugepages

For DPDK compute please export HUGE_PAGES ENV variable before install "libvirt" charts in next step.

(k8s-master)> export HUGE_PAGES_DIR=“/hugepages”
```

Contrail Helm now supports single parent chart and you can define "contrail_env" in a single file and use single Helm install command for Contrail provisioning. Please create "/tmp/contrail.yaml" with all the "contrail_env" as per your enviroment using following command.
Please note in below example 10.13.82.0/24 is MGMT & K8S clsuter host network and 192.168.1.0/24 is Contrail "Control-Data" network.

For **DPDK Compute** you have to enable following manifest and please check DPDK sample "/tmp/contrail.yaml":

* configmap_vrouter_dpdk: true
* daemonset_dpdk: true

## **Sample config file for Kernel and DPDK Multi-node Setup**

```bash
(k8s-master)> tee /tmp/contrail.yaml << EOF
  global:
    contrail_env:
      LOG_LEVEL: SYS_NOTICE
      CONTROLLER_NODES: 10.13.82.43,10.13.82.44,10.13.82.45
      CONTROL_NODES: 192.168.1.43,192.168.1.44,192.168.1.45
      BGP_PORT: 1179
      CLOUD_ORCHESTRATOR: openstack
      AAA_MODE: cloud-admin
      CONTROL_DATA_NET_LIST: 192.168.1.0/24
      VROUTER_GATEWAY: 192.168.1.1

# section of vrouter template for kernel mode
    contrail_env_vrouter_kernel:
      AGENT_MODE: nic

# section of vrouter template for dpdk mode
    contrail_env_vrouter_dpdk:
      DPDK_MEM_PER_SOCKET: 1024
      PHYSICAL_INTERFACE: bond0.2003
      #PHYSICAL_INTERFACE: bond0
      #PHYSICAL_INTERFACE: p3p1
      CPU_CORE_MASK: "0xff"
      DPDK_UIO_DRIVER: uio_pci_generic
      HUGE_PAGES: 49000
      AGENT_MODE: dpdk
      HUGE_PAGES_DIR: /hugepages

  node:
    host_os: ubuntu

# Chart level variables like manifests, labels which are local to subchart
# Can be updated from the parent chart like below
# Example of overriding values of subchart, where contrail-vrouter is name of the subchart
    contrail-vrouter:
      manifests:
        configmap_vrouter_dpdk: true
        daemonset_dpdk: true
EOF
```

Here is helm install command to deploy Contrail helm chart after setting configuration parameters in "/tmp/contrail.yaml" files.

```bash
(k8s-master)>  cd ${CHD_PATH}
(k8s-master)>  helm install --name contrail ${CHD_PATH}/contrail --namespace=contrail --values=/tmp/contrail.yaml
```
