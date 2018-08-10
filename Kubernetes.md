
**To enable kubernetes in docker for windows host:**
Use the kubectl command
The windows Kubernetes integration provides the Kubernetes CLI command at C:\>Program Files\Docker\Docker\Resources\bin\kubectl.exe. This location may not be in your shell’s PATH variable, so you may need to type the full path of the command or add it to the PATH. For more information about kubectl, see the official kubectl documentation. You can test the command by listing the available nodes:
kubectl get nodes