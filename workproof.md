

I've chosen the `fastapi` application and quick checked If It works locally; 

went to docker gui, enabled kubernetes, applied and restared;



**to deploy** - to run the containers across multiple nodes; 

Concept | Description |
|---------|-------------|
| **Cluster** | A set of machines (nodes) running kuber |
| **Node** | A single machine (physical or VM) in the cluster |
| **Pod** | smalles deployable unit; wraps one or more containers |
| **Service** |  some endpoint to access pods

# Start

so the configuration goes first (which is logical), pods reference configmaps e.t.c We create `configmap.yaml` which is pretty simple, and then we create `secret.yaml`, which even more primitive because we dont have secrets (some information that we doesn't want to be published);

## deployment

Then we create `deployment.yaml` , which depends on our configuration files:

```
envFrom:
- configMapRef:
    name: fastapi-config
- secretRef:
    name: fastapi-secret
```

then we define how to run the application (step-by-step), what resource limits are, how many identical pods (replicas) we need e.t.c

## service

routing the traffic; Provides stable DNS name and load balances across all matching (by labels) pods. 

***Interesting note**: there is troubles with the load balancer and web-socket (after the handshake it times out), but there are go-arounds*

## kustomization

meta-file that references all others, goes last. Enables `kubectl apply -k` for one-command deploy



Also interesting, that kuber have their own kind of sanitizer, that can fix some of the problems automatically via `kustomize`:

```
# Warning: 'commonLabels' is deprecated. Please use 'labels' instead. Run 'kustomize edit fix' to update your Kustomization automatically.
```

So, I've decided to try it out (used brew to install kustomize first):

![alt text](image-1.png)

and it made a decent fix! Yet, with a slightly bad tabulation (but it's okay, just mentioning =)):

![alt text](image-2.png)

# Getting it up

Now, let's build the container:

![alt text](image.png)

and use our `kubectl apply`:

![alt text](<Screenshot 2025-12-15 at 15.51.10.png>)

Great! Shall we check the status of each part:

![alt text](image-3.png)

looks nice, yet, our app is giving `SIGKILL` :
![alt text](image-4.png)
![alt text](dont_sigkill_use_sigterm.jpg)

which means that I gave too little memory for the workers (I suspected it...). So I gave it a gig! And now it works fine:

![alt text](image-5.png)

We can also see healthchecks `GET` requests.

Okay, now the last step, is to forward the port (i dont want to use load balancer =)).

```
kubectl port-forward svc/fastapi-service 8080:80
```

![alt text](<Screenshot 2025-12-15 at 16.03.56.png>)

also let's do some update in fastapi main, rebuild the image and restart the pods:
![alt text](image-6.png)

now we go to `localhost:8080/docs` to see the swagger:

![alt text](<Screenshot 2025-12-15 at 16.14.00.png>)

=///

And get the nginx! That's because I've forwarded them on the same port; uno momento:
![alt text](image-7.png)

done =)