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

## Download kubctl command and set path 
### mkdir -p /opt/RND/tekton/ && cd /opt/RND/tekton/ && pwd
### curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
<pre>
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   138  100   138    0     0    316      0 --:--:-- --:--:-- --:--:--   317
100 54.6M  100 54.6M    0     0  8214k      0  0:00:06  0:00:06 --:--:-- 10.0M
</pre>

### chmod a+x  /opt/RND/tekton/kubectl &&  ls -lrth /opt/RND/tekton/kubectl && cat ~/.bashrc  | grep -i alias && source  ~/.bashrc && kubectl get nodes
<pre>
-rwxr-xr-x 1 ashish ashish 55M Mar 19 15:48 /opt/RND/tekton/kubectl
# User specific aliases and functions
alias kubectl='/opt/RND/tekton/kubectl'
NAME       STATUS   ROLES           AGE    VERSION
minikube   Ready    control-plane   3h6m   v1.32.0
</pre>

# Preparing the Tekton tolling 
## Download deployment template file ## https://storage.googleapis.com/tekton-releases/pipeline/latest/release.yaml
### wget https://storage.googleapis.com/tekton-releases/pipeline/latest/release.yaml
<pre>
Saving 'release.yaml'
HTTP response 200  [https://storage.googleapis.com/tekton-releases/pipeline/latest/release.yaml]
release.yaml         100% [==================================================================================================================================>]  130.43K    --.-KB/s
                          [Files: 1  Bytes: 130.43K [200.05KB/s] Redirects: 0  Todo: 0  Errors: 0  
</pre>