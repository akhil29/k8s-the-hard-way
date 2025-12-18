# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a clone of Kelsey Hightower's "Kubernetes The Hard Way" tutorial - a hands-on guide for learning Kubernetes by manually bootstrapping a cluster from scratch. The tutorial is optimized for learning, not production use.

## Cluster Architecture

The tutorial sets up a 4-machine cluster:
- **jumpbox**: Administration host for running commands
- **server**: Single control plane node (etcd + API server + controller manager + scheduler)
- **node-0, node-1**: Worker nodes running kubelet, kube-proxy, and containerd

All machines run Debian 12 (bookworm) and must be on the same network.

## Tutorial Progression (docs/)

Follow the labs in numbered order:
1. Prerequisites (machine requirements)
2. Jumpbox setup (install tools, download binaries)
3. Compute resources (machines.txt, SSH keys, hostnames)
4. Certificate Authority (TLS certs with OpenSSL)
5. Kubernetes config files (kubeconfig generation)
6. Data encryption keys
7. Bootstrap etcd
8. Bootstrap control plane
9. Bootstrap workers
10. Configure kubectl
11. Pod network routes
12. Smoke test
13. Cleanup

## Key Files

- `machines.txt` - User-created file with IP, FQDN, hostname, pod subnet per machine
- `ca.conf` - OpenSSL configuration for certificate generation
- `downloads-{amd64,arm64}.txt` - Binary download URLs by architecture
- `configs/` - YAML configs for kubelet, kube-proxy, kube-scheduler, encryption
- `units/` - systemd service files for all components

## Component Versions

- Kubernetes v1.32.x
- containerd v2.1.x
- CNI plugins v1.6.x
- etcd v3.6.x
