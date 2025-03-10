Welcome to the MicroDeployCE wiki!


## **Deploying a Microservices-Based Architecture**

### **🎯 Goal:**

-   Deploy multiple microservices using **IBM Cloud Code Engine**
-   Understand **containerized microservices deployment**
-   Set up an **API Gateway** to route traffic between services

----------

### **🛠️ Step 1: Define Your Microservices**

We'll deploy two microservices:

1.  **User Service** – Manages user accounts
2.  **Order Service** – Handles customer orders

Each microservice will be a **Node.js + Express** API.

----------

### **📝 Step 2: Create the User Service**

1.  **Create a directory for the User Service**
    
  ```sh
    `mkdir user-service && cd user-service` 
   ```
    
2.  **Initialize a Node.js project**
    
 ```sh
    npm init -y
   ``` 
    
3.  **Install Express**
    
 ```sh
   npm install express
 ``` 
4.  **Create `server.js`**
   ```javascript
    `const express = require("express");
    const app = express();
    
    app.get("/users", (req, res) => {
        res.json([{ id: 1, name: "John Doe" }, { id: 2, name: "Jane Doe" }]);
    });
    
    app.listen(8080, () => console.log("User Service running on port 8080"));
  ``` 
    
5.  **Create a Dockerfile**
    
 ```dockerfile
    `FROM node:16
    WORKDIR /app
    COPY package.json ./
    RUN npm install
    COPY . .
    CMD ["node", "server.js"]
  ```
    
6.  **Build and push the container image to IBM Cloud Container Registry (ICR)**
 ```sh
    ibmcloud cr login
    docker build -t us.icr.io/mycodeengine/user-service:latest .
    docker push us.icr.io/mycodeengine/user-service:latest
  ```
    
7.  **Deploy the User Service on Code Engine**
    
    sh
    
    CopyEdit
    
    `ibmcloud ce application create --name user-service --image us.icr.io/mycodeengine/user-service:latest` 
    
8.  **Get the public URL and test the service**
 ```sh
    ibmcloud ce application get --name user-service --output url
  ```
    

----------

### **📝 Step 3: Create the Order Service**

Follow the same steps as above but replace "user-service" with **"order-service"**.

The **Order Service** API (`server.js`):
 ```javascript
const express = require("express");
const app = express();

app.get("/orders", (req, res) => {
    res.json([{ id: 101, item: "Laptop" }, { id: 102, item: "Phone" }]);
});

app.listen(8080, () => console.log("Order Service running on port 8080"));
 ``` 

Once done, build and push the image:
 ```sh
`docker build -t us.icr.io/mycodeengine/order-service:latest .
docker push us.icr.io/mycodeengine/order-service:latest
 ``` 

Deploy on **IBM Code Engine**:
 ```sh
`ibmcloud ce application create --name order-service --image us.icr.io/mycodeengine/order-service:latest
 ```

---------

 We'll use **Kong API Gateway** deployed on **IBM Cloud Kubernetes Service (IKS)** to manage traffic between microservices.

----------

## **🚀 Step 4: Setting Up Kong API Gateway on IBM Cloud Kubernetes Service (IKS)**

### **🎯 Goal:**

-   Deploy **Kong API Gateway** on **IKS**
-   Route requests from a single **public endpoint** to **User Service** and **Order Service**
-   Secure API requests

----------

### **🛠️ Step 1: Set Up IBM Cloud Kubernetes Cluster**

1.  **Create a Kubernetes cluster on IBM Cloud**
    
 ```sh
   ibmcloud ks cluster create classic --name my-iks-cluster
``` 

    
   📌 _Wait for the cluster to be provisioned. You can check its status:_
 ```sh
     `ibmcloud ks cluster ls
   ``` 
    
2.  **Set up your local environment to use IKS**
    
 ```sh
    ibmcloud ks cluster config --cluster my-iks-cluster
    kubectl get nodes
   ``` 
    

----------

### **🛠️ Step 2: Deploy Kong API Gateway**

1.  **Install Helm (if not installed)**
    
  ```sh
    curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
   ``` 
    
2.  **Add the Kong Helm repository**
    
 ```sh
    helm repo add kong https://charts.konghq.com
    helm repo update
   ``` 
    
3.  **Install Kong Gateway on IKS**
    
  ```sh
    helm install kong kong/kong --set ingressController.installCRDs=false --set proxy.type=LoadBalancer
   ``` 
    
4.  **Verify Kong is running**
    
   ```sh
   kubectl get pods -n default
   ```
    
5.  **Get the public IP of Kong Gateway**
    
 ```sh
   kubectl get svc kong-kong-proxy
 ``` 
 
    
   🔹 **Note the EXTERNAL-IP**, this will be used as the API Gateway URL.
    

----------

### **🛠️ Step 3: Configure Routes in Kong API Gateway**

Now, we will configure Kong to route traffic to **User Service** and **Order Service**.

1.  **Add User Service route**
    
 ```sh
    curl -i -X POST http://<KONG_EXTERNAL_IP>:8001/services \
      --data "name=user-service" \
      --data "url=http://<USER_SERVICE_URL>"
   ``` 
    
 ```sh
    curl -i -X POST http://<KONG_EXTERNAL_IP>:8001/services/user-service/routes \
      --data "paths[]=/users"
   ``` 
    
2.  **Add Order Service route**
    
 ```sh
    curl -i -X POST http://<KONG_EXTERNAL_IP>:8001/services \
      --data "name=order-service" \
      --data "url=http://<ORDER_SERVICE_URL>"
  ``` 
    
 ```sh
    curl -i -X POST http://<KONG_EXTERNAL_IP>:8001/services/order-service/routes \
      --data "paths[]=/orders"
   ``` 
    

----------

### **🛠️ Step 4: Test the API Gateway**

1.  **Check if the User Service is accessible via Kong**
    
 ```sh
    curl http://<KONG_EXTERNAL_IP>/users
   ``` 
    
2.  **Check if the Order Service is accessible via Kong**
    
  ```sh
    curl http://<KONG_EXTERNAL_IP>/orders
   ```

---
Great! Now, let's **secure our APIs** by adding **rate limiting** and **authentication** to Kong API Gateway. 🔒

----------

##  Step 5: Securing APIs with Rate Limiting & Authentication

### ** Goal:**

-   **Enable Rate Limiting** to prevent abuse
-   **Implement API Key Authentication** for security

----------

### ** Step 1: Enable Rate Limiting on API Endpoints**

To **prevent excessive requests**, we’ll limit each client to **5 requests per minute**.

-   Access Admin API via  `kubectl port-forward`:
    
```bash
    kubectl port-forward svc/kong-kong-admin 8001:8444
  ```
    
-   Use  `https://`  and  `-k`  (skip SSL verification):
    
```bash
    curl -k https://localhost:8001/services
 ```
 
1.  **Enable Rate Limiting Plugin on User Service**
    
 ```sh
    `curl -i -X POST https://<KONG_EXTERNAL_IP>:8001/services/user-service/plugins \
      --data "name=rate-limiting" \
      --data "config.minute=5" \
      --data "config.policy=local"
   ```
    
2.  **Enable Rate Limiting Plugin on Order Service**
    
 ```sh
    curl -i -X POST https://<KONG_EXTERNAL_IP>:8001/services/order-service/plugins \
      --data "name=rate-limiting" \
      --data "config.minute=5" \
      --data "config.policy=local"
 ```
    
3.  **Test the Rate Limiting**
    
    -   Make **5 requests in a row**:
 ```sh
        for i in {1..5}; do curl -i https://<KONG_EXTERNAL_IP>/users; done
   ``` 
        
   -   Try **one more request** (should be blocked):
        
 ```sh
        curl -i https://<KONG_EXTERNAL_IP>/users
 ``` 
        
   -   The response should be **"429 Too Many Requests"**.

----------

### **🛠️ Step 2: Secure APIs with API Key Authentication**

We’ll now **require API keys** to access services.

1.  **Enable Key Authentication Plugin for User Service**
    
```sh
    curl -k -i -X POST https://<KONG_EXTERNAL_IP>:8001/services/user-service/plugins \
      --data "name=key-auth"
```
    
2.  **Enable Key Authentication Plugin for Order Service**
    
```sh
    `curl -k -i -X POST https://<KONG_EXTERNAL_IP>:8001/services/order-service/plugins \
      --data "name=key-auth"
 ``` 
    
3.  **Create an API Key for a Client**
    
```sh
  curl -k -i -X POST https://<KONG_EXTERNAL_IP>:8001/consumers/ \
      --data "username=myclient"
 ``` 
    
```sh
    curl -i -X POST http://<KONG_EXTERNAL_IP>:8001/consumers/myclient/key-auth
 ``` 
    
   **Save the returned API key.** 🔑
    
4.  **Test API without API Key (Should be blocked)**
    
```sh
 curl -k -i https://<KONG_EXTERNAL_IP>/users
 ``` 
    
   You should get **"401 Unauthorized"**.
    
5.  **Test API with API Key (Should work)**
    
```sh
  curl -k -i -H "apikey: YOUR_GENERATED_API_KEY" http://<KONG_EXTERNAL_IP>/users
```