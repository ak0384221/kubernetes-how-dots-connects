# kube-todo: Learn Kubernetes by Breaking It

# Part 1: From first pod to a saved disk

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

| Part | What it does |
|---|---|
| `create namespace kube-todo` | Make a separate space for the project |
| `> file.yaml` | Save the output into a file |
`--dry-run=client -o yaml` writes the YAML without creating anything. `apply -f` creates it.

```bash
kubectl create deployment backend --image=ak0384221/todo-backend:latest --port=5000 -n kube-todo --dry-run=client -o yaml > 02-backend-deployment.yaml
kubectl apply -f 02-backend-deployment.yaml
kubectl get pods -n kube-todo -o wide
```

| Part | What it does |
|---|---|
| `create deployment backend` | Describe a Deployment that keeps backend pods running |
| `--image=...` | Which container image to run |
| `--port=5000` | The port the app listens on |
| `get pods` | List pods |
`-n` picks the namespace. `-o wide` shows each pod's IP. **Write down the backend IP.**

**Think:** can your browser open that IP? Try `http://<BACKEND_POD_IP>:5000`.

## Mission 2: The browser can't get in

**You see:** the page never loads. **Why:** pod IPs exist only inside the cluster.

**Topic: port-forward** (a temporary tunnel)

```bash
kubectl port-forward deploy/backend 5000:5000 -n kube-todo
```

| Part | What it does |
|---|---|
| `port-forward deploy/backend` | Tunnel from your computer to one pod of this Deployment |
`5000:5000` means your computer's port : the pod's port. Open `http://localhost:5000` (an error page still proves you reached the app). Stop it with Ctrl+C.

## Mission 3: Connect the frontend, and crash it

**Topic: environment variables**

```bash
kubectl create deployment frontend --image=ak0384221/todo-frontend:latest --replicas=2 --port=80 -n kube-todo --dry-run=client -o yaml > 01-frontend-deployment.yaml
kubectl apply -f 01-frontend-deployment.yaml
kubectl set env deploy/frontend BACKEND_URL=http://<BACKEND_POD_IP>:5000 -n kube-todo
kubectl get pods -n kube-todo
```

| Part | What it does |
|---|---|
| `--replicas=2` | Run 2 frontend pods |
| `set env deploy/frontend` | Set a variable on the frontend |
`set env` adds a variable and replaces the pods.

**You see:** `CrashLoopBackOff`. Find out why:

```bash
kubectl logs deploy/frontend -n kube-todo
```

| Part | What it does |
|---|---|
| `logs deploy/frontend` | Show what one frontend pod printed |
**The clue:** `invalid port in upstream`. **Why:** Nginx already adds `http://`, so you doubled it.

**Fix:**

```bash
kubectl set env deploy/frontend BACKEND_URL=<BACKEND_POD_IP>:5000 -n kube-todo
kubectl port-forward deploy/frontend 8080:80 -n kube-todo
```

| Part | What it does |
|---|---|
| `8080:80` | Your computer's port 8080 to the pod's port 80 |
Open `http://localhost:8080`. **Lesson:** the app decides what format a variable needs.

## Mission 4: Add a database by pod IP

```bash
kubectl create deployment mongo --image=mongo:7 --port=27017 -n kube-todo --dry-run=client -o yaml > 03-mongo-deployment.yaml
kubectl apply -f 03-mongo-deployment.yaml
kubectl get pods -n kube-todo -o wide
kubectl set env deploy/backend MONGO_URI=mongodb://<MONGO_POD_IP>:27017/my-todo -n kube-todo
```

| Part | What it does |
|---|---|
| `create deployment mongo` | Describe the database Deployment |
| `MONGO_URI=...` | Where the backend finds MongoDB |
`my-todo` is the database name. MongoDB creates it on the first write.

**You see:** the frontend can't reach the backend any more.
**Why:** changing the variable replaced the backend pod, so **its IP changed**.

```bash
kubectl get pods -n kube-todo -o wide
kubectl set env deploy/frontend BACKEND_URL=<NEW_BACKEND_IP>:5000 -n kube-todo
```

| Part | What it does |
|---|---|
| `get pods -o wide` | Find the backend's new IP |
| `BACKEND_URL=...` | Where the frontend finds the backend |
Restart the port-forward (the old one died with its pod) and add a todo.

## Mission 5: Break all the addresses

```bash
kubectl rollout restart deploy/mongo -n kube-todo
kubectl get pods -n kube-todo -o wide
kubectl logs deploy/backend -n kube-todo --tail=30
```

| Part | What it does |
|---|---|
| `rollout restart deploy/mongo` | Replace the MongoDB pod with a new one |
`rollout restart` replaces pods. `--tail=30` shows the last 30 log lines.

**You see:** MongoDB has a new IP, but the backend still calls the old one. Adding todos fails.

**Topic: Service** (a stable name that finds pods by their labels)

```bash
kubectl expose deployment mongo --port=27017 -n kube-todo --dry-run=client -o yaml > 04-mongo-servce.yaml
kubectl expose deployment backend --port=5000 -n kube-todo --dry-run=client -o yaml > 05-backend-service.yaml
kubectl apply -f 04-mongo-servce.yaml -f 05-backend-service.yaml
```

| Part | What it does |
|---|---|
| `expose deployment mongo` | Make a Service for this Deployment's pods |
| `apply -f a -f b` | Apply several files at once |
`expose` copies the Deployment's labels into the Service. The default type, ClusterIP, is internal only. (`servce` is a typo in the filename that I kept. It still works.)

**A Service only helps if you use its name:**

```bash
kubectl set env deploy/backend MONGO_URI=mongodb://mongo:27017/my-todo -n kube-todo
kubectl set env deploy/frontend BACKEND_URL=backend:5000 -n kube-todo
kubectl get svc,endpointslices -n kube-todo
```

| Part | What it does |
|---|---|
| `get svc,endpointslices` | List Services and the pod IPs behind them |
**Test:** restart mongo and backend again. The connections now recover by themselves.

## Mission 6: A proper front door

**Problem:** port-forward dies whenever its pod is replaced.

**Topic: NodePort**

```bash
kubectl expose deployment frontend --port=80 --type=NodePort -n kube-todo
kubectl get svc frontend -n kube-todo
minikube ip
```

| Part | What it does |
|---|---|
| `--type=NodePort` | Open a port on the node so your browser can reach it |
| `get svc frontend` | Show the port that was chosen |
| `minikube ip` | Show the node's IP address |
Open `http://<MINIKUBE_IP>:<NODEPORT>`. Use the minikube IP, **not** a pod IP.

**Break it:**

```bash
kubectl delete svc frontend -n kube-todo
kubectl expose deployment frontend --port=80 --type=NodePort -n kube-todo --dry-run=client -o yaml > 06-frontend-service.yaml
kubectl apply -f 06-frontend-service.yaml
kubectl get svc frontend -n kube-todo
```

| Part | What it does |
|---|---|
| `delete svc frontend` | Remove the Service |
**You see:** most likely a different port, so your old URL is dead.

**Fix:** in `06-frontend-service.yaml`, add `nodePort: 30080` under the port entry, at the same indentation as `targetPort`. Apply it again. Your URL is now `http://<MINIKUBE_IP>:30080`.

## Mission 7: Lose your data

Add a few todos, then:

```bash
kubectl rollout restart deploy/mongo -n kube-todo
```

| Part | What it does |
|---|---|
| `rollout restart` | Replace the pod, which loses data stored inside it |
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

| Part | What it does |
|---|---|
| `get pods,pvc` | List pods and disk claims together |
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

---

# Part 2: From Deployment to a MongoDB Replica Set

**Starting point:** the end of Part 1. This is a lab setup with no database password.

## Mission 8: Break it by scaling

```bash
kubectl scale deploy mongo --replicas=3 -n kube-todo
kubectl get pods -n kube-todo -l app=mongo -w
kubectl logs <failing-pod-name> -n kube-todo --previous | grep -i lock
```

| Part | What it does |
|---|---|
| `kubectl` | The tool that talks to your cluster |
| `scale deploy mongo` | Change the pod count of the `mongo` Deployment |
| `--replicas=3` | Ask for 3 pods |
| `-n kube-todo` | Work in the `kube-todo` namespace |
| `get pods` | List pods |
| `-l app=mongo` | Only pods with the label `app=mongo` |
| `-w` | Keep watching for changes; Ctrl+C stops |
| `logs <pod>` | Show what the container printed |
| `--previous` | Logs from the container run before this one, the one that crashed |
| `\| grep -i lock` | Keep only lines containing "lock", ignoring case |

**You see:** one pod runs, the new ones go into `CrashLoopBackOff`.

**Why:** all three pods share one disk. The first MongoDB locks the data folder, so the others exit. Kubernetes keeps restarting their containers.

```bash
kubectl scale deploy mongo --replicas=1 -n kube-todo
```

| Part | What it does |
|---|---|
| `--replicas=1` | Go back to one pod |

## Concept: StatefulSet

| Feature | What you get |
|---|---|
| Fixed name | `mongo-0`, `mongo-1`, `mongo-2` |
| Own disk | `data-mongo-0`, `data-mongo-1`, `data-mongo-2` |
| Fixed address | `mongo-0.mongo`, through a headless Service |
| Ordered startup | 0, then 1, then 2 |

A **headless Service** (`clusterIP: None`) has no IP of its own. DNS points to the pods themselves, so you can reach one specific pod.

## Mission 9: Build the StatefulSet

`04-mongo-service.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mongo
  namespace: kube-todo
spec:
  clusterIP: None            # headless
  selector:
    app: mongo
  ports:
    - port: 27017
```

`03-mongo-statefulset.yaml`

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mongo                # pods: mongo-0, mongo-1, mongo-2
  namespace: kube-todo
spec:
  serviceName: mongo         # must match the Service name
  replicas: 3
  selector:
    matchLabels:
      app: mongo
  template:                  # blueprint for every pod
    metadata:
      labels:
        app: mongo
    spec:
      containers:
        - name: mongo
          image: mongo:7
          ports:
            - containerPort: 27017
          volumeMounts:
            - name: data
              mountPath: /data/db
  volumeClaimTemplates:      # one disk per pod
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 1Gi
```

The old Deployment and Service must go first. The new disks start empty, so old todos won't appear.

```bash
mkdir old && mv 03-mongo-deployment.yaml 04-mongo-servce.yaml 07-mongo-pvc.yaml old/
kubectl delete deploy mongo -n kube-todo
kubectl delete svc mongo -n kube-todo
kubectl apply -f 04-mongo-service.yaml -f 03-mongo-statefulset.yaml
kubectl get pods,pvc -n kube-todo -w
kubectl set env deploy/backend MONGO_URI=mongodb://mongo-0.mongo:27017/my-todo -n kube-todo
```

| Part | What it does |
|---|---|
| `mkdir old && mv ... old/` | Put the replaced YAML files aside, so `apply -f .` skips them |
| `delete deploy mongo` | Remove the Deployment and its pods |
| `delete svc mongo` | Remove the Service (`svc` is short for Service) |
| `apply -f <file>` | Create or update what the file describes |
| `get pods,pvc` | List pods and disk claims together |
| `set env deploy/backend` | Change an environment variable; the backend pods are replaced |
| `MONGO_URI=...` | Where the backend finds MongoDB |
| `delete pod mongo-0` | (In the test) delete one pod; the StatefulSet creates it again |

**Test:** add a todo, then `kubectl delete pod mongo-0 -n kube-todo`. It returns with the same name and disk, and your todo is still there.

## Breaking down the command: go inside, then check

`kubectl exec` commands are two languages in one line. Left of `--` is Kubernetes, right of it is what runs in the pod.

**1. Go inside** (from your own terminal):

```bash
kubectl exec -it mongo-0 -n kube-todo -- mongosh
```

| Part | Meaning |
|---|---|
| `exec` | Run something inside a pod |
| `-it` | Let me type and see replies |
| `mongo-0` | Which pod |
| `-n kube-todo` | Which namespace |
| `-- mongosh` | What to run there: the MongoDB shell |

**2. Read the prompt.** Before Mission 11 it looks like `test>`. After Mission 12 it looks like this:

```
rs0 [direct: secondary] test>
```

`rs0` is the set's name, `secondary` or `primary` is this pod's role, and `test` is the current database.

**3. Check.** You are talking to MongoDB now, so `kubectl` won't work here.

| Type | What you get |
|---|---|
| `db.hello().primary` | The leader (after Mission 12) |
| `use my-todo` | Switch to the app's database |
| `show collections` | What is stored |
| `db.todos.find()` | The todos (use the name `show collections` printed) |

**4. Come out:** type `exit`.

## Mission 10: Find the gap

```bash
kubectl exec mongo-1 -n kube-todo -- mongosh my-todo --quiet --eval "show collections"
```

| Part | What it does |
|---|---|
| `exec mongo-1` | Run a command inside the `mongo-1` pod |
| `--` | Everything after this runs inside the pod |
| `mongosh` | The MongoDB shell |
| `my-todo` | The database to open |
| `--quiet` | Hide the startup messages |
| `--eval "..."` | Run this code and exit |
| `show collections` | List the collections (like tables) |

**You see:** nothing.

**Why:** a StatefulSet gives names and disks. It does **not** copy data. These are three separate databases.

## Concept: Replica set (the pod group)

```
backend --writes--> PRIMARY --copies--> SECONDARY
                            --copies--> SECONDARY
```

- Kubernetes keeps each pod's name and disk.
- MongoDB copies the data and elects the primary.
- A primary needs a majority: at least 2 of the 3 members.

## Mission 11: Turn on replica set mode

In `03-mongo-statefulset.yaml`, add this line under `image: mongo:7`:

```yaml
          args: ["--replSet", "rs0", "--bind_ip_all"]
```

```bash
kubectl apply -f 03-mongo-statefulset.yaml
kubectl rollout status sts/mongo -n kube-todo
```

| Part | What it does |
|---|---|
| `apply -f` | Send the changed YAML to the cluster |
| `rollout status sts/mongo` | Wait until the updated pods are ready (`sts` means StatefulSet) |

`rs0` is the group's name. The group doesn't exist yet, so the app can't save or load todos.

## Mission 12: Initialize the group

> **Warning:** data on `mongo-1` and `mongo-2` is erased when they join. They copy from `mongo-0`; nothing is merged.

`init-rs.js`

```js
rs.initiate({
  _id: "rs0",
  members: [
    { _id: 0, host: "mongo-0.mongo:27017" },
    { _id: 1, host: "mongo-1.mongo:27017" },
    { _id: 2, host: "mongo-2.mongo:27017" }
  ]
})
```

Run it once:

```bash
kubectl exec -i mongo-0 -n kube-todo -- mongosh --quiet < init-rs.js
kubectl exec mongo-0 -n kube-todo -- mongosh --quiet --eval 'rs.status().members.forEach(m => print(m.name, m.stateStr))'
```

| Part | What it does |
|---|---|
| `exec -i` | Pass input from your computer into the pod |
| `< init-rs.js` | Use this file as that input |
| `rs.initiate()` | Create the replica set (written inside the file) |
| `rs.status().members` | The list of members in the set |
| `.forEach(m => print(...))` | For each member, print something |
| `m.name, m.stateStr` | The member's address and role |

**You see:** `{ ok: 1 }`, then one `PRIMARY` and two `SECONDARY`. Any member can win. In our run it was `mongo-2`.

## Mission 13: Connect the backend

In `02-backend-deployment.yaml`:

```yaml
        env:
        - name: MONGO_URI
          value: "mongodb://mongo-0.mongo:27017,mongo-1.mongo:27017,mongo-2.mongo:27017/my-todo?replicaSet=rs0"
```

```bash
kubectl apply -f 02-backend-deployment.yaml
kubectl rollout status deploy/backend -n kube-todo
```

| Part | What it does |
|---|---|
| `apply -f` | Update the backend with the new URI |
| `rollout status deploy/backend` | Wait until the new backend pods are ready |

The backend's MongoDB driver finds the primary by itself.

## Mission 14: Kill the leader

Add a todo, then find the primary and delete that pod:

```bash
kubectl exec mongo-0 -n kube-todo -- mongosh --quiet --eval 'db.hello().primary'
kubectl delete pod <primary-pod-name> -n kube-todo
kubectl exec <another-mongo-pod> -n kube-todo -- mongosh --quiet --eval 'db.hello().primary'
```

| Part | What it does |
|---|---|
| `db.hello().primary` | Ask MongoDB who the primary is |
| `delete pod <primary-pod-name>` | Delete the leader, for example `mongo-2` |
| `exec <another-mongo-pod>` | Ask a pod you did not delete |

**You should see:** another member becomes primary, your todo remains, and the deleted pod returns and catches up.

## Remember

| Job | Who does it |
|---|---|
| Stable names and disks | StatefulSet |
| Stable addresses | Headless Service |
| Copying data, electing a primary | MongoDB replica set |
| Finding the primary | Backend driver |

Replicas are not backups: a deleted todo is deleted on all three.

## Memory trick

Most commands read as **kubectl + verb + what + where**:

```
kubectl   get      pods    -n kube-todo
          verb     what    where
```

| To... | Verb |
|---|---|
| See what exists | `get` |
| Make the cluster match a file | `apply` |
| Read what a container printed | `logs` |
| Run something inside a pod | `exec` |
| Change the number of pods | `scale` |
| Change an environment variable | `set env` |
| Wait for an update to finish | `rollout status` |
| Remove something | `delete` |