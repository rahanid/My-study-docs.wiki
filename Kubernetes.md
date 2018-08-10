
**To enable kubernetes in docker for windows host:**
* 1. Use the kubectl command
* 1. The windows Kubernetes integration provides the Kubernetes CLI command at 
* 1.      C:\>Program Files\Docker\Docker\Resources\bin\kubectl.exe. 
* 1. This location may not be in your shell’s PATH variable, so you may need to type the full path of the command or add it to the PATH. 
* 1. Test the command by listing the available nodes:
     kubectl get nodes