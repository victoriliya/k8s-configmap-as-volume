# Using a config map as volumes

* Create your file to be used as volume in this case we used a simple index.html
* Create a config map using the this command 
  `kubectl create configmap blue-web-cm --from-file=<index.html>`
   to View the newly created configmap use this command `kubectl get cm blue-web-cm`
* The file content added to the configmap can be viewed using this command `kubectl describe cm blue-web-cm`
* Create a deployment to mount the volume created from above to be used in nginx container volumes. Use the command bellow
   `kubect apply -f web-blue-with-cm.yaml`
* Expose the deployment `kubectl expose deployment <blue-web> --type=NodePort` because it is running on port 80 we don't need to specify the port.
* To get the list of services on our cluster use this command `minikube service list`
* If the url is not generated usd this command `minikube service <blue-web> --url` a url will be generated that can be view on the browser. 