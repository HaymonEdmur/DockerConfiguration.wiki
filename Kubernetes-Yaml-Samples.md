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
      env:
        - name: DEMO_GREETING
          value: "Hello from the environment"
        - name: DEMO_FAREWELL
          value: "Such a sweet sorrow"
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
# rest1 is the name of port in Pod yaml file
      targetPort: rest1
  type: NodePort
  selector:
      Environment: Development
      Application: Sales
      City: Boston
      State: Massachusetts

```