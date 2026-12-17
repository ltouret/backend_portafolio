---
title: Inception of Things
summary: Kubernetes from the ground up, built as a pair. Vagrant VMs joined into a K3s cluster, apps behind Traefik with HTTPS, and GitOps deployments with ArgoCD.
stack: [Kubernetes, K3s, K3d, Vagrant, ArgoCD, GitLab, Helm, Traefik, Docker, Bash]
date: 2025-06-04
repo: https://github.com/frdescam/inception-of-things
featured: true
---

## What it is

A 42 school project about cloud infrastructure, done as a pair. It's split into parts, each standing on its own: a two-node cluster on VMs, apps behind an ingress, continuous deployment with ArgoCD, and a bonus that adds GitLab to the cluster. Each part comes up with one command, and an install script per part sets up the host it runs on, a Debian machine.

## Mostly a problem of order

Most of the work turned out to be waiting for things to be ready, then doing them in the right order.

In part 1, Vagrant brings up two Alpine VMs, a K3s server and an agent. The agent can't join until it has the server's token, and the token only exists once K3s has started. The server's provisioning script waits for the token file, then drops it in a folder both VMs share. The agent reads it, joins, and deletes it. A trigger on the host generates an SSH key before the VMs boot, so every node gets the same key from the start.

Part 2 hit the same problem inside Kubernetes. The HTTP-to-HTTPS redirect is a Traefik `Middleware`, a custom resource, and applying it before K3s has installed Traefik's resource definitions fails. The deploy script now waits until the API server knows that type before it applies the ingress.

## Part 2: three apps, one IP

Three apps share one address and are routed by hostname: `app1.com`, `app2.com`, and everything else goes to `app3`. All plain HTTP is redirected to HTTPS. App 1 is built from our own Dockerfile and loaded straight into K3s's container runtime, so the cluster runs it without a registry.

## Part 3 and the bonus: GitOps

Part 3 swaps the VMs for K3d, which runs K3s inside Docker, and installs ArgoCD. ArgoCD watches a separate config repo with automatic sync, pruning and self-heal, so changing the image tag in that repo is a deployment.

The bonus installs GitLab into its own K3d cluster with Helm. GitLab's chart brings its own ingress controller, so the script removes K3s's Traefik to give it ports 80 and 443.
