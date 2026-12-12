# ArgoCD User Management with RBAC ConfigMaps

A hands-on lab that creates a local ArgoCD user (`alice`), shows that a new user has no permissions by default, and then grants her **create** access to applications with an RBAC role, while **delete** stays denied.

## Key Concepts

| ConfigMap | Purpose |
|-----------|---------|
| `argocd-cm` | Defines **accounts** (users and their capabilities) |
| `argocd-rbac-cm` | Defines **RBAC policies** (roles and permissions) |

## Prerequisites

- A running Kubernetes cluster with ArgoCD installed in the `argocd` namespace
- `kubectl` and the `argocd` CLI installed
- Admin access to ArgoCD

---

## Step 1: Check existing accounts

```bash
argocd account list
```
<img width="435" height="82" alt="Screenshot 2026-12-06 033652" src="https://github.com/user-attachments/assets/9a42f229-6d1c-4483-92c2-14906f1d4209" />


ArgoCD starts with only **1** account (`admin`).

![Account list](images/01-account-list.png)

## Step 2: Inspect the `argocd-cm` ConfigMap

```bash
kubectl -n argocd get cm argocd-cm
```

![argocd-cm data fields](images/02-argocd-cm-data.png)

## Step 3: Create a new account `alice`

Task: create an account named `alice` with the `apiKey` and `login` capabilities.

![Lab task](images/03-lab-task.png)

Check the namespaces and ConfigMaps first:

```bash
kubectl get namespace
kubectl get configmaps -n argocd
```

![Namespaces](images/04-get-namespace.png)
![ConfigMaps](images/05-get-configmaps.png)

Check the content of `argocd-cm` before the change:

```bash
kubectl describe cm argocd-cm -n argocd
```

![ConfigMap before](images/06-configmap-before.png)

Apply the patch:

```bash
kubectl -n argocd patch configmap argocd-cm \
  --patch='{"data":{"accounts.alice": "apiKey,login"}}'
```

![Patch argocd-cm](images/07-patch-argocd-cm.png)

Confirm it worked:

```bash
kubectl describe cm argocd-cm -n argocd
```

![ConfigMap after](images/08-configmap-after.png)

## Step 4: Set a password for `alice`

```bash
argocd account update-password --account alice
```

You will be prompted for:

- Current password of the logged-in user (`admin`)
- New password for `alice`
- Confirmation of the new password

![Update password](images/09-update-password.png)

## Step 5: Log in as `alice` and try to create an application

Use these details:

| Field | Value |
|-------|-------|
| Application Name | `demo-app` |
| Project Name | `default` |
| Sync Policy | Manual |
| Sync Options | Auto-create Namespace |
| Repository URL | `<Gitea URL>/bob/gitops-argocd.git` |
| Path | `./health-check` |
| Cluster URL | `https://kubernetes.default.svc` |
| Namespace | `demo-app` |

**Result: ❌ Could not create the application.** A new account has no permissions by default.

![Permission denied](images/10-permission-denied.png)
![Create app form](images/11-create-app-form.png)

## Step 6: Find where RBAC policies are stored

RBAC policies are stored in the **`argocd-rbac-cm`** ConfigMap.

```bash
kubectl get cm argocd-rbac-cm -n argocd -o yaml
```

![RBAC ConfigMap before](images/12-rbac-cm-before.png)

## Step 7: Create a role and assign it to `alice`

- **Role name:** `create-app`
- **Project:** any
- **Permission:** create applications

```bash
kubectl -n argocd patch configmap argocd-rbac-cm \
  --patch='{"data":{"policy.csv":"p, role:create-app, applications, create, *, allow\ng, alice, role:create-app"}}'
```

> **Note:** To create the *account* I used the `argocd-cm` ConfigMap. To create the *role* I used the `argocd-rbac-cm` ConfigMap.

![Patch RBAC ConfigMap](images/13-patch-rbac-cm.png)

Verify the change:

```bash
kubectl get cm argocd-rbac-cm -n argocd -o yaml
```

![RBAC ConfigMap after](images/14-rbac-cm-after.png)

## Step 8: Log in as `alice` and create the application again

Using the same details as Step 5.

**Result: ✅ Successful.**

## Step 9: Sync the application as `admin`

Log in through the CLI and sync `demo-app`:

```bash
argocd login $(kubectl get service argocd-server -n argocd --output=jsonpath='{.spec.clusterIP}') \
  --username admin --password <admin-password> --insecure

argocd app sync demo-app
```

**Before sync**

![Before sync](images/15-before-sync.png)

**After sync**

![After sync](images/16-after-sync.png)

**CLI output**

![CLI sync](images/17-cli-sync.png)

## Step 10: Can `alice` delete applications?

```bash
argocd account can-i delete applications '*'
```

**Result: `no`** ❌

![Can alice delete](images/18-can-i-delete.png)

---

## Summary

I implemented RBAC in ArgoCD by:

1. Creating an account `alice` through the `argocd-cm` ConfigMap
2. Creating a role and assigning it to `alice` through the `argocd-rbac-cm` ConfigMap

As a result, `alice` can **create** ArgoCD applications but **cannot delete** them.
