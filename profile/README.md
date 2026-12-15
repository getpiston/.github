<a href="https://piston.sh">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/hero.png">
    <img src="assets/hero.gif" width="100%" alt="Piston, the fastest way to run GitHub Actions at a fraction of the cost. One line in a workflow moves a job to Piston, and the build goes from 13m 04s on GitHub-hosted runners to 1m 38s.">
  </picture>
</a>

### The fastest way to run GitHub Actions at a fraction of the cost

| Reduced cost | Faster builds | Faster cache |
| :---: | :---: | :---: |
| up to 70% | up to 2.2× | up to 4× |

**Ephemeral storage encryption** · **Native VPN tunnels**

### Move your CI to Piston

One line in your workflow. Everything else stays the same.

```diff
 jobs:
   build:
-    runs-on: ubuntu-latest
+    runs-on: piston-8cpu-ubuntu-2402
     steps:
       - uses: actions/checkout@v4
```

[Get started](https://app.piston.sh), or read the [docs](https://piston.sh/docs/).

### Best-in-class tracing

The job log you know, beside CPU, memory, disk and network metrics on one clock. Each log line shows what the machine was doing.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/tracing.png">
  <img src="assets/tracing.gif" width="100%" alt="A Piston job page. As the job plays, the log line being written and the CPU, memory, disk and network charts all mark the same moment.">
</picture>

### The secure way to do CI

No more complex VPNs, bastion hosts, or insecure static IP allowlists. Install Piston Connector in your internal network, and give jobs a direct, secure tunnel to your internal network.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/secure.png">
  <img src="assets/secure.gif" width="100%" alt="One command installs Piston Connector in a production network. It comes online, and jobs that add the tunnel step reach the databases and APIs inside.">
</picture>

#### How it works

A network connector is a small program you run in your network, with Docker or on Kubernetes. It connects out to Piston, so you don't forward a port to it. A job reaches what sits behind it by adding one step, and proves who it is with the token GitHub gives it for that run, so there's no long-lived secret in your workflow. The connector checks every connection against your routing rules, and a job's tunnel closes when its run ends.

#### Set it up

1. In the Piston console, open **Network connectors**, click **New network connector** and name it. Then run the line it shows, which has your connector's id and a private key. The key is shown once, so save it.

   ```sh
   helm install piston-connector oci://ghcr.io/getpiston/charts/piston-connector \
     --version <version> \
     --namespace piston-connector --create-namespace \
     --set connectorConfigs.connectorId=<connector id> \
     --set connectorConfigs.privateKey=<private key>
   ```

   A [Docker line](https://piston.sh/docs/connectors/create-a-connector/) is there too, for one machine that can reach your services.

2. On the connector's **Settings** tab, [add a routing rule](https://piston.sh/docs/connectors/routing-rules/): which jobs may connect, by repository, environment and branch, and what they reach, by network CIDR or hostname. Until it has one, no job can connect.

3. [Add the tunnel step](https://piston.sh/docs/connectors/use-in-a-job/) before the steps that need your network, and give the job the `id-token: write` permission.

   ```yaml
   jobs:
     migrate-db:
       runs-on: piston-4cpu-ubuntu-2402
       permissions:
         contents: read
         id-token: write
       steps:
         - uses: actions/checkout@v4
         - uses: getpiston/tunnel-action@v2
           with:
             connector_name: prod-vpc
         - run: ./migrate.sh
   ```

### Fine-grained access by identity

Jobs in your GitHub should never have full unrestricted network access. Piston Connector uses GitHub job identities for rule-based access control to every resource in your network.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/access.png">
  <img src="assets/access.gif" width="100%" alt="A running job's branch, tag, event and approval change, and the connector's routing rules show which match and which resources the job can reach.">
</picture>

### Deep network observability

Access logs of every internal network access made by your jobs with their identity, giving you visibility and audit of what your CI accessed in your network.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/observability.png">
  <img src="assets/observability.gif" width="100%" alt="A connector's access logs: every connection a job made, allowed or denied, with its host, job, repository, branch, committer and the rule that decided it, filtered to one committer and then to one host.">
</picture>

### Bare-metal hardware at 5.7 GHz

The highest-frequency CPUs, NVMe disks, a 4× faster GitHub cache and up to 10 Gbps network downloads.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/hardware.png">
  <img src="assets/hardware.gif" width="100%" alt="Gauges for CPU at 5.7 GHz, NVMe disk at 5 GB/s, network at 10 Gbps and a 4× faster cache, beside GitHub-hosted runners and Piston compared on disk, CPU clock, storage, cache and network.">
</picture>

### The right size for the job

Track utilization and duration trends across a job's run history. Let Piston auto-suggest sizes that max out speed with balanced utilization.

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/sizing.png">
    <img src="assets/sizing.gif" width="516" alt="A job's utilization panel at each percentile, with its last 30 runs and a suggested resize.">
  </picture>
</p>

---

[piston.sh](https://piston.sh) &nbsp;&nbsp; [Docs](https://piston.sh/docs/) &nbsp;&nbsp; [Log in](https://app.piston.sh) &nbsp;&nbsp; [info@piston.sh](mailto:info@piston.sh)
