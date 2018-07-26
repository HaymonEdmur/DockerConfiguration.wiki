---
# Pod 
```
apiVersion: v1
kind: Pod
metadata:
  name: sales-tomcat-pod
  labels:
    Environment: Development
    Application: Sales
    City: Boston
    State: Massachusetts
spec:
  containers:
    - name: tomcat-container
      image: tomcat
      ports:
       - containerPort: 8080
         name: rest1
         protocol: TCP

```
# Service 
```
apiVersion: v1
kind: Service
metadata:
  name: boston-sales
spec:
  ports:
    - port: 8080
      targetPort: 8080
  type: NodePort
  selector:
      Environment: Development
      Application: Sales
      City: Boston
      State: Massachusetts

```