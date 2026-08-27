# homelab-infra

## Recovery process

1. Install Ubuntu
2. Mount `/mnt/8000SAM1`
3. Install MicroK8s
4. Bootstrap ArgoCD
5. Point ArgoCD at `homelab-infra`
6. ArgoCD recreates applications
7. HostPath mounts find existing persistent data
8. Services come back

### Node-RED

Node-RED persistent data is stored under:

`/mnt/8000SAM1/8000/docker/mqtt/nodered/data`

Important persistent files include:

- `flows.json`
- `flows_cred.json`
- `settings.js`
- `package.json`
- `package-lock.json`

`node_modules` is rebuildable and should not be treated as the source of truth.

The required Node-RED dependencies and exact versions are declared in:

`kubernetes/apps/nodered/package.json`

and:

`kubernetes/apps/nodered/package-lock.json`

The Node-RED deployment automatically runs `npm ci --omit=dev` inside the
Node-RED container before starting Node-RED. This means the Ubuntu host does
not need Node.js or npm installed.

After recovery:

1. Mount `/mnt/8000SAM1`
2. Bootstrap MicroK8s and ArgoCD
3. ArgoCD recreates the Node-RED Deployment
4. The init container rebuilds `node_modules` from `package-lock.json`
5. Node-RED starts using the restored persistent flows and credentials
