# Previously deployed VMS
- **COMSC-243** (fall 2022): 26 users (15 students), `m6g.4xlarge` VM on AWS: 16 cores, 64GB RAM
- **DATA-113** (spring 2023): ? users (37 students), `m6g.2xlarge` VM on AWS: (presumably) 8 cores, 32GB RAM. Upgraded on March 4 to `m6g.4xlarge` VM on AWS: 16 cores, 64GB RAM.

Probably these are over-provisioned, especially once we added user-level resource limits to JupyterHub.

# Setting user limits
We decided to set a 2 CPU, 4GB memory per-user limit. This might still be too high, but it stabilized the COMSC-243 hub almost immediately. ([TLJH documentation for setting user limits](https://tljh.jupyter.org/en/latest/topic/tljh-config.html#tljh-set-user-limits)) was very helpful.

Following a crash in DATA-113, we revisited our assumptions and lowered `limits.memory` to 1.5G

First, ssh to the server on AWS
```bash
sudo tljh-config show
sudo tljh-config set limits.cpu 2
sudo tljh-config set limits.memory 1.5G
sudo tljh-config reload
sudo tljh-config show
```

# Setting a server timeout 

JupyterHub can be configured to shut down unused servers after a period of inactivity. We've chosen 5400s (1.5 hours).

```bash
services:
  cull:
    timeout: 5400
```