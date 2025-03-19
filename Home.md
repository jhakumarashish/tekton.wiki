# Step to setup minikube in fedora 41
 
## Steps to download and install minikube command
* wget https://gsdview.appspot.com/minikube/releases/latest/minikube-1.35.0-0.x86_64.rpm -O /tmp/minikube-1.35.0-0.x86_64.rpm
* ls -lrth /tmp/minikube-1.35.0-0.x86_64.rpm
* sudo dnf install /tmp/minikube-1.35.0-0.x86_64.rpm
## Create minikube cluster 
### minikube start
<pre>
😄  minikube v1.35.0 on Fedora 41
✨  Using the qemu2 driver based on existing profile
👍  Starting &quot;minikube&quot; primary control-plane node in &quot;minikube&quot; cluster
🏃  Updating the running qemu2 &quot;minikube&quot; VM ...
❗  Due to DNS issues your cluster may have problems starting and you may not be able to pull images
More details available at: https://minikube.sigs.k8s.io/docs/drivers/qemu/#known-issues
❗  Failing to connect to https://registry.k8s.io/ from inside the minikube VM
💡  To pull new external images, you may need to configure a proxy: https://minikube.sigs.k8s.io/docs/reference/networking/proxy/
</pre>

## check status of minikube cluster 
### minikube version
<pre>
minikube version: v1.35.0
commit: dd5d320e41b5451cdf3c01891bc4e13d189586ed-dirty
</pre>
### minikube status
<pre>
type: Control Plane
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured
</pre>

