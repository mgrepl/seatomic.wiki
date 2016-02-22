## Action items

1. Update seatomic Motivation wiki page (_in progress_)
2. Describe needs for SELinux userspace changes and create a branch on https://github.com/fedora-selinux/selinux with TODOS
 * research for splitting of defaults and customizations 
 * consult with usptream this research 
 * find a way how and when to rebuild the policy on Atomic Hosts to apply customizations
3. Create a roadmap for seatomic (_in progress_)

## Roadmap

**1. The basic minimal policy written in CIL.**
 * Generate kernel's minimal policy using scripts/selinux/mdp
 * Implement fixes for the script to apply CIL policy language
 * Compile and install this base kernel's minimal policy

**2. Consult findings from the basic minimal policy and review of design.**

**3. Apply consulted and reviewed design in the base configuration seatomic policy files.**

**4. Create seatomic policies.**

**5. seatomic policy shipped by Atomic.**