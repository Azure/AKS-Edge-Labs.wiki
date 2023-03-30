### What makes AKS Edge Essentials unique?

* **Microsoft-managed End-to-end:** AKS Edge Essentials provides an end-to-end Kubernetes orchestration platform on Windows which is supported, patched, and maintained by Microsoft so customers can focus on building business value through modern applications. 

* **Word-Class Servicing:** Bringing cloud native best practices to the edge, AKS Edge Essentials offers kernel to cloud support with a 10-year LTSC on the host and a managed VM running [CBL-Mariner](https://github.com/microsoft/CBL-Mariner) and Kubernetes (K8s or k3s) with modern lifecycle support. The connection to Azure makes the Kernel to cloud support completely under Microsoft as the only supplier. 

* **Unified Cloud-Management:** Arc tools, and other tools like Endpoint Manager come as added management benefits. 

* **Container Support:** Our platform provides full Windows application and Linux + Windows container support. 

* See [aka.ms/AKSEdge](http://aka.ms/AKSEdge) for more details. 

### How does Arc work with AKS Edge Essentials? 

* [Azure Arc](https://learn.microsoft.com/en-us/azure/azure-arc/kubernetes/overview) allows you to attach and configure Kubernetes clusters on Azure, enabling you to monitor the health of your cluster on the portal. See guidance for connecting your AKS Edge Essentials cluster to Arc [here](https://learn.microsoft.com/en-us/azure/aks/hybrid/aks-edge-howto-connect-to-arc). Arc acts as your uniform control plane across all your Kubernetes infrastructure including AKS EE, AKS-HCI, and AKS-Cloud. 

### What is the pricing model for AKS Edge Essentials? 

* See https://aka.ms/aks-edge/pricing
* Only a host license is necessary; the VM license will be taken care of with AKS Edge Essentials. 

### What does AKS Edge Essentials use as a container runtime?  

* AKS Edge Essentials uses [containerd](https://containerd.io/) as a container runtime. 

### Is a container registry needed to start and complete AKS Edge Essentials deployment?

* All of the required containers are already a part of the installer, so access to any container registry is not needed. For custom deployments, pods will need to be downloaded from either a private or public registry depending on the networking scenario. 

### Can containers come from any repo, or do they need to be hosted in AKS? 

* The deployment configuration is provided by the user, and containers can be downloaded from any container registry as long as they are OCI-Compatible. The container image URL is a part of the deployment YAML.