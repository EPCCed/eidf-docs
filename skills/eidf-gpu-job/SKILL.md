---
name: eidf-gpu-job
description: >-
  Use this skill when the user wants to create, edit or debug a Kubernetes Job
  on the EIDF GPU Service: a GPU batch job, an interactive GPU pod, vLLM model
  serving, a CephFS PVC, or a Python environment on a PVC. Triggers include
  "run this on the GPU service", "train on 2 H100s", "make me a job yaml",
  "interactive GPU pod", "serve this model with vllm", "my job is Pending",
  "pip install is slow on NFS", or changing GPUs, memory or image in a job
  file, even without saying EIDF or Kubernetes. Fills the bundled templates
  instead of writing YAML from memory. Do not use for other clusters or Slurm.
license: CC-BY-4.0
compatibility: Needs kubectl access to the EIDF GPU Service, normally from a project login VM.
metadata:
  version: "1.0.0"
---

# EIDF GPU Service jobs from templates

EIDF GPU Service users run workloads by creating Kubernetes Jobs in their
project namespace. The templates in `templates/` already get the service's
conventions right. A Job written from memory usually misses one of them, and
most of these mistakes fail quietly rather than with an error:

- the kueue queue label (without it the Job is never scheduled),
- requests equal to limits on **every** container, init containers included
  (without them the quota rejects the pod: kueue admits the Job but no pod
  appears),
- the `eidf/user` label, which some projects require,
- an exact `nvidia.com/gpu.product` node selector (a typo stays Pending),
- enough `/dev/shm` for PyTorch data loaders.

So: **pick a template, fill every placeholder, and keep everything else.**
Write generated files and comments in English, whatever language the user
chats in, since teammates and EIDF support may read them.

Full documentation: <https://docs.eidf.ac.uk/services/gpuservice/>

## Step 1: find the namespace

Project code `eidfXXX` gives namespace `eidfXXXns` and queue
`eidfXXXns-user-queue`. Login VMs are named after their project, so detect
it rather than asking:

```bash
hostname           # eidf123-myvm... -> project eidf123
ls -d /home/eidf*  # /home/eidf123   -> same answer
kubectl -n eidf123ns get resourcequota   # succeeds only in your namespace
```

Ask the user only if these disagree or are unavailable (for example on a
laptop). You cannot list namespaces or nodes on this service.

## Step 2: gather the facts

| Fact | How |
|---|---|
| username, uid, gid | `id -un`, `id -u`, `id -g` on the login VM. Never guess |
| what kind of job | from the request (Step 3); confirm if unclear |
| image | the user's, or a public one (below) |
| GPU type and count | the user's request, or recommend one (Step 5) |
| the command or model | the user's request |
| secrets needed? | HF token, W&B key and so on (Step 6) |

Check what is free before sizing anything:

```bash
kubectl -n <NAMESPACE> describe resourcequota
kubectl -n <NAMESPACE> get localqueue <NAMESPACE>-user-queue
```

Say what you see ("10 of 12 GPUs are in use, so a 4-GPU job will queue").

**Images.** Any registry works. Public images need no pull secret: for
example `nvcr.io/nvidia/pytorch:<tag>`, `pytorch/pytorch:<tag>`, or
`vllm/vllm-openai:<tag>`. For a private image (a private EIDF Container
Registry project or private Docker Hub repository), uncomment
`imagePullSecrets` and use a secret that exists in the namespace:

```bash
kubectl -n <NAMESPACE> get secrets --field-selector type=kubernetes.io/dockerconfigjson
```

If none fits, the user creates one with `kubectl create secret
docker-registry`. Never type a registry password into a command yourself.

## Step 3: pick the template

| User wants to | Template |
|---|---|
| run a script to completion | `templates/job-batch.yaml` |
| a shell to exec into (debugging, exploration) | `templates/job-interactive.yaml` |
| serve an LLM with an OpenAI-compatible API | `templates/vllm-job.yaml` and `templates/vllm-service.yaml` |
| create shared storage for envs, caches, outputs | `templates/pvc.yaml` |
| build a Python environment on that storage | `templates/env-build-job.yaml` |

The GPU templates mount a CephFS PVC at `/pvc`. If the user has none yet,
create one with `pvc.yaml` first. A new PVC is owned by root, so every
template that mounts it has a small root init container that hands it to the
user's uid on first use. Keep it.

**Interactive pods hold a GPU whether or not anything runs on them.** Ask
what the user will run once inside. If it is a concrete command, offer the
batch template instead: it logs to `kubectl logs`, survives SSH disconnects,
and frees the GPU when done. For genuine exploration, suggest a MIG slice and
keep the template's 24-hour `activeDeadlineSeconds`; tell the user it is
there.

## Step 4: fill every placeholder

Copy the template to `job.<username_safe>.<short-name>.yaml` and replace:

| Placeholder | Value |
|---|---|
| `<NAMESPACE>` | from Step 1, e.g. `eidf123ns` |
| `<USERNAME>` | `id -un` exactly, for the `eidf/user` label |
| `<USERNAME_SAFE>` | the same, lowercased, with `_` and `.` turned into `-`, for resource names |
| `<USER_ID>`, `<GROUP_ID>` | `id -u`, `id -g` |
| `<IMAGE>` | the container image |
| `<COMMAND>` | the user's command (a block scalar, so quotes inside are safe) |
| `<GPU_PRODUCT>` | an exact value from Step 5 |
| `<PVC_NAME>` | an existing or new PVC, e.g. `<username_safe>-work` |
| `<PVC_SIZE>` | e.g. `100Gi` (`pvc.yaml`) |
| `<ENV_NAME>` | directory under `/pvc/envs/`, e.g. `myproj-py312` |
| `<MODEL>`, `<VLLM_VERSION>` | Hugging Face model id and a vLLM release (vLLM templates) |
| `<SERVE_NAME>` | a name unique to this server, e.g. `<username_safe>-qwen7b`; it ties the Job to its own Service |
| `<SECRET_ENV_HOOK>` | Step 6 |

`<USERNAME>` and `<USERNAME_SAFE>` are not interchangeable. An underscore or
capital in a resource name makes the API server reject the Job; a folded name
in the label attributes the work to an account that does not exist.

Delete the `VIRTUAL_ENV` and `PATH` entries if the user has no PVC env. To use
the project's NFS share instead of, or as well as, the PVC, uncomment the
`nfs` volume and mount and ask the user for `<NFS_SERVER>`. It differs per
project, and a wrong address leaves the pod stuck in `ContainerCreating`.

Finally, `grep '<' job.*.yaml`: any placeholder left in a value is a bug.

## Step 5: resources and GPU type

- Keep `requests` and `limits` identical.
- Scale CPU and memory with GPUs, roughly 8 CPU and 32Gi per GPU (more
  memory for vLLM), and stay within the project quota.
- vLLM: set `--tensor-parallel-size` to the `nvidia.com/gpu` count.
- Rough VRAM per model parameter: inference about 2 bytes (bf16) plus 20%;
  LoRA fine-tuning 2 to 4 bytes; full fine-tuning with Adam 16 to 18 bytes.
  Recommend the smallest GPU that fits, and MIG slices for tests.
- Copy the GPU product exactly. Current values are listed at
  <https://docs.eidf.ac.uk/services/gpuservice/>; at the time of writing:

  | `nvidia.com/gpu.product` | Memory |
  |---|---|
  | `NVIDIA-H200` | 141GB |
  | `NVIDIA-H100-80GB-HBM3` | 80GB |
  | `NVIDIA-A100-SXM4-80GB` | 80GB |
  | `NVIDIA-A100-SXM4-40GB` | 40GB |
  | `NVIDIA-A100-SXM4-40GB-MIG-3g.20gb` | 20GB slice |
  | `NVIDIA-A100-SXM4-40GB-MIG-1g.5gb` | 5GB slice |

- Raise the `dshm` `sizeLimit` if PyTorch reports shared-memory errors.

## Step 6: secrets never go in YAML

Never put a token in the YAML, an image or the chat. If the job needs one,
replace `# <SECRET_ENV_HOOK>` with:

```yaml
          envFrom:
            - secretRef:
                name: <username_safe>-env
```

and tell the user to create the Secret from a local `.env` file:

```bash
kubectl -n <NAMESPACE> create secret generic <username_safe>-env --from-env-file=.env
```

Otherwise delete the `<SECRET_ENV_HOOK>` line.

## Step 7: check, then hand over

```bash
kubectl -n <NAMESPACE> create --dry-run=server -f job.<username_safe>.<name>.yaml
```

This runs the file through the real admission chain without creating
anything. Then give the user the commands from the template's header.

## Python environments: use the PVC, not NFS

Never put virtual environments, conda envs or pip, uv and Hugging Face caches
on NFS. Installing thousands of small files over NFS is very slow, and file
locking can hang. Keep code and data where they are, and put environments
and caches on a ReadWriteMany CephFS PVC:

1. Create the PVC with `pvc.yaml` and wait for `Bound`.
1. Put the requirements in a ConfigMap and run `env-build-job.yaml`:

   ```bash
   kubectl -n <NAMESPACE> create configmap <ENV_NAME>-reqs --from-file=requirements.txt
   kubectl -n <NAMESPACE> create -f job.<username_safe>.env-build.yaml
   ```

1. `job-batch.yaml` already puts `/pvc/envs/<ENV_NAME>` on `PATH` and the
   caches under `/pvc`.

To change dependencies, update the ConfigMap
(`... --dry-run=client -o yaml | kubectl apply -f -`) and rerun the build,
or build a new `<ENV_NAME>` so running Jobs are unaffected. The PVC is only
visible inside pods and is not backed up, so keep `requirements.txt` in git.

## When a job does not start

```bash
kubectl -n <NAMESPACE> get workloads                  # admitted by kueue?
kubectl -n <NAMESPACE> describe job <job>             # FailedCreate events
kubectl -n <NAMESPACE> describe pod <pod>             # scheduler events
```

- **Not admitted:** the queue or quota is full. Wait, or ask for less.
- **Admitted, but no pod:** look for `FailedCreate` on the Job. Usually a
  container (often an init container) lacks requests or limits.
- **Pod Pending, `didn't match` node selector:** the GPU product is
  misspelled or fully used. Offer the ladder H200, H100, A100-80GB,
  A100-40GB, MIG, and state the memory step down; let the user decide.
- **`ContainerCreating` for minutes:** check the events for a volume mount
  error (wrong NFS server, PVC not `Bound`).
- **`ImagePullBackOff`:** wrong image name or tag, or a private image without
  a working pull secret.

## Editing an existing job file

Change only what was asked. Keep labels, `securityContext`, volumes and
requests equal to limits. For vLLM, keep `--tensor-parallel-size` equal to
the GPU count.
