
**To enable kubernetes in docker for windows host:**
* Use the kubectl command
* The windows Kubernetes integration provides the Kubernetes CLI command at 
       C:\>Program Files\Docker\Docker\Resources\bin\kubectl.exe. 
*  This location may not be in your shell’s PATH variable, so you may need to type the full path of the command or add it to the PATH. 
*  Test the command by listing the available nodes:
     kubectl get nodes


**Kubernetes for windows:**
* Command to get kubernetes contexts
     kubectl config get-contexts
* To enable a particular context:
    kubectl config use-context "docker-for-desktop"
* TO enable dashboard:
   kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/master/src/deploy/alternative/kubernetes-dashboard.yaml

**Commands:**
* Create a job              kubectl create –f py.yaml
* check job status          kubectl describe jobs/py

**Link to understand kubernetes Hierarchy:**
https://medium.com/google-cloud/kubernetes-101-pods-nodes-containers-and-clusters-c1509e409e16
