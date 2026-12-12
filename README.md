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



ArgoCD starts with only **1** account (`admin`).

<img width="435" height="82" alt="Screenshot 2026-12-06 033652" src="https://github.com/user-attachments/assets/9a42f229-6d1c-4483-92c2-14906f1d4209" />

## Step 2: Inspect the `argocd-cm` ConfigMap

```bash
kubectl -n argocd get cm argocd-cm
```

<img width="587" height="75" alt="Screenshot 2026-12-06 033809" src="https://github.com/user-attachments/assets/7701118e-d38d-489b-a4d1-6ce2ab5fcc5a" />



## Step 3: Create a new account `alice`

Task: create an account named `alice` with the `apiKey` and `login` capabilities.

<img width="553" height="447" alt="Screenshot 2026-12-06 033925" src="https://github.com/user-attachments/assets/1125a3db-ae41-4786-aacf-e9db24bccd1a" />


Check the namespaces and ConfigMaps first:

```bash
kubectl get namespace
kubectl get configmaps -n argocd
```

<img width="400" height="190" alt="Screenshot 2026-12-06 034339" src="https://github.com/user-attachments/assets/4517da9b-b5f0-47e8-964e-63bfd8a07621" />

<img width="502" height="245" alt="Screenshot 2026-12-06 034321" src="https://github.com/user-attachments/assets/6ee957a2-b540-453d-9611-d173efcdffa0" />


Check the content of `argocd-cm` before the change:

```bash
kubectl describe cm argocd-cm -n argocd
```

<img width="1032" height="405" alt="Screenshot 2026-12-06 034600" src="https://github.com/user-attachments/assets/a760cf60-af90-49de-b1df-98bf6fbf9e2e" />


Apply the patch:

```bash
kubectl -n argocd patch configmap argocd-cm \
  --patch='{"data":{"accounts.alice": "apiKey,login"}}'
```

<img width="1037" height="82" alt="Screenshot 2026-12-06 034645" src="https://github.com/user-attachments/assets/cc51a09e-7a0c-4811-a86b-9fcbcfd38ecb" />


Confirm it worked:

```bash
kubectl describe cm argocd-cm -n argocd
```

<img width="695" height="437" alt="Screenshot 2026-12-06 035039" src="https://github.com/user-attachments/assets/46d35f7b-2f7b-4e14-a1f2-c209f17ffd1c" />


## Step 4: Set a password for `alice`

```bash
argocd account update-password --account alice
```

You will be prompted for:

- Current password of the logged-in user (`admin`)
- New password for `alice`
- Confirmation of the new password

<img width="751" height="172" alt="Screenshot 2026-12-06 035811" src="https://github.com/user-attachments/assets/b7ba8b9b-0fae-4293-a77b-a2d31c907641" />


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

<img width="370" height="185" alt="Screenshot 2026-12-06 040352" src="https://github.com/user-attachments/assets/f1d16da6-14ee-4926-89f3-13334f6e6435" />


<img width="1662" height="908" alt="Screenshot 2026-12-06 040323" src="https://github.com/user-attachments/assets/fe367e4e-bd52-481e-b860-f407ee320cab" />


## Step 6: Find where RBAC policies are stored

RBAC policies are stored in the **`argocd-rbac-cm`** ConfigMap.

```bash
kubectl get cm argocd-rbac-cm -n argocd -o yaml
```

<img width="1036" height="407" alt="Screenshot 2026-12-06 040802" src="https://github.com/user-attachments/assets/fe022c96-5188-421f-a417-0c1320816825" />


## Step 7: Create a role and assign it to `alice`

- **Role name:** `create-app`
- **Project:** any
- **Permission:** create applications

```bash
kubectl -n argocd patch configmap argocd-rbac-cm \
  --patch='{"data":{"policy.csv":"p, role:create-app, applications, create, *, allow\ng, alice, role:create-app"}}'
```

> **Note:** To create the *account* I used the `argocd-cm` ConfigMap. To create the *role* I used the `argocd-rbac-cm` ConfigMap.

<img width="1042" height="112" alt="Screenshot 2026-12-06 041251" src="https://github.com/user-attachments/assets/4f5cfbea-c125-4588-99cd-83a523b01d7f" />


Verify the change:

```bash
kubectl get cm argocd-rbac-cm -n argocd -o yaml
```

<img width="1032" height="508" alt="Screenshot 2026-12-06 041547" src="https://github.com/user-attachments/assets/58278e73-cfe5-48e4-8657-de0d7f3df36e" />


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

<img width="851" height="778" alt="Screenshot 2026-12-06 042544" src="https://github.com/user-attachments/assets/59d34fa8-7e6e-463b-9fbd-d2f013071cdb" />


**After sync**

<img width="1033" height="740" alt="Screenshot 2026-12-06 042638" src="https://github.com/user-attachments/assets/6a15d5f0-eeac-46e4-a7ec-a6f0532ba612" />


**CLI output**

<img width="1327" height="697" alt="Screenshot 2026-12-06 042838" src="https://github.com/user-attachments/assets/d8920862-e755-4990-83f3-bf69adf68da3" />


## Step 10: Can `alice` delete applications?

```bash
argocd account can-i delete applications '*'
```

**Result: `no`** ❌

<img width="748" height="85" alt="Screenshot 2026-12-06 042947" src="https://github.com/user-attachments/assets/72697113-b160-4273-86cf-95aeaa41e586" />

---

## Summary

I implemented RBAC in ArgoCD by:

1. Creating an account `alice` through the `argocd-cm` ConfigMap
2. Creating a role and assigning it to `alice` through the `argocd-rbac-cm` ConfigMap

As a result, `alice` can **create** ArgoCD applications but **cannot delete** them.
