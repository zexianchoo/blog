---
title: "My first homelab: Docker, Caddy and a Cloudflare Tunnel"
date: 2025-09-16
summary: "How to get Glance off a spare laptop and behind a hostname, testing each hop before publishing it."
tags: ["Homelab"]
author: "Sean"
showToc: true
TocOpen: false
draft: false
hidemeta: false
comments: true
description: "A Terraform and Docker walkthrough with a loopback-only Caddy listener, a locally managed tunnel and tests for routing failures."
# canonicalURL: "https://canonical.url/to/page"
disableHLJS: true # to disable highlightjs
disableShare: false
disableHLJS: false
hideSummary: false
searchHidden: false
ShowReadingTime: true
ShowBreadCrumbs: true
ShowPostNavLinks: true
ShowWordCount: true
ShowRssButtonInSectionTermList: false
UseHugoToc: true
cover:
    image: 
    alt: 
    caption: "We try to make the ultimate homelab" 
    relative: true
    hidden: false 
editPost:
    URL: "https://github.com/zexianchoo/blog/tree/main/content"
    Text: "Suggest Changes"
    appendFilePath: true 
---
I started with an old laptop and Glance. Total hardware spend: nothing. The question that makes this a pretty good first homelab project is **why can I open the dashboard on the laptop but get a 502 through my domain?**

There are actually three different places in this setup where I could type `localhost` and mean three different machines, all on the same laptop. Let's build it from the inside out.

## Before buying a server

A homelab is just somewhere I can run my own services and break things on my own time. A [Raspberry Pi](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/) is an option. I'm expanding to [a NAS](https://www.bee-link.com/products/beelink-me-mini-n150) for storage. I'd pick based on electricity, noise, portability and how many drives I actually want to add. On a laptop, check cooling and what closing the lid does before wondering why everything disappears at night.

I like [awesome-selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted) for ideas. [Tailscale](https://tailscale.com/) with [AdGuard Home](https://github.com/AdguardTeam/AdGuardHome) for DNS filtering and [Immich](https://immich.app) for photos are a lot more useful to me than a demo page. They're also much less fun to lose. Start with disposable data. Before importing photos, aim for three copies on two kinds of media with one off-site, and try restoring some files.

Two setups I liked:

- https://www.reddit.com/r/selfhosted/comments/1lv8acd/2_years_self_hosted_finally_proud
- https://www.reddit.com/r/homelab/comments/1kw4kp0/made_a_diagram_of_my_homelab_what_do_you_guys

<!-- This is my current homelab setup (work in progress):
![Homelab Diagram](homelab.png) -->

## Get a host you can afford to break

If you already have [Docker](https://docs.docker.com/get-started/) working, skip the OS install. I like Ubuntu or Debian. For dual boot with Windows:

1. Back up first, save any disk recovery keys separately and make sure you can recover Windows. Flash an [Ubuntu Server LTS ISO](https://ubuntu.com/download/server) to a spare USB drive with [Etcher](https://etcher.balena.io/). Double-check the target. Flashing erases it.
2. In Windows Disk Management (`diskmgmt.msc`), shrink the existing volume. Leave the freed space **unallocated**. Don't format it as NTFS.
3. Boot the USB from the firmware boot menu. Use manual storage setup, identify the disk by size and model, and allocate Linux storage in the free space. A Windows drive letter won't help here. Stop if the proposed changes erase the disk or format existing Windows or EFI partitions.
4. After installation, check that both systems still boot. Only the running OS can serve your dashboard.

The videos I referred to for [partitioning](https://www.youtube.com/watch?v=pXUemLOEv9I) and [installation](https://www.youtube.com/watch?v=GXxTxBPKecQ) are visual references, not disk layouts to copy.

## Terraform describes the containers, not their contents

I made [an example repo](https://github.com/zexianchoo/example-homelab-terraform) to fork. Install [Docker Engine](https://docs.docker.com/engine/install/), [Terraform](https://developer.hashicorp.com/terraform/tutorials/aws-get-started/install-cli) and [Terragrunt](https://terragrunt.gruntwork.io/docs/getting-started/install/). You don't need AWS for this.

In that layout I use `infra-live` for Terragrunt inputs and `infra-modules` for reusable Terraform definitions. Trace a unit's `terragrunt.hcl` back to its module before applying it. Check `global-vars.yml` for host-specific paths. Keep credentials, local `env-vars.yml` values, plans and state out of Git. A private repo isn't a secret store. Been there.

For this worked example, adapt the modules to produce the following **illustrative target**, not a literal file to paste into Terraform:

| Process | Where it runs | What it needs to reach |
| --- | --- | --- |
| Glance | Docker container | Listen on the container interface on port 8080, no published host port |
| Caddy | Docker container on the same user-defined Docker network | Resolve `glance` by network alias and listen on container port 80 |
| cloudflared | Directly on the host | Connect to Caddy via the Docker port mapping `127.0.0.1:8081:80` |

In each relevant unit directory, run `terragrunt plan`, review the proposed networks, mounts and port bindings, then `terragrunt apply` for just the units you intend to create, dependencies first. I wouldn't apply every service in a fork just to get a dashboard. Check `docker ps` against the table. In particular, publishing on all interfaces would let other clients bypass the tunnel.

Terraform can recreate a container on a new host. It won't magically copy the files in `./volumes`. Check each bind mount's actual source path and back that up separately.

## Give Caddy one hostname

In my example layout the host file is `./volumes/caddy/caddy-config/Caddyfile`. Check that it's mounted where Caddy reads its configuration. Here's the whole illustrative site block. Substitute your hostname throughout this guide.

```caddyfile
http://glance.example.com {
    reverse_proxy glance:8080
}
```

Load the file in Caddy, then test **from the laptop**, before touching DNS:

```bash
curl -i -H 'Host: glance.example.com' http://127.0.0.1:8081/
```

Look for Glance content, not just a successful status. The TCP connection goes to Docker's published port. The HTTP `Host` header selects the Caddy site. Caddy opens a second connection to `glance:8080`.

Here's the bug I'd deliberately try on a disposable setup: change the upstream to `127.0.0.1:8080` and reload. That's Caddy's own loopback, not Glance's. With nothing listening there, expect a proxy error and a refused connection in Caddy's logs. Put `glance:8080` back. If you see a name lookup error instead, check the shared network and alias. If the initial curl itself can't connect, check the host port mapping and Caddy startup first.

## Add the tunnel last

![Cloudflare Diagram](cloudflare.png)

I picked Cloudflare because `cloudflared` connects **out** to the edge. I don't need to forward an inbound router port. The tradeoff is that Cloudflare can see the proxied HTTP traffic. For a private dashboard I'd use a VPN like Tailscale or WireGuard, or configure an access policy before publishing and verify an unauthenticated browser is denied. A tunnel alone doesn't authenticate visitors.

[Create an account](https://dash.cloudflare.com/sign-up) and add a domain you control. I like porkbun.com. Check renewal costs too.

![Onboarding](cloudflare_onboard.png)

Copy any existing DNS records you depend on, including mail records. Set the assigned Cloudflare nameservers at the registrar and wait for the zone to become active.

![Porkbun](porkbun.png)

Install [cloudflared](https://pkg.cloudflare.com/index.html). Pick **one** management method. The [remote tunnel guide](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/get-started/create-remote-tunnel/) uses dashboard configuration and a connector token. For that route set the origin to `http://127.0.0.1:8081` and skip the local YAML. A [scoped API token](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/) for automating DNS is a different credential again.

I prefer a locally managed `config.yml`. On the host, authorize the CLI and create a named tunnel. Example commands for a new tunnel:

```bash
cloudflared tunnel login
cloudflared tunnel create dashboard
```

Use the resulting UUID and actual tunnel credentials file path below. Protect the login certificate and credentials file. Neither belongs in the repo.

```yaml
tunnel: <tunnel-uuid>
credentials-file: /path/to/<tunnel-uuid>.json
ingress:
  - hostname: glance.example.com
    service: http://127.0.0.1:8081
  - service: http_status:404
```

The last rule catches unmatched requests. I don't need a wildcard or a `Host` override. Validate the rules and run the connector in the foreground while testing:

```bash
cloudflared tunnel --config config.yml ingress validate
cloudflared tunnel --config config.yml run dashboard
```

For the local setup, add a proxied CNAME for `glance` pointing to `<tunnel-uuid>.cfargotunnel.com` in Cloudflare DNS. Don't add a duplicate if a route already created it.

### Wait, why HTTP?

Browser HTTPS terminates at the edge. The connector has its own encrypted tunnel to Cloudflare. The connector-to-Caddy hop and the Docker upstream here use HTTP. That's a choice for this single-host exercise, not end-to-end TLS. If you move the origin across an untrusted network, configure HTTPS with certificate verification for that hop too.

### Does the whole thing work?

Open the real hostname over HTTPS as an authorized visitor. If the local curl still serves Glance but the public request fails, check DNS, connector status and the matched ingress rule. Look for the request in Caddy's access log if enabled. No corresponding request? Check whether the connector can reach its origin before changing Glance. Moving `cloudflared` into Docker, for instance, changes what **its** `127.0.0.1` means too.

Finally close the foreground connector and notice what still works locally. Set it up as a managed service with access to the right config and credentials before relying on it after a reboot. That's my bar for adding the next app: I know which part I just broke, and I can still get to the dashboard without it.
