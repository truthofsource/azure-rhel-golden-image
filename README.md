# Building a RHEL Golden Image with Packer and Azure Compute Gallery

![Validate Terraform and Packer, then Build a version excluded from latest, then Boot the exact gallery version, then Verify the guest and remove test resources, then Promote the tested version](overview.svg)

[Editable diagram](overview.drawio)

## Business problem

When teams build Azure VMs from different marketplace images or older custom builds, servers can start with different packages, patch levels, and security settings. That makes it harder to troubleshoot problems or explain why one server passes a security check and another fails. A tested, versioned RHEL image gives teams a consistent starting point for new VMs and a known version to return to if a newer build causes problems.

## Tools used and what they do

| Tool | Role |
| --- | --- |
| Terraform | Defines the Azure infrastructure supporting the build. |
| Packer | Builds and provisions the RHEL candidate image. |
| Azure Compute Gallery | Stores the version and controls whether it is eligible for latest selection. |
| Azure Run Command | Reads settings inside the newly booted VM. |

## Build your own

1. **Prepare a gallery and definition.** Select the region, base RHEL image and VM sizes your consumers will use. Check quota and disk-controller compatibility before allocating the builder.
2. **Build a candidate.** Validate Terraform and the Packer template, then build a uniquely versioned candidate excluded from latest. Record its full gallery version ID.
3. **Boot that version.** Create a temporary VM using the recorded version ID and a fresh administrator SSH key. Wait for guest initialization and check the kernel, SELinux, firewall, audit rules and effective SSH settings.
4. **Verify a fresh machine.** Confirm the build account is absent and the new VM has its own machine identity and SSH host keys. Save the results and remove the temporary test disks, VM and network resources.
5. **Promote.** Make the verified version eligible for `latest` and read back its promotion flag, region and replica count. Existing VMs were outside this promotion test. Consumers that require a predictable rollout can continue referencing an explicit version.

## Proof it worked

The gallery definition did not advertise NVMe. The same candidate booted on a SCSI-compatible VM, passed the guest checks and became eligible for latest after cleanup. Azure Run Command verified RHEL 9.9, the newest installed kernel, cloud-init and administrator key provisioning. The machine ID and SSH host identity differed from the builder. The final inventory showed one regional replica. The recorded build ran from a workstation.

## Troubleshooting, scaling and production use

If validation succeeds but boot fails, compare the disk controllers supported by the definition and target VM size before rebuilding the image. For wider use, test representative VM families, replicate only to required regions and retain the previous known-good version until consumers have passed their application checks. Budget for gallery replicas and temporary test compute separately.

## Cleanup

Remove temporary builders and test resources, then check the gallery independently. Retain versions that deployments or rollback procedures still reference.
