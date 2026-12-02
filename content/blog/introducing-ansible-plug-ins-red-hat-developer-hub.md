---
title: Introducing Ansible plug-ins for Red Hat Developer Hub
slug: introducing-ansible-plug-ins-red-hat-developer-hub
authors:
- slug: anshul-behl
  name: Anshul Behl
published: '2024-07-24'
updated: '2026-10-08'
source: redhat
source_url: https://www.redhat.com/en/blog/introducing-ansible-plug-ins-red-hat-developer-hub
description: Discover Ansible plug-ins for Red Hat Developer Hub, a branded internal
  developer portal, purpose-built for automation content creation.
topics:
- Automation
- Developer productivity
read_time_minutes: 3
synced_at: '2026-12-02T12:49:23Z'
---

<!-- blog-enrichment:start -->

> [!callout type=summary]
> **Summary:** Discover Ansible plug-ins for Red Hat Developer Hub, a branded internal developer portal, purpose-built for automation content creation.

> [!toc]
> **On this page**
>
> - [Who benefits from Ansible plug-ins for Red Hat Developer Hub?](#who-benefits-from-ansible-plug-ins-for-red-hat-developer-hub)
> - [Addressing core organizational challenges](#addressing-core-organizational-challenges)
> - [Key Features](#key-features)
> - [How to get started](#how-to-get-started)

<!-- blog-enrichment:end -->

---

In today’s fast-paced IT landscape, streamlining automation development workflows is paramount. The Red Hat Developer Hub offers an innovative framework for building internal developer portals (IDPs), providing a unified experience that reduces cognitive load and significantly boosts developer productivity.

Today we're announcing the technical preview of Ansible plug-ins for Red Hat Developer Hub, an integration of Ansible Automation Platform with Developer Hub. These plug-ins herald a new era for Ansible users by enabling a seamless, efficient and powerful automation platform experience for [automation developers](https://developers.redhat.com/articles/2024/06/13/demystifying-role-automation-developer-its-not-what-you-think). This union provides a comprehensive platform that offers self-service workflows, guided enablement and standardized best practices, enabling a robust Community of Practice (COP) for automation in your organization.

## Who benefits from Ansible plug-ins for Red Hat Developer Hub?

### Automation Beginners

Getting started with Ansible can be challenging. You need to grasp various concepts such as YAML, source control, testing and integrated development environments (IDEs). The Ansible plug-ins for Red Hat Developer Hub help address these challenges by providing a centralized UI that collates a curated list of  learning paths, push-button Ansible content creation and more to make onboarding smoother and more intuitive. You can quickly discover existing Ansible content and align with your organizational policies, thus accelerating your journey from novice to proficient.

### Experienced automation developers

Automation specialists and domain experts, who often act on behalf of their organizations, will find immense value in this integration. They need their automation to be easily discoverable, distributable and consistently executable across the organization. Ansible plug-ins for Red Hat Developer Hub help reduce the need to switch between multiple tools, thereby saving time and enhancing the quality of the Ansible content created. This helps standardize and adhere automation to best practices, including  CI/CD and testing, and promotes a consistent approach to automation across the enterprise.

## Addressing core organizational challenges

### Improving time-to-value

One of the principal challenges customers face with automation is realizing time-to-value as quickly as possible. Success with automation hinges on the effective creation of content such as playbooks, roles and collections, then standardizing and sharing this content across different teams. Ansible plug-ins for Red Hat Developer Hub delivers a platform engineering approach to creating, managing and scaling quality Ansible content beyond an individual user to the entire IT organization.

### Streamlining disparate tooling

Creating Ansible content often involves using various tools such as integrated development environments (IDEs) and Git, each with its own interface. The fragmented nature of these tools requires constant context switching, which can slow down development. Ansible plug-ins for Red Hat Developer Hub offer a centralized interface, bringing all necessary tools together. This assists in streamlining the development process and enables documentation that is consistent and easily accessible, reducing the time automation developers spend searching for information.

### Enhancing discoverability and reusability

Organizations often have a wealth of Ansible content that is purpose-built and tested for reuse. With this in mind, Developer Hub provides a centralized catalog that tracks ownership and metadata, making it easier for developers to find and reuse existing automation resources. This promotes the standardization of automation content and discourages the use of untested, one-off automation scripts.

> [!callout type=tmm label="TMM resource" title="Workshops and Labs" url="https://labs.demoredhat.com/" cta="Launch a lab"]
> Launch guided lab environments for Ansible and Red Hat technologies.

## Key Features

### Customized Ansible interface

The Developer Hub integration features a customized welcome page that offers an Ansible-first UI experience. This provides users with a dedicated space to access Ansible content, tutorials and best practices. The interface is tailored to meet the specific needs of Ansible users, making it easier for them to find and use the tools they need for automation.

[![Landing page of Ansible plug-ins for RHDH](https://www.redhat.com/rhdc/managed-files/image%201_1.png)](https://www.redhat.com/rhdc/managed-files/image%201_1.png)

*Landing page of Ansible plug-ins for RHDH*

### Seamless content creation

The solution includes Developer Hub software templates that facilitate a push-button experience for creating repositories to host Ansible Playbooks, roles and collections. These templates follow our recommended best practices, including testing, linting and support for Ansible execution environments. Users can generate new Ansible Git projects with an intuitive step-by-step UI workflow, and edit it directly with a Red Hat OpenShift Dev Spaces instance preconfigured with the Ansible development tools. (Note: OpenShift Dev Spaces is a separate, optional product and is not required to use the Ansible plug-ins for Red Hat Developer Hub.)

[![Embedded software templates for push-button Ansible creation experience.](https://www.redhat.com/rhdc/managed-files/image%202_1.png)](https://www.redhat.com/rhdc/managed-files/image%202_1.png)

*Embedded software templates for push-button Ansible creation experience.*

[![Linked directly to Ansible devs spaces.](https://www.redhat.com/rhdc/managed-files/image%203.png)](https://www.redhat.com/rhdc/managed-files/image%203.png)

*Linked directly to Ansible devs spaces.*

### Integrated pipelines

Pre-configured pipelines, deployed as part of the template repositories, help make your Ansible content consistent. Integrating ansible-lint, these pipelines automatically run upon any push to the repository, so that content adheres to best practices.

### Integrations with Ansible Automation Platform

The platform provides links to private automation hub and automation controller, making certified, ready-to-use content more visible to help users get started quickly and run their automation.

### Comprehensive learning paths

Developer Hub offers expanded learning paths to guide users in customizing best practices and policies for automation. A dedicated section for Ansible documentation, learning paths, labs and knowledge base articles provides a one-stop shop for all Ansible-related help content.

[![Ansible-specific learning paths and labs](https://www.redhat.com/rhdc/managed-files/image%204.png)](https://www.redhat.com/rhdc/managed-files/image%204.png)

*Ansible-specific learning paths and labs*

> [!callout type=tmm label="TMM resource" title="Kubernetes automation content" url="/blog/creating-kubernetes-dynamic-inventories-with-kubernetes.core-modules/" cta="Read the guide"]
> Collections, inventories, and patterns from the Ansible TMM team.

## How to get started

To get started using the technical preview of Ansible plug-ins for Red Hat Developer Hub:

- Already an Ansible Automation Platform and Red Hat Developer Hub subscriber? [Download the plug-in](https://access.redhat.com/downloads/content/480).
- Not currently subscribed? Learn how to try it in the [Developer Sandbox](https://developers.redhat.com/learn/ansible/install-and-configure-ansible-plug-ins-red-hat-developer-hub-developer-sandbox-red-hat-openshift?source=sso).

---

[![Anshul Behl, Principal Technical Marketing Manager, Red Hat](https://www.redhat.com/rhdc/managed-files/styles/media_thumbnail/private/wa_profile%20-%20Anshul%20Behl.jpeg?itok=a1pJddo-)](https://www.redhat.com/en/authors/anshul-behl)

[### Anshul Behl

Principal Technical Marketing Manager](https://www.redhat.com/en/authors/anshul-behl)

Anshul is a Principal Marketing Manager at Red Hat, where he brings his software development and QE experience to increase Ansible Automation Platform's adoption experience for customers by producing technical content on all aspects of the product.

:host{display:inline-flex;position:relative;z-index:0;align-items:center;max-width:max-content;border-radius:var(--rh-border-radius-default,3px)}::slotted(:is(a,button,input)),a{vertical-align:middle!important;word-break:break-word!important;white-space:normal!important;display:inline!important;color:inherit!important;font-family:inherit!important;font-size:inherit!important;font-weight:inherit!important;line-height:inherit!important;text-decoration:var(--\_text-decoration)!important;text-underline-offset:var(--\_text-underline-offset)!important;z-index:2!important}::slotted(a):after,a:after{display:block;content:"";position:absolute;inset:0;z-index:3}::slotted(button),::slotted(input){background-color:initial;border:none;margin:0;padding:0;text-align:left}#container{position:relative;white-space:var(--\_rh-cta-white-space,nowrap);color:var(--\_color);font-family:var(--rh-font-family-heading,RedHatDisplay,"Red Hat Display",Helvetica,Arial,sans-serif);font-size:var(--rh-font-size-body-text-lg,1.125rem);font-weight:var(--rh-font-weight-heading-bold,700);line-height:var(--rh-line-height-body-text,1.5);background-color:var(--\_background-color);border-color:var(--\_border-color,#0000);border-radius:var(--rh-border-radius-default,3px);border-width:var(--rh-border-width-sm,1px);--\_icon-size:var(--rh-icon-size,var(--rh-font-size-body-text-lg,1.125rem))}#container:has(rh-icon){padding-inline-end:calc(var(--rh-icon-size) + var(--rh-space-md, 8px) + 2px)}#container{--rh-color-surface:var(--\_background-color)!important;--\_arrow-size:13px;--\_rh-icon-plus-padding:calc(5px + var(--rh-icon-size))}:dir(rtl){text-align:right}rh-icon{vertical-align:middle;margin-inline-start:var(--rh-space-md,8px);display:inline-block;fill:currentcolor;translate:0 0;transition:translate var(--\_trans);--\_trans:var(--rh-animation-speed,0.3s) var(--rh-animation-timing,cubic-bezier(0.465,0.183,0.153,0.946))}#container:dir(rtl) rh-icon{rotate:180deg}::slotted(:focus),:host(:is(:focus,:focus-within)) ::slotted(:is(a,button,input)),a:focus,a:focus-within{outline:none!important}:host(:is(:focus,:focus-within)){outline:var(--rh-border-width-md,2px) solid var(--rh-cta-focus-container-outline-color,var(--rh-cta-focus-outline-color));outline-offset:2px}:host(:is(:focus,:focus-within)) #container{--\_background-color:var(--rh-cta-focus-background-color);--\_color:var(--\_focus-color);--\_text-decoration:var(--rh-cta-focus-text-decoration,var(--\_focus-text-decoration));--\_text-underline-offset:var(--rh-cta-focus-text-underline-offset,var(--rh-cta-hover-text-underline-offset));border-color:var(--\_focus-border-color);background-color:var(--\_focus-container-background-color,var(--\_focus-background-color));color:var(--rh-cta-focus-color,var(--\_color));outline:var(--rh-border-width-sm,1px) solid var(--\_focus-inner-border-color);outline-offset:-3px}:host(:hover) #container{color:var(--\_hover-color);border-color:var(--\_hover-border-color);background-color:var(--rh-cta-hover-background-color,var(--\_hover-background-color));--\_text-decoration:var(--rh-cta-hover-text-decoration,var(--\_hover-text-decoration));--\_text-underline-offset:var(--rh-cta-hover-text-underline-offset)}:host(:hover) #container rh-icon{translate:3px 0}:host(:hover) #container:dir(rtl) rh-icon{translate:-3px 0}:host(:active) #container{background-color:var(--\_background-color);color:var(--\_active-color);--\_background-color:var(--rh-cta-background-color,var(--rh-cta-active-container-background-color,var(--rh-cta-active-background-color)));outline:var(--rh-border-width-sm,1px) solid var(--\_active-inner-border-color);outline-offset:-3px}:host([variant]) #container{font-size:var(--rh-font-size-body-text-md,1rem);border-radius:var(--rh-border-radius-default,3px);border-width:var(--rh-border-width-sm,1px);padding-inline:var(--rh-space-2xl,32px);padding-block:var(--rh-space-lg,16px)}:is(:host([variant]) #container) ::slotted(:is(a,button,input)),:is(:host([variant]) #container) a{display:inline-flex!important;text-align:center!important}.icon:is(:host([variant]) #container) ::slotted(:is(a,button,input)),.icon:is(:host([variant]) #container) a{display:inline!important}.icon:is(:host([variant]) #container) rh-icon{margin-inline-start:var(--rh-space-md,8px)}.svg:is(:host([variant]) #container) ::slotted(:is(a,button,input)),.svg:is(:host([variant]) #container) a{--\_arrow-plus-padding:calc(var(--rh-space-md, 8px) + var(--\_arrow-size));padding-inline-end:calc(var(--\_arrow-plus-padding) + var(--rh-space-xl, 24px))!important}:is(:host([variant$=ary]) #container) ::slotted(:is(a,button,input)),:is(:host([variant$=ary]) #container) a{font-size:var(--rh-cta-font-size-priority,var(--rh-font-size-body-text-md,1rem))}:host(:not([variant])) #container{--\_background-color:var(--rh-cta-background-color,#0000);--\_border-color:var(--rh-cta-border-color,#0000);--\_color:var(--rh-cta-color,var(--rh-color-interactive-primary-default));--\_hover-background-color:var(--rh-cta-hover-background-color,#0000);--\_hover-border-color:var(--rh-cta-hover-border-color,#0000);--\_hover-color:var(--rh-cta-hover-color,var(--rh-color-interactive-primary-hover));--\_hover-text-decoration:var(--rh-cta-hover-text-decoration,none);--\_focus-background-color:var(--rh-cta-focus-background-color,#0000);--\_focus-container-background-color:light-dark(var(--rh-cta-focus-container-background-color,#0066cc1a),var(--rh-cta-focus-container-background-color,#73bcf740));--\_focus-border-color:var(--rh-cta-focus-border-color,#0000);--\_focus-color:var(--rh-cta-focus-color,var(--rh-color-interactive-primary-default));--\_focus-inner-border-color:var(--rh-cta-focus-inner-border-color,#0000);--\_focus-text-decoration:var(--rh-cta-focus-text-decoration,none);--\_active-container-background-color:light-dark(var(--rh-cta-active-container-background-color,#0066cc1a),var(--rh-cta-active-container-background-color,#73bcf740));--\_active-inner-border-color:var(--rh-cta-active-inner-border-color,#0000);--\_active-text-decoration:var(--rh-cta-active-text-decoration,none)}:host([variant=primary]) #container{border-style:solid;--\_background-color:var(--rh-cta-background-color,var(--rh-color-brand-red));--\_border-color:var(--rh-cta-border-color,var(--rh-color-brand-red));--\_color:var(--rh-cta-color,var(--rh-color-text-primary-on-dark,#fff));--\_active-color:var(--rh-cta-color,var(--rh-color-text-primary-on-dark,#fff));--\_hover-background-color:var(--rh-cta-hover-background-color,var(--rh-color-brand-red-dark,#a60000));--\_hover-border-color:var(--rh-cta-hover-border-color,var(--rh-color-brand-red-dark,#a60000));--\_hover-color:var(--rh-cta-hover-color,var(--rh-color-text-primary-on-dark,#fff));--\_focus-background-color:var(--rh-cta-focus-background-color,var(--rh-color-brand-red-dark,#a60000));--\_focus-border-color:var(--rh-cta-focus-border-color,var(--rh-color-brand-red-dark,#a60000));--\_focus-color:var(--rh-cta-focus-color,var(--rh-color-text-primary-on-dark,#fff))!important;--\_focus-inner-border-color:var(--rh-cta-focus-inner-border-color,var(--rh-color-text-primary-on-dark,#fff));--\_focus-text-decoration:var(--rh-cta-focus-text-decoration,none);--\_active-background-color:var(--rh-cta-active-background-color,var(--rh-color-brand-red-dark,#a60000));--\_active-inner-border-color:var(--rh-cta-active-inner-border-color,var(--rh-color-text-primary-on-dark,#fff))}:host([variant=secondary]) #container{border-style:solid;--\_background-color:var(--rh-cta-background-color,#0000);--\_border-color:var(--rh-cta-border-color,var(--rh-color-border-strong));--\_color:light-dark(var(--rh-cta-color,var(--rh-color-text-primary-on-light,#151515)),var(--rh-cta-color,var(--rh-color-text-primary-on-dark,#fff)));--\_hover-background-color:light-dark(var(--rh-cta-hover-background-color,var(--rh-color-surface-darkest,#151515)),var(--rh-cta-hover-background-color,var(--rh-color-surface-lightest,#fff)));--\_hover-border-color:var(--rh-cta-hover-border-color,var(--rh-color-border-strong));--\_hover-color:light-dark(var(--rh-cta-hover-color,var(--rh-color-text-primary-on-dark,#fff)),var(--rh-cta-hover-color,var(--rh-color-text-primary-on-light,#151515)));--\_focus-background-color:light-dark(var(--rh-cta-focus-background-color,var(--rh-color-surface-lighter,#f2f2f2)),var(--rh-cta-focus-background-color,var(--rh-color-surface-dark,#383838)));--\_focus-border-color:var(--rh-cta-focus-border-color,var(--rh-color-border-strong));--\_focus-color:var(--rh-color-text-primary);--\_focus-inner-border-color:var(--rh-cta-focus-inner-border-color,var(--rh-color-border-strong));--\_focus-text-decoration:var(--rh-cta-focus-text-decoration,none);--\_active-color:var(--rh-cta-active-color,var(--rh-color-text-primary));--\_active-background-color:light-dark(var(--rh-cta-active-background-color,var(--rh-color-border-strong)),var(--rh-cta-active-background-color,var(--rh-color-surface-lightest,#fff)));--\_active-inner-border-color:light-dark(var(--rh-cta-active-inner-border-color,var(--rh-color-surface-light,#e0e0e0)),var(--rh-cta-active-inner-border-color,var(--rh-color-border-strong-on-light,#151515)))}:host([variant=brick]){display:inline-block!important;max-width:100%;width:100%}:host([variant=brick]) #container{border-style:solid;font-family:var(--rh-font-family-body-text,RedHatText,"Red Hat Text",Helvetica,Arial,sans-serif);font-weight:var(--rh-font-weight-body-text-regular,400);display:flex;flex-flow:row wrap;gap:var(--rh-space-md,8px);justify-content:center;align-items:center;--\_background-color:var(--rh-cta-background-color,#0000);--\_border-color:var(--rh-cta-border-color,var(--rh-color-border-subtle));--\_color:var(--rh-cta-color,var(--rh-color-interactive-primary-default));--\_hover-background-color:light-dark(var(--rh-cta-hover-background-color,var(--rh-color-surface-lighter,#f2f2f2)),var(--rh-cta-hover-background-color,var(--rh-color-surface-darker,#1f1f1f)));--\_hover-border-color:var(--rh-cta-hover-border-color,var(--rh-color-border-subtle));--\_hover-color:var(--rh-cta-hover-color,var(--rh-color-interactive-primary-hover));--\_hover-text-decoration:light-dark(var(--rh-cta-hover-text-decoration,none),var(--rh-cta-hover-text-decoration,underline));--\_focus-color:var(--rh-cta-focus-color,var(--rh-color-interactive-primary-default));--\_focus-border-color:var(--rh-cta-focus-border-color,var(--rh-color-border-subtle));--\_focus-inner-border-color:var(--rh-cta-focus-inner-border-color,var(--rh-color-border-subtle));--\_focus-text-decoration:light-dark(var(--rh-cta-focus-text-decoration,none),var(--rh-cta-focus-text-decoration,none));--\_active-background-color:light-dark(var(--rh-cta-active-background-color,var(--rh-color-surface-lighter,#f2f2f2)),var(--rh-cta-active-background-color,var(--rh-color-surface-darker,#1f1f1f)));--\_active-inner-border-color:var(--rh-cta-active-inner-border-color,var(--rh-color-border-subtle));--\_active-text-decoration:light-dark(var(--rh-cta-active-text-decoration,none),var(--rh-cta-active-text-decoration,underline))}.icon:is(:host([variant=brick]) #container) rh-icon{margin-inline:0}@supports not (translate:0 0){rh-icon{transform:translate(0);transition:transform var(--\_trans)}#container:dir(rtl) rh-icon{transform:translate(0) rotate(180deg)}:host(:hover) #container rh-icon{transform:translate(3px)}:host(:hover) #container:dir(rtl) rh-icon{transform:translate(-3px) rotate(180deg)}}:host{line-height:0;aspect-ratio:1/1;display:inline-flex;place-content:center}#container{display:contents}svg{width:var(--rh-icon-size,var(--rh-size-icon-01,16px));fill:currentcolor;aspect-ratio:1/1}.standard svg{width:var(--rh-icon-size,var(--rh-size-icon-04,40px))}.microns svg{min-width:8px;max-width:12px;width:var(--rh-icon-size,12px)}[More from this author](https://www.redhat.com/en/authors/anshul-behl)

<!-- blog-enrichment:related -->

> [!related]
> **More from the team**
>
> - [Moving Lightwell patches into production by orchestrating the release lifecycle](/blog/moving-lightwell-patches-production-orchestrating-release-lifecycle/)
> - [Getting started with Red Hat Ansible Lightspeed with IBM watsonx Code Assistant](/blog/getting-started-red-hat-ansible-lightspeed-ibm-watsonx-code-assistant/)
> - [Automate security risk management across enterprise IT operations](/blog/automate-security-risk-management-across-enterprise-it-operations/)

<!-- blog-enrichment:related-end -->
