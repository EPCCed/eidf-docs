# AI Coding Assistant Skill

If you use an AI coding assistant such as Claude Code, you can give it the EIDF GPU Service conventions as a *skill*. A skill is a folder holding instructions and templates that the assistant loads when a task needs it. With this skill installed, you can ask for a job in plain language, for example "train `train.py` on two H100s", and the assistant writes a Job from tested templates instead of from memory.

The skill is in this repository at [`skills/eidf-gpu-job`](https://github.com/EPCCed/eidf-docs/tree/main/skills/eidf-gpu-job).

## What the skill does

When asked for a GPU workload, the assistant:

1. Detects your project namespace and user queue from the login VM, and your uid and gid from `id`.
1. Checks the project quota and queue, and recommends a GPU type and size for the task, including MIG slices for testing.
1. Picks a template: batch job, interactive pod, vLLM model server, CephFS PVC, or Python environment build.
1. Fills in every placeholder, and keeps requests equal to limits, the queue label and the `eidf/user` label.
1. Checks the file with `kubectl create --dry-run=server` and gives you the commands to run it.

It also helps with a job that will not start: not admitted by kueue, admitted but no pod, a misspelled GPU type, or an image pull failure.

The skill writes YAML files and suggests commands. It does not need any extra access: it uses the `kubectl` access you already have.

## Installing the skill

The skill uses the [Agent Skills](https://agentskills.io/) format (a `SKILL.md` file plus templates). For Claude Code, copy it into your skills folder on the login VM:

```bash
git clone --depth 1 --filter=blob:none --sparse https://github.com/EPCCed/eidf-docs.git /tmp/eidf-docs
git -C /tmp/eidf-docs sparse-checkout set skills/eidf-gpu-job
mkdir -p ~/.claude/skills
cp -r /tmp/eidf-docs/skills/eidf-gpu-job ~/.claude/skills/
rm -rf /tmp/eidf-docs
```

For other assistants that support Agent Skills, copy the same folder to the skills location their documentation gives.

Start a new session and ask for a GPU job. The assistant loads the skill when the request matches.

## Python environments on a CephFS PVC

The templates keep Python environments and model caches on a ReadWriteMany CephFS PVC rather than on NFS, because installing packages onto NFS is slow. The environment build job reads your `requirements.txt` from a ConfigMap. Its init container hands the new PVC to your user, since a freshly created `csi-cephfs-sc` PVC is owned by root.

!!! important "Init containers need resources too"

    Every container in a pod, init containers included, needs CPU and memory requests and limits. Without them the namespace quota rejects the pod: kueue admits the Job, but no pod is created, and the only sign is a `FailedCreate` event from `kubectl describe job`.

## Your responsibility

The assistant only suggests files and commands. Review them before you run them, as you would any job you submit: you are responsible for the resources your workloads use. Never give the assistant passwords or tokens. The skill keeps secrets in Kubernetes Secrets that you create yourself.
