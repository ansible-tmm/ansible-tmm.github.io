---
title: What to know before you install or upgrade to Red Hat Ansible Automation Platform
  2.6
slug: installation-and-upgrade-guide-ansible-automation-platform-26
authors:
- slug: leonardo-gallego
  name: Leonardo Gallego
published: '2025-10-13'
updated: '2026-10-20'
source: redhat
source_url: https://www.redhat.com/en/blog/installation-and-upgrade-guide-ansible-automation-platform-26
description: 'Upgrade Ansible Automation Platform 2.6: Learn how to install and upgrade
  on Red Hat Enterprise Linux, OpenShift, and more'
topics:
- Automation
read_time_minutes: 4
synced_at: '2026-12-02T12:49:23Z'
---

<!-- blog-enrichment:start -->

> [!callout type=summary]
> **Summary:** Upgrade Ansible Automation Platform 2.6: Learn how to install and upgrade on Red Hat Enterprise Linux, OpenShift, and more

> [!toc]
> **On this page**
>
> - [New installations of Ansible Automation Platform 2.6](#new-installations-of-ansible-automation-platform-26)
> - [Installing on RHEL](#installing-on-rhel)
> - [Installing on Red Hat OpenShift](#installing-on-red-hat-openshift)
> - [Upgrade and migration paths to Ansible Automation Platform 2.6](#upgrade-and-migration-paths-to-ansible-automation-platform-26)
> - [Upgrading from Ansible Automation Platform 2.4 to 2.6](#upgrading-from-ansible-automation-platform-24-to-26)
> - [Upgrading from Ansible Automation Platform 2.5 to 2.6](#upgrading-from-ansible-automation-platform-25-to-26)
> - [Additional resources](#additional-resources)

<!-- blog-enrichment:end -->

---

Red Hat Ansible Automation Platform 2.6 introduces powerful capabilities for managing, scaling, and deploying automation across your enterprise. Whether you're a new user planning your first deployment or an existing customer upgrading from a previous version, understanding the available installation and upgrade methods is critical. This guide provides a high-level overview of the supported paths to Ansible Automation Platform 2.6.

## New installations of Ansible Automation Platform 2.6

Ansible Automation Platform offers flexible installation methods to suit your infrastructure, with support for deployments on Red Hat Enterprise Linux (RHEL) and Red Hat OpenShift.

## Installing on RHEL

On RHEL, there are two primary methods for deploying Ansible Automation Platform, though one of the options is deprecated.

### RHEL containerized installation (recommended)

Containerized installations are the recommended approach for new installations and deployments on RHEL. The Ansible Automation Platform 2.6 containerized installer requires either RHEL 9 or RHEL 10.  [Read the documentation to learn more.](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.6/html/containerized_installation/aap-containerized-installation)

### RHEL RPM installation (deprecated)

The Ansible Automation Platform 2.6 RPM-based install is only available on RHEL 9. We suggest using the RHEL RPM install method only for specific upgrade scenarios, not for net new installations.  [Read the documentation to learn more.](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.6/html-single/rpm_installation/index)

When we released Ansible Automation Platform 2.5, we announced that the RPM install method was being deprecated. 2.6 will be the last version with an RPM installer and will only be available for RHEL 9. There will be no RPM-based installer for RHEL 8 or RHEL 10. Ansible Automation Platform  2.7 will not include the RPM installer for any version of RHEL. [Learn more](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.6/html-single/release_notes/index#rpm_installation).

> [!callout type=tmm label="TMM resource" title="Workshops and Labs" url="https://labs.demoredhat.com/" cta="Launch a lab"]
> Launch guided lab environments for Ansible and Red Hat technologies.

## Installing on Red Hat OpenShift

For cloud-native and Kubernetes environments, the supported method is the operator-based installation on Red Hat OpenShift Container Platform. This is the recommended path for new installations due to its benefits in simplified maintenance and enterprise scalability.  [Learn more.](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.6/html-single/installing_on_openshift_container_platform/index)

## Upgrade and migration paths to Ansible Automation Platform 2.6

It's important to understand the difference between an upgrade and a migration.

- **Upgrades** occur when changing the Ansible Automation Platform software version in use (for example, upgrading from 2.5 to 2.6)
- **Migrations** involve changing the installation type (for example, moving from RPM to containerized) or the underlying RHEL major version (from RHEL 8 to RHEL 9, for instance). This option requires a backup and restore procedure.

Red Hat supports upgrades to Ansible Automation Platform 2.6 from existing 2.4 and 2.5 deployments. Depending on your current installation's deployment type, some scenarios may require a migration before upgrading to 2.6.

Read the following [upgrade planning guide](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.6/html-single/planning_your_upgrade/index) to learn about new infrastructure requirements, how to handle user and authentication data, and to get guidance on various deployment scenarios to help you successfully plan your upgrade.

### Deployment type migrations: Moving between RPM, container, and operator

The RPM installation method, deprecated since Ansible Automation Platform 2.5 in 2024, will no longer be available in the future 2.7 release. Consequently, users currently relying on an RPM deployment eventually need to migrate to a different installation method (either RHEL containerized or the OpenShift Operator). This is an important consideration when upgrading.

If you plan to change your installation type—for example, moving from an RPM-based deployment to a container-based deployment on RHEL—then you must perform this migration only between deployments running the same major Ansible Automation Platform version. For example, if you're running 2.6 RPM then you must migrate to 2.6 Containerized.

### Migrating Ansible Automation Platform across RHEL versions

When running Ansible Automation Platform 2.4 or 2.5 on RHEL 8, an operating system migration is required because there is no direct upgrade available. The recommended path for this is to migrate to a new install of Ansible Automation Platform on RHEL 9.

Doing a LEAPP in-place upgrade of RHEL 8 is not supported.

The core process involves [migrating](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.6/html/planning_your_upgrade/upgrade-support-matrix#upgrade-scenarios-rpm) Ansible Automation Platform from RHEL 8 using the installation setup script and restoring it on the target RHEL 9 system, then running the 2.6 installer on RHEL 9 to [upgrade](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.6/html-single/rpm_upgrade/index).

Suppose you're migrating from Ansible Automation Platform 2.5 on a RHEL 8 instance called  rhel8-aap-instance to a RHEL 9 instance called rhel9-aap-instance. Here's an example workflow:

1. Backup Ansible Automation Platform 2.5 data on rhel8-aap-instance.
2. Install your new RHEL 9 server (rhel9-aap-instance) and Ansible Automation Platform 2.5.
3. Migrate data (backup and restore) from rhel8-aap-instance to rhel9-aap-instance.
4. Upgrade rhel9-aap-instance from Ansible Automation Platform 2.5 to 2.6 RPM.

### Migrating across PostgreSQL versions

PostgreSQL databases managed by the Ansible Automation Platform installer get upgraded to PostgreSQL 15 automatically.

A strict requirement for a successful upgrade to Ansible Automation Platform 2.6 is that the PostgreSQL database must be running versions 15, 16, or 17. If your current environment is currently using an external PostgreSQL 13 or earlier database, then you must upgrade to version 15, 16, or 17 before attempting an upgrade to Ansible Automation Platform 2.6.  Red Hat recommends using PostgreSQL 15 whenever possible.

> [!callout type=tmm label="TMM resource" title="Kubernetes automation content" url="/blog/creating-kubernetes-dynamic-inventories-with-kubernetes.core-modules/" cta="Read the guide"]
> Collections, inventories, and patterns from the Ansible TMM team.

## Upgrading from Ansible Automation Platform 2.4 to 2.6

This path spans two major versions, and skips the middle step of upgrading to 2.5. You can upgrade directly from Ansible Automation Platform 2.4 to 2.6 when your current install is based on RPM on RHEL 9 or OpenShift. [Read the release notes to learn more.](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.6/html-single/release_notes/index#upgrade_paths)

|  |  |  |  |
| --- | --- | --- | --- |
|  | To AAP 2.6 RPM on RHEL 9 | To AAP 2.6 container on  RHEL 9 / RHEL 10 | To AAP 2.6 OCP operator |
| From AAP 2.4 RPM on RHEL 8 | Migrate | Migrate | Migrate |
| From AAP 2.4 RPM on RHEL 9 | Upgrade | Migrate | Migrate |
| From AAP 2.4 OCP operator | N/A | N/A | Upgrade |

## Upgrading from Ansible Automation Platform 2.5 to 2.6

If your current Ansible Automation Platform 2.5 install is running on RHEL 9 or RHEL 10, upgrading to Ansible Automation Platform 2.6 is a direct, major version upgrade and is supported while keeping the same installation method of Ansible Automation Platform 2.5.

If your current Ansible Automation Platform 2.5 install is running on RHEL 8, then a direct upgrade to Ansible Automation Platform 2.6 is not possible and you must migrate Ansible Automation Platform to a new RHEL install before upgrading Ansible Automation Platform.

If your current Ansible Automation Platform 2.5 install is running on OCP, then a direct upgrade to Ansible Automation Platform 2.6 is available.

[Read the documentation to learn more about supported upgrade paths](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.6/html-single/release_notes/index#upgrade_paths).

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
|  | To AAP 2.6 RPM on RHEL 9 | To AAP 2.6 container on RHEL 9 | To AAP 2.6 container on RHEL 10 | To AAP 2.6 OCP operator |
| From AAP 2.5 RPM on RHEL 8 | Migrate | Migrate | Migrate | Migrate |
| From AAP 2.5 RPM on RHEL 9 | Upgrade | Migrate | Migrate | Migrate |
| From AAP 2.5 container on RHEL 9 | N/A | Upgrade | Migrate | Migrate |
| From AAP 2.5 container on RHEL 10 | N/A | N/A | Upgrade | Migrate |
| From AAP 2.5 OCP operator | N/A | N/A | N/A | Upgrade |

## Additional resources

Upgrading to Ansible Automation Platform 2.6 represents a significant step forward, with a host of streamlined features and crucial performance enhancements. Upgrading or migrating now enables your organization to leverage new security patches, improved stability, and the latest features and functionality designed to help your entire team be more productive and effective.

Learn more about Ansible Automation Platform 2.6:

- **Release announcement**: [What's new with Ansible Automation Platform 2.6](https://www.redhat.com/en/blog/whats-new-in-ansible-automation-platform-2.6)
- **Release notes**: [Ansible Automation Platform 2.6](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.6/html-single/release_notes/index)
- **Video**: [What's new with Ansible Automation Platform 2.6](https://youtu.be/aHw2qyD9NOY?si=ykUVQhreMtEsGNWu)
- **Documentation**: [Ansible Automation Platform 2.6](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.6/html-single/release_notes/index#platform-introduction)

---

[![Leonardo Gallego](https://www.redhat.com/rhdc/managed-files/styles/media_thumbnail/private/avatar-leonardo-gallego%20-%20Leonardo%20Gallego.jpeg?itok=UpbnUshX)](https://www.redhat.com/en/authors/leonardo-gallego)

[### Leonardo Gallego

Senior Technical Marketing Manager](https://www.redhat.com/en/authors/leonardo-gallego)

Leonardo is a Senior Technical Marketing Manager at Red Hat. He drives the adoption of Ansible by developing and promoting technical content, including hands-on workshops, meetups and upstream collaboration. He has been an Open Source enthusiast and professional for over 20 years. He is a Red Hat Certified Engineer and Specialist in Advanced Ansible Automation.

:host{display:inline-flex;position:relative;z-index:0;align-items:center;max-width:max-content;border-radius:var(--rh-border-radius-default,3px)}::slotted(:is(a,button,input)),a{vertical-align:middle!important;word-break:break-word!important;white-space:normal!important;display:inline!important;color:inherit!important;font-family:inherit!important;font-size:inherit!important;font-weight:inherit!important;line-height:inherit!important;text-decoration:var(--\_text-decoration)!important;text-underline-offset:var(--\_text-underline-offset)!important;z-index:2!important}::slotted(a):after,a:after{display:block;content:"";position:absolute;inset:0;z-index:3}::slotted(button),::slotted(input){background-color:initial;border:none;margin:0;padding:0;text-align:left}#container{position:relative;white-space:var(--\_rh-cta-white-space,nowrap);color:var(--\_color);font-family:var(--rh-font-family-heading,RedHatDisplay,"Red Hat Display",Helvetica,Arial,sans-serif);font-size:var(--rh-font-size-body-text-lg,1.125rem);font-weight:var(--rh-font-weight-heading-bold,700);line-height:var(--rh-line-height-body-text,1.5);background-color:var(--\_background-color);border-color:var(--\_border-color,#0000);border-radius:var(--rh-border-radius-default,3px);border-width:var(--rh-border-width-sm,1px);--\_icon-size:var(--rh-icon-size,var(--rh-font-size-body-text-lg,1.125rem))}#container:has(rh-icon){padding-inline-end:calc(var(--rh-icon-size) + var(--rh-space-md, 8px) + 2px)}#container{--rh-color-surface:var(--\_background-color)!important;--\_arrow-size:13px;--\_rh-icon-plus-padding:calc(5px + var(--rh-icon-size))}:dir(rtl){text-align:right}rh-icon{vertical-align:middle;margin-inline-start:var(--rh-space-md,8px);display:inline-block;fill:currentcolor;translate:0 0;transition:translate var(--\_trans);--\_trans:var(--rh-animation-speed,0.3s) var(--rh-animation-timing,cubic-bezier(0.465,0.183,0.153,0.946))}#container:dir(rtl) rh-icon{rotate:180deg}::slotted(:focus),:host(:is(:focus,:focus-within)) ::slotted(:is(a,button,input)),a:focus,a:focus-within{outline:none!important}:host(:is(:focus,:focus-within)){outline:var(--rh-border-width-md,2px) solid var(--rh-cta-focus-container-outline-color,var(--rh-cta-focus-outline-color));outline-offset:2px}:host(:is(:focus,:focus-within)) #container{--\_background-color:var(--rh-cta-focus-background-color);--\_color:var(--\_focus-color);--\_text-decoration:var(--rh-cta-focus-text-decoration,var(--\_focus-text-decoration));--\_text-underline-offset:var(--rh-cta-focus-text-underline-offset,var(--rh-cta-hover-text-underline-offset));border-color:var(--\_focus-border-color);background-color:var(--\_focus-container-background-color,var(--\_focus-background-color));color:var(--rh-cta-focus-color,var(--\_color));outline:var(--rh-border-width-sm,1px) solid var(--\_focus-inner-border-color);outline-offset:-3px}:host(:hover) #container{color:var(--\_hover-color);border-color:var(--\_hover-border-color);background-color:var(--rh-cta-hover-background-color,var(--\_hover-background-color));--\_text-decoration:var(--rh-cta-hover-text-decoration,var(--\_hover-text-decoration));--\_text-underline-offset:var(--rh-cta-hover-text-underline-offset)}:host(:hover) #container rh-icon{translate:3px 0}:host(:hover) #container:dir(rtl) rh-icon{translate:-3px 0}:host(:active) #container{background-color:var(--\_background-color);color:var(--\_active-color);--\_background-color:var(--rh-cta-background-color,var(--rh-cta-active-container-background-color,var(--rh-cta-active-background-color)));outline:var(--rh-border-width-sm,1px) solid var(--\_active-inner-border-color);outline-offset:-3px}:host([variant]) #container{font-size:var(--rh-font-size-body-text-md,1rem);border-radius:var(--rh-border-radius-default,3px);border-width:var(--rh-border-width-sm,1px);padding-inline:var(--rh-space-2xl,32px);padding-block:var(--rh-space-lg,16px)}:is(:host([variant]) #container) ::slotted(:is(a,button,input)),:is(:host([variant]) #container) a{display:inline-flex!important;text-align:center!important}.icon:is(:host([variant]) #container) ::slotted(:is(a,button,input)),.icon:is(:host([variant]) #container) a{display:inline!important}.icon:is(:host([variant]) #container) rh-icon{margin-inline-start:var(--rh-space-md,8px)}.svg:is(:host([variant]) #container) ::slotted(:is(a,button,input)),.svg:is(:host([variant]) #container) a{--\_arrow-plus-padding:calc(var(--rh-space-md, 8px) + var(--\_arrow-size));padding-inline-end:calc(var(--\_arrow-plus-padding) + var(--rh-space-xl, 24px))!important}:is(:host([variant$=ary]) #container) ::slotted(:is(a,button,input)),:is(:host([variant$=ary]) #container) a{font-size:var(--rh-cta-font-size-priority,var(--rh-font-size-body-text-md,1rem))}:host(:not([variant])) #container{--\_background-color:var(--rh-cta-background-color,#0000);--\_border-color:var(--rh-cta-border-color,#0000);--\_color:var(--rh-cta-color,var(--rh-color-interactive-primary-default));--\_hover-background-color:var(--rh-cta-hover-background-color,#0000);--\_hover-border-color:var(--rh-cta-hover-border-color,#0000);--\_hover-color:var(--rh-cta-hover-color,var(--rh-color-interactive-primary-hover));--\_hover-text-decoration:var(--rh-cta-hover-text-decoration,none);--\_focus-background-color:var(--rh-cta-focus-background-color,#0000);--\_focus-container-background-color:light-dark(var(--rh-cta-focus-container-background-color,#0066cc1a),var(--rh-cta-focus-container-background-color,#73bcf740));--\_focus-border-color:var(--rh-cta-focus-border-color,#0000);--\_focus-color:var(--rh-cta-focus-color,var(--rh-color-interactive-primary-default));--\_focus-inner-border-color:var(--rh-cta-focus-inner-border-color,#0000);--\_focus-text-decoration:var(--rh-cta-focus-text-decoration,none);--\_active-container-background-color:light-dark(var(--rh-cta-active-container-background-color,#0066cc1a),var(--rh-cta-active-container-background-color,#73bcf740));--\_active-inner-border-color:var(--rh-cta-active-inner-border-color,#0000);--\_active-text-decoration:var(--rh-cta-active-text-decoration,none)}:host([variant=primary]) #container{border-style:solid;--\_background-color:var(--rh-cta-background-color,var(--rh-color-brand-red));--\_border-color:var(--rh-cta-border-color,var(--rh-color-brand-red));--\_color:var(--rh-cta-color,var(--rh-color-text-primary-on-dark,#fff));--\_active-color:var(--rh-cta-color,var(--rh-color-text-primary-on-dark,#fff));--\_hover-background-color:var(--rh-cta-hover-background-color,var(--rh-color-brand-red-dark,#a60000));--\_hover-border-color:var(--rh-cta-hover-border-color,var(--rh-color-brand-red-dark,#a60000));--\_hover-color:var(--rh-cta-hover-color,var(--rh-color-text-primary-on-dark,#fff));--\_focus-background-color:var(--rh-cta-focus-background-color,var(--rh-color-brand-red-dark,#a60000));--\_focus-border-color:var(--rh-cta-focus-border-color,var(--rh-color-brand-red-dark,#a60000));--\_focus-color:var(--rh-cta-focus-color,var(--rh-color-text-primary-on-dark,#fff))!important;--\_focus-inner-border-color:var(--rh-cta-focus-inner-border-color,var(--rh-color-text-primary-on-dark,#fff));--\_focus-text-decoration:var(--rh-cta-focus-text-decoration,none);--\_active-background-color:var(--rh-cta-active-background-color,var(--rh-color-brand-red-dark,#a60000));--\_active-inner-border-color:var(--rh-cta-active-inner-border-color,var(--rh-color-text-primary-on-dark,#fff))}:host([variant=secondary]) #container{border-style:solid;--\_background-color:var(--rh-cta-background-color,#0000);--\_border-color:var(--rh-cta-border-color,var(--rh-color-border-strong));--\_color:light-dark(var(--rh-cta-color,var(--rh-color-text-primary-on-light,#151515)),var(--rh-cta-color,var(--rh-color-text-primary-on-dark,#fff)));--\_hover-background-color:light-dark(var(--rh-cta-hover-background-color,var(--rh-color-surface-darkest,#151515)),var(--rh-cta-hover-background-color,var(--rh-color-surface-lightest,#fff)));--\_hover-border-color:var(--rh-cta-hover-border-color,var(--rh-color-border-strong));--\_hover-color:light-dark(var(--rh-cta-hover-color,var(--rh-color-text-primary-on-dark,#fff)),var(--rh-cta-hover-color,var(--rh-color-text-primary-on-light,#151515)));--\_focus-background-color:light-dark(var(--rh-cta-focus-background-color,var(--rh-color-surface-lighter,#f2f2f2)),var(--rh-cta-focus-background-color,var(--rh-color-surface-dark,#383838)));--\_focus-border-color:var(--rh-cta-focus-border-color,var(--rh-color-border-strong));--\_focus-color:var(--rh-color-text-primary);--\_focus-inner-border-color:var(--rh-cta-focus-inner-border-color,var(--rh-color-border-strong));--\_focus-text-decoration:var(--rh-cta-focus-text-decoration,none);--\_active-color:var(--rh-cta-active-color,var(--rh-color-text-primary));--\_active-background-color:light-dark(var(--rh-cta-active-background-color,var(--rh-color-border-strong)),var(--rh-cta-active-background-color,var(--rh-color-surface-lightest,#fff)));--\_active-inner-border-color:light-dark(var(--rh-cta-active-inner-border-color,var(--rh-color-surface-light,#e0e0e0)),var(--rh-cta-active-inner-border-color,var(--rh-color-border-strong-on-light,#151515)))}:host([variant=brick]){display:inline-block!important;max-width:100%;width:100%}:host([variant=brick]) #container{border-style:solid;font-family:var(--rh-font-family-body-text,RedHatText,"Red Hat Text",Helvetica,Arial,sans-serif);font-weight:var(--rh-font-weight-body-text-regular,400);display:flex;flex-flow:row wrap;gap:var(--rh-space-md,8px);justify-content:center;align-items:center;--\_background-color:var(--rh-cta-background-color,#0000);--\_border-color:var(--rh-cta-border-color,var(--rh-color-border-subtle));--\_color:var(--rh-cta-color,var(--rh-color-interactive-primary-default));--\_hover-background-color:light-dark(var(--rh-cta-hover-background-color,var(--rh-color-surface-lighter,#f2f2f2)),var(--rh-cta-hover-background-color,var(--rh-color-surface-darker,#1f1f1f)));--\_hover-border-color:var(--rh-cta-hover-border-color,var(--rh-color-border-subtle));--\_hover-color:var(--rh-cta-hover-color,var(--rh-color-interactive-primary-hover));--\_hover-text-decoration:light-dark(var(--rh-cta-hover-text-decoration,none),var(--rh-cta-hover-text-decoration,underline));--\_focus-color:var(--rh-cta-focus-color,var(--rh-color-interactive-primary-default));--\_focus-border-color:var(--rh-cta-focus-border-color,var(--rh-color-border-subtle));--\_focus-inner-border-color:var(--rh-cta-focus-inner-border-color,var(--rh-color-border-subtle));--\_focus-text-decoration:light-dark(var(--rh-cta-focus-text-decoration,none),var(--rh-cta-focus-text-decoration,none));--\_active-background-color:light-dark(var(--rh-cta-active-background-color,var(--rh-color-surface-lighter,#f2f2f2)),var(--rh-cta-active-background-color,var(--rh-color-surface-darker,#1f1f1f)));--\_active-inner-border-color:var(--rh-cta-active-inner-border-color,var(--rh-color-border-subtle));--\_active-text-decoration:light-dark(var(--rh-cta-active-text-decoration,none),var(--rh-cta-active-text-decoration,underline))}.icon:is(:host([variant=brick]) #container) rh-icon{margin-inline:0}@supports not (translate:0 0){rh-icon{transform:translate(0);transition:transform var(--\_trans)}#container:dir(rtl) rh-icon{transform:translate(0) rotate(180deg)}:host(:hover) #container rh-icon{transform:translate(3px)}:host(:hover) #container:dir(rtl) rh-icon{transform:translate(-3px) rotate(180deg)}}:host{line-height:0;aspect-ratio:1/1;display:inline-flex;place-content:center}#container{display:contents}svg{width:var(--rh-icon-size,var(--rh-size-icon-01,16px));fill:currentcolor;aspect-ratio:1/1}.standard svg{width:var(--rh-icon-size,var(--rh-size-icon-04,40px))}.microns svg{min-width:8px;max-width:12px;width:var(--rh-icon-size,12px)}[More from this author](https://www.redhat.com/en/authors/leonardo-gallego)

<!-- blog-enrichment:related -->

> [!related]
> **More from the team**
>
> - [Moving Lightwell patches into production by orchestrating the release lifecycle](/blog/moving-lightwell-patches-production-orchestrating-release-lifecycle/)
> - [Automate security risk management across enterprise IT operations](/blog/automate-security-risk-management-across-enterprise-it-operations/)
> - [Automating Microsoft Endpoint Configuration Manager with Red Hat Ansible Automation Platform](/blog/automating-microsoft-endpoint-configuration-manager-red-hat-ansible-automation-platform/)

<!-- blog-enrichment:related-end -->
