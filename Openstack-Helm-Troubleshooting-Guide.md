### Wiki where we maintain issues/solutions related to openstack-helm aio/multinode installation 


1) Q: In Openstack-helm deployment, ceph pods are all functional but mariadb is not coming up? 

     Solution: "helm delete --purge mariadb" does not cleanup all the objects it creates. 
  
     Please do the following: 
```

     a) helm delete --purge mariadb 

     b) kubectl get pvc -n openstack 

     c) kubectl delete pvc <pvc-name> -n openstack. e.g. kubectl delete pvc mysql-data-mariadb-0 -n openstack 
```