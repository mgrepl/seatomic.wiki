## Motivation

### Why?

With the current SELinux Targeted policy on Atomic Hosts, we identify the following user stories

**_As an Atomic User, I expect that atomic upgrades on my Atomic Hosts are not failing because of SELinux policy issues._**

We mention _"unknown types"_ scenario as a result of broken Atomic Host upgrades. It happens if a new policy that adds types is downloaded as a part of an updated tree commit but the old policy is still used. It mostly happens due to a complexity of the current SELinux Fedora/RHEL policies which needs to reflect all Fedora/RHEL workstation/server platform requirements and is updated very often.

**As a container developer, I would like to set _NO_NEW_PRIVS_ to docker so that I have secure transitions.**

To have secure transitions in docker, NO_NEW_PRIVS is used. It means typebounds are used in the policy. Child processes are bounded to parents and these child processes cannot have more permissions than its bounding domain (the parent). The current policy language is not design to support subsets and handling them with the current large policy becomes almost unreal.


These two stories are about a **complex policy** vs. a **lightweight policy**, reflecting real requirements of Atomic Host platform - containers and services around containers.

 * https://bugzilla.redhat.com/show_bug.cgi?id=1309075
 * https://bugzilla.redhat.com/show_bug.cgi?id=1197553
 * https://bugzilla.redhat.com/show_bug.cgi?id=1265406

**_As a container user I would like to deliver a security policy with my containerized application so that it is independently contained by default._**

Either I need to use the default types provided by the policy or I need to create the policy from the scratch which requires deeper SELinux knowledge. I expect some sample sets provided by the policy to be used to generate basic rules for my custom policy.

**_As a Atomic user I would like to do factory reset so that I can roll back my security policy changes and get back a default system setup._**

System defaults and admin customizations are separated and only admin customizations are deleted. With the current SELinux userspace, all SELinux Targeted policy defaults are located in /var/lib/selinux together with admin customizations. If a factory reset happens then both defaults and customizations are deleted instead of defaults only.

 * https://bugzilla.redhat.com/show_bug.cgi?id=1290659

### What?

By seatomic, **the first three** stories will be **addressed** and seatomic will help with the last story where we will minimize choices to make customizations.

### How?

A new lightweight policy will 

1. reduce process/file types
2. reduce policy rules
3. reduce booleans
4. provide basic set of rules for custom container policies

## Goals and Benefitfs

### Goals

The goal of seatomic is provide

 * new **lightweight security policy** written in CIL for Fedora Atomic Hosts enabling atomic upgrades on Atomic Hosts 
 * easy **way to deploy a policy for your containers**.

### Benefits

* performance improvements
 * **50-60%** speed up for policy load, rebuild policy, loading own custom policy

* created documentation with CIL practices
 
## Deliverables

Fedora 25 - selinux-policy-atomic.rpm

## Team

* SELinux team
* Atomic team

## Design philosophy

Key principles:
 * minimized system to the core services - systemd/journald/kernel/sshd/sssd
 * services around containers - docker/virt
 * provide default containers types and set of basic rules for custom containers policies
 * reduced communication channels on Atomic Hosts and between containers
 * [In discussion](https://github.com/mgrepl/seatomic/issues/1)
 * [In roadmap](https://github.com/mgrepl/seatomic/Roadmap)
