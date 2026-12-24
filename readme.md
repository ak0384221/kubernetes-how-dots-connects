# kube-todo: Learn Kubernetes by Breaking It

Don't just apply the finished YAML. Follow the missions, watch things fail, then fix them.
Each mission goes: **Do → See it break → Why → New topic → Fix**.

**You need:** minikube and kubectl. **The app:** Nginx frontend → backend API → MongoDB.

Run `minikube start`, then work inside an empty folder.

---

## Mission 1: Get something running

**Topics: Namespace, Deployment, Pod**

```bash
kubectl create namespace kube-todo --dry-run=client -o yaml > 00-namespace.yaml
kubectl apply -f 00-namespace.yaml
```
`--dry-run=client -o yaml` writes the YAML without creating anything. `apply -f` creates it.

```bash
kubectl create deployment backend --image=ak0384221/todo-backend:latest --port=5000 -n kube-todo --dry-run=client -o yaml > 02-backend-deployment.yaml
kubectl apply -f 02-backend-deployment.yaml
kubectl get pods -n kube-todo -o wide
```
`-n` picks the namespace. `-o wide` shows each pod's IP. **Write down the backend IP.**

**Think:** can your browser open that IP? Try `http://<BACKEND_POD_IP>:5000`.

## Mission 2: The browser can't get in

**You see:** the page never loads. **Why:** pod IPs exist only inside the cluster.

**Topic: port-forward** (a temporary tunnel)

```bash
kubectl port-forward deploy/backend 5000:5000 -n kube-todo
```
`5000:5000` means your computer's port : the pod's port. Open `http://localhost:5000` (an error page still proves you reached the app). Stop it with Ctrl+C.

## Mission 3: Connect the frontend, and crash it

**Topic: environment variables**

```bash
kubectl create deployment frontend --image=ak0384221/todo-frontend:latest --replicas=2 --port=80 -n kube-todo --dry-run=client -o yaml > 01-frontend-deployment.yaml
kubectl apply -f 01-frontend-deployment.yaml
kubectl set env deploy/frontend BACKEND_URL=http://<BACKEND_POD_IP>:5000 -n kube-todo
kubectl get pods -n kube-todo
```
`set env` adds a variable and replaces the pods.

**You see:** `CrashLoopBackOff`. Find out why:

```bash
kubectl logs deploy/frontend -n kube-todo
```
**The clue:** `invalid port in upstream`. **Why:** Nginx already adds `http://`, so you doubled it.

**Fix:**

```bash
kubectl set env deploy/frontend BACKEND_URL=<BACKEND_POD_IP>:5000 -n kube-todo
kubectl port-forward deploy/frontend 8080:80 -n kube-todo
```
Open `http://localhost:8080`. **Lesson:** the app decides what format a variable needs.

## Mission 4: Add a database by pod IP

```bash
kubectl create deployment mongo --image=mongo:7 --port=27017 -n kube-todo --dry-run=client -o yaml > 03-mongo-deployment.yaml
kubectl apply -f 03-mongo-deployment.yaml
kubectl get pods -n kube-todo -o wide
kubectl set env deploy/backend MONGO_URI=mongodb://<MONGO_POD_IP>:27017/my-todo -n kube-todo
```
`my-todo` is the database name. MongoDB creates it on the first write.

**You see:** the frontend can't reach the backend any more.
**Why:** changing the variable replaced the backend pod, so **its IP changed**.

```bash
kubectl get pods -n kube-todo -o wide
kubectl set env deploy/frontend BACKEND_URL=<NEW_BACKEND_IP>:5000 -n kube-todo
```
Restart the port-forward (the old one died with its pod) and add a todo.

## Mission 5: Break all the addresses

```bash
kubectl rollout restart deploy/mongo -n kube-todo
kubectl get pods -n kube-todo -o wide
kubectl logs deploy/backend -n kube-todo --tail=30
```
`rollout restart` replaces pods. `--tail=30` shows the last 30 log lines.

**You see:** MongoDB has a new IP, but the backend still calls the old one. Adding todos fails.

**Topic: Service** (a stable name that finds pods by their labels)

```bash
kubectl expose deployment mongo --port=27017 -n kube-todo --dry-run=client -o yaml > 04-mongo-servce.yaml
kubectl expose deployment backend --port=5000 -n kube-todo --dry-run=client -o yaml > 05-backend-service.yaml
kubectl apply -f 04-mongo-servce.yaml -f 05-backend-service.yaml
```
`expose` copies the Deployment's labels into the Service. The default type, ClusterIP, is internal only. (`servce` is a typo in the filename that I kept. It still works.)

**A Service only helps if you use its name:**

```bash
kubectl set env deploy/backend MONGO_URI=mongodb://mongo:27017/my-todo -n kube-todo
kubectl set env deploy/frontend BACKEND_URL=backend:5000 -n kube-todo
kubectl get svc,endpointslices -n kube-todo
```
**Test:** restart mongo and backend again. The connections now recover by themselves.

## Mission 6: A proper front door

**Problem:** port-forward dies whenever its pod is replaced.

**Topic: NodePort**

```bash
kubectl expose deployment frontend --port=80 --type=NodePort -n kube-todo
kubectl get svc frontend -n kube-todo
minikube ip
```
Open `http://<MINIKUBE_IP>:<NODEPORT>`. Use the minikube IP, **not** a pod IP.

**Break it:**

```bash
kubectl delete svc frontend -n kube-todo
kubectl expose deployment frontend --port=80 --type=NodePort -n kube-todo --dry-run=client -o yaml > 06-frontend-service.yaml
kubectl apply -f 06-frontend-service.yaml
kubectl get svc frontend -n kube-todo
```
**You see:** most likely a different port, so your old URL is dead.

**Fix:** in `06-frontend-service.yaml`, add `nodePort: 30080` under the port entry, at the same indentation as `targetPort`. Apply it again. Your URL is now `http://<MINIKUBE_IP>:30080`.

## Mission 7: Lose your data

Add a few todos, then:

```bash
kubectl rollout restart deploy/mongo -n kube-todo
```
**You see:** the todos are gone. **Why:** they were stored inside the old pod.

**Topic: PersistentVolumeClaim** (a disk that outlives the pod)

Create `07-mongo-pvc.yaml`:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mongo-data
  namespace: kube-todo
spec:
  accessModes: ["ReadWriteOnce"]
  resources:
    requests:
      storage: 1Gi
```

In `03-mongo-deployment.yaml`, add these lines (keep what's already there, and replace `strategy: {}`):

```yaml
spec:
  strategy:
    type: Recreate              # stop the old pod first
  template:
    spec:
      containers:
        - name: mongo
          volumeMounts:
            - name: data
              mountPath: /data/db
      volumes:                  # "volume" without the s fails
        - name: data
          persistentVolumeClaim:
            claimName: mongo-data
```

```bash
kubectl apply -f 07-mongo-pvc.yaml -f 03-mongo-deployment.yaml
kubectl get pods,pvc -n kube-todo
```
Add a todo, restart mongo again, refresh. **It's still there.** 🎉

---

## Save your work

`set env` changed the cluster, not your files. Add these under each container:

```yaml
# 01-frontend-deployment.yaml
env:
  - name: BACKEND_URL
    value: "backend:5000"
```
```yaml
# 02-backend-deployment.yaml
env:
  - name: MONGO_URI
    value: mongodb://mongo:27017/my-todo
```

Then `kubectl apply -f .` rebuilds the whole project.

## What you learned

```
Browser → NodePort :30080 → frontend pods → backend Service → backend pod → mongo Service → mongo pod → disk
```

| It broke because | What fixed it |
|---|---|
| Browser can't reach pod IPs | port-forward, then NodePort |
| Wrong variable format | Reading the logs |
| Pod IPs change | Service names |
| Node port changes on recreate | Fixed `nodePort` |
| Data lives in the pod | PVC |

**When stuck:** `get pods` → `describe pod` → `logs` → `get svc,endpointslices`.