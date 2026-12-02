# Multi-Site High Availability Platform — Claude Code Prompt

This repository contains the master instructions for Claude Code to build a university System and Security Administration project.

## Assignment topic

**Part 1: Build a Multi-Site, Fully Automated, Highly Available Platform**

Goal: Create a resilient multi-site network and a Kubernetes-based platform that is deployed and rebuilt entirely from code.

## Use this prompt

1. Open Ubuntu Terminal in the VMware Ubuntu environment.
2. Start Claude Code.
3. Give Claude Code this repository URL:
   https://github.com/nafeesanaveed00/aegis-multi-site-ha-infrastructure
4. Ask Claude: **"Read PROJECT_INSTRUCTIONS.md completely and follow it. First inspect my Ubuntu/VMware environment, then build, test, document and publish the complete project as instructed. Do not stop after planning."**
5. Allow it to inspect your environment. Review any request involving destructive changes, passwords, network lockout or VMware VM deletion.

## Main instructions

See [PROJECT_INSTRUCTIONS.md](PROJECT_INSTRUCTIONS.md).

## Important

The prompt requires a resource-aware design. Two sites running on one VMware host are a simulation, not physically independent data centres. Claude must document this honestly and must not claim tests passed unless it actually ran them.
