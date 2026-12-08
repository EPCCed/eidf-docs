# FAQ

## EIDF Frequently Asked Questions

### How do I contact the EIDF Helpdesk?

If you are an existing user of EIDF or other EPCC systems then please submit your queries via our [EIDF Helpdesk](https://portal.eidf.ac.uk/queries/submit) otherwise send your query by email to [eidf@epcc.ed.ac.uk](mailto:eidf@epcc.ed.ac.uk).

### What is my EIDF Budget?

When you [apply to use EIDF Services](../access/project.md#how-to-apply-to-use-eidf-services), you create a budget based on the cost of the services you plan to use.

This is the maximum amount you can spend on EIDF in UK pounds during the project duration.

You can add more services, storage or compute at any time.

Your usage and remaining budget are recalculated every day.

### What happens when my budget runs out?

We aim to let you know when you are within 20% of your budget limit.

When you have used all your budget, you will not be able to use any more compute, and access to EIDF may be suspended.

### How do I request more resources?

If you need access to additional storage or compute, contact us through the [EIDF Helpdesk](https://portal.eidf.ac.uk/queries/submit).

### How do I add more budget to my project or extend the end date?

To add more budget to your project or extend the end date, you must re-apply using the [EIDF Portal Application](https://portal.eidf.ac.uk/proposal/start).

For details, see [How to apply to use EIDF Services](../access/project.md#how-to-apply-to-use-eidf-services).

Please make sure you let us know in the application:

- State that the request is to extend an existing project and include the existing project code.
- Re-cost the budget for the extension or top-up.
- Include a WorkTribe reference if you are a University of Edinburgh customer.
- Include a purchase order if you are a customer outside the University of Edinburgh.



### New VMs and VDI connections

My project manager gave me access to a VM but the connection doesn't show up in the VDI connections list?

This may happen when a machine/VM was added to your connections list while you were logged in to the VDI. Please refresh the connections list by logging out and logging in again, and the new connections should appear.

### Default SSH private keys

'Can I connect to an EIDF VM using a private key file with a default OpenSSH name (e.g., `id_ed25519` or `id_rsa`)?'

Yes. In the 'ssh' command described in [SSH access to EIDF VMs](../access/ssh.md) the use of named, non-default, private key files, can be replaced by the default private key file names. For example:

```bash
ssh -o ProxyCommand="ssh -i $HOME/.ssh/id_ed25519 -W %h:%p some-eidf-user@eidf-gateway.epcc.ed.ac.uk" -i $HOME/.ssh/id_ed25519 some-eidf-user@10.24.999.999
```

Alternatively, you can run the more succinct:

```bash
ssh -J some-eidf-user@eidf-gateway.epcc.ed.ac.uk some-eidf-user@10.24.999.999
```

### Non-default SSH private keys

'Can I connect to an EIDF VM via SSH using a private key file with a custom name defined by me?'

Yes. In the 'ssh' command described in [SSH access to EIDF VMs](../access/ssh.md) the use of named, non-default, private key files, is shown. For example:

```bash
ssh -o ProxyCommand="ssh -i $HOME/.ssh/id_ed25519_eidf000 -W %h:%p some-eidf-user@eidf-gateway.epcc.ed.ac.uk" -i $HOME/.ssh/id_ed25519_eidf000 some-eidf-user@10.24.999.999
```

### Different EIDF Gateway and EIDF VM usernames and private keys

'My EIDF Gateway username and EIDF VM usernames and private keys differ. How do I log into my EIDF VM via SSH?'

In the 'ssh' command described in [SSH access to EIDF VMs](../access/ssh.md) the usernames and private key files used to connect to both the EIDF Gateway and an EIDF VM are specified. This allows for a different username and private key to be used for each host. For example:

```bash
ssh -o ProxyCommand="ssh -i $HOME/.ssh/id_ed25519_gateway_key -W %h:%p some-eidf-gateway-user@eidf-gateway.epcc.ed.ac.uk" -i $HOME/.ssh/id_ed25519_eidf_host_key some-eidf-user@10.24.999.999
```

For the majority of EIDF users, however, the same user name and private key will be used to access both the EIDF Gateway and an EIDF VM.

### Username Policy

I already have an EIDF username for project Y, can I use this for project X?

We mandate that every username must be unique across our estate. EPCC machines including EIDF services such as the SDF and DSC VMs, and HPC services such as Cirrus require you to create a new machine account with a unique username for each project you work on. Usernames cannot be used on multiple projects, even if the previous project has finished. However, some projects span multiple machines so you may be able to login to multiple machines with the same username.
