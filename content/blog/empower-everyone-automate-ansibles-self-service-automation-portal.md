---
title: How Ansible's new self-service automation portal empowers everyone to automate
slug: empower-everyone-automate-ansibles-self-service-automation-portal
authors:
- slug: hicham-mourad
  name: Hicham Mourad
published: '2025-10-16'
updated: '2026-10-20'
source: redhat
source_url: https://www.redhat.com/en/blog/empower-everyone-automate-ansibles-self-service-automation-portal
description: Empower SMEs with Ansible Automation Platform's self-service portal for
  simplified automation.
topics:
- Automation
read_time_minutes: 2
synced_at: '2026-12-02T12:49:23Z'
---

<!-- blog-enrichment:start -->

> [!callout type=summary]
> **Summary:** Empower SMEs with Ansible Automation Platform's self-service portal for simplified automation.

> [!toc]
> **On this page**
>
> - [Reaching the subject matter expert](#reaching-the-subject-matter-expert)
> - [What is the self-service automation portal?](#what-is-the-self-service-automation-portal)
> - [Why it matters](#why-it-matters)
> - [Conclusion](#conclusion)
> - [What can I do next?](#what-can-i-do-next)

<!-- blog-enrichment:end -->

---

The benefits of automation with Red Hat Ansible Automation Platform are clear, but gaining organization-wide adoption can still be challenging. Although the core automation platform team manages the platform and develops automation content, the real value comes from extending automation to a broader group of IT professionals. These individuals, who may not possess deep Ansible expertise, bring valuable use cases and stand to gain immensely from the platform, without needing to get bogged down in its technical details.

The success of Ansible Automation Platform hinges not just on platform administrators and developers, but on the widespread adoption of automation across the entire organization.

With the release of Ansible Automation Platform 2.6 and its self-service automation portal, organization-wide adoption is attainable.

## Reaching the subject matter expert

Network administrators who aren’t familiar with Ansible Playbooks or workflows face many challenges. These include:

- Onboarding: The time and effort it takes to teach new users about Ansible Automation Platform can be significant if they’ve never used it.
- Service tickets: Skilled automation teams often get overwhelmed with service tickets from users who just need to run existing automation.
- Adoption: The full value of the Ansible Automation Platform isn't realized if only a handful of skilled people are using it.

## What is the self-service automation portal?

The self-service automation portal directly addresses these challenges by providing a streamlined approach to empower subject matter experts (SMEs) with the automation capabilities they need, without requiring deep Ansible expertise. It’s simple, intuitive user interface (UI) creates a tailored experience based on a user’s role and access privileges.

Here’s how it works:

- Simple, focused UI: The user interface is stripped down to the essentials. Users don't need to understand the underlying automation code or how it’s made available to them. They just need to run the automation they've been given access to.
- Smooth integration: The self-service automation portal uses Ansible Automation Platform authentication, so that users can use their existing credentials. It also synchronizes organizational identities like users and teams for hassle-free access.
- Tailored experiences: Platform administrators can define their automation and apply role-based access controls (RBAC) in Ansible Automation Platform. The self-service automation portal then makes automation available to specific users and teams in guided workflows, with appropriate security-focused access controls in place.
- Tailored end-user experience: Users can create and import custom forms that provide a richer end-user experience, such as real-time field validation, conditional and dynamic logic, and dropdown fields for Ansible Automation Platform artifacts, such as Ansible Automation Platform inventories.

This self-service approach broadens the reach and usage of Ansible Automation Platform.

[![portal user interface](https://www.redhat.com/rhdc/managed-files/Ansible%20self-service%20automation.png)](https://www.redhat.com/rhdc/managed-files/Ansible%20self-service%20automation.png)

> [!callout type=tmm label="TMM resource" title="Solution Guides" url="https://ansible-tmm.github.io/solution-guides/" cta="Browse guides"]
> Outcome-focused guides for infrastructure and IT automation challenges.

## Why it matters

Some organizations try to achieve organization-wide adoption of automation by integrating third-party systems or building a bespoke solution. These options can be complex, time-consuming, and costly. The self-service automation portal from Ansible Automation Platform is designed to bring this capability to the Ansible Automation Platform ecosystem, empowering everyone to automate.

The portal simplifies automation for all users, enabling the core team to build value and empowering SMEs to apply it in their daily tasks.

The result is increased consistency, increased control over automation, and greater autonomy for teams across the organization.

## Conclusion

By making automation more accessible, we can unlock the potential of Ansible Automation Platform. The new self-service automation portal is a key step in helping our customers achieve new levels of scale and efficiency.

Try this interactive demonstration.

## What can I do next?

- Learn more about [Ansible Automation Platform](https://www.redhat.com/en/technologies/management/ansible) and self-service automation.
- Visit the [documentation](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/latest) site for more information on Ansible Automation Platform and self-service automation.
- Practice with hands-on [self-paced lab(s) on Ansible Automation Platform](https://www.redhat.com/en/interactive-labs/ansible) and Terraform.
- Trial [Ansible Automation Platform](https://www.redhat.com/en/products/trials).

---

[![Hicham Mourad](https://www.redhat.com/rhdc/managed-files/styles/media_thumbnail/private/ansible/hicham%20%281%29_0.jpeg?itok=G04kU41f)](https://www.redhat.com/en/authors/hicham-mourad)

[### Hicham Mourad](https://www.redhat.com/en/authors/hicham-mourad)

Hicham is responsible for technical marketing of the Red Hat Ansible Automation Platform on Clouds. Hicham has been in the software industry for over 20 years and for many of them focused on cloud management.
Hicham has been a frequent presenter at events and conferences like VMworld, vForum, VMUG, VMLive, Gartner, Dell Technology World, AWS re:Invent, HPE Discover, Cloud Field Day, Red Hat Summit, AnsibleFest, in addition to Customer events.

> [!callout type=tmm label="TMM resource" title="Workshops and Labs" url="https://labs.demoredhat.com/" cta="Launch a lab"]
> Launch guided lab environments for Ansible and Red Hat technologies.

:host{display:inline-flex;position:relative;z-index:0;align-items:center;max-width:max-content;border-radius:var(--rh-border-radius-default,3px)}::slotted(:is(a,button,input)),a{vertical-align:middle!important;word-break:break-word!important;white-space:normal!important;display:inline!important;color:inherit!important;font-family:inherit!important;font-size:inherit!important;font-weight:inherit!important;line-height:inherit!important;text-decoration:var(--\_text-decoration)!important;text-underline-offset:var(--\_text-underline-offset)!important;z-index:2!important}::slotted(a):after,a:after{display:block;content:"";position:absolute;inset:0;z-index:3}::slotted(button),::slotted(input){background-color:initial;border:none;margin:0;padding:0;text-align:left}#container{position:relative;white-space:var(--\_rh-cta-white-space,nowrap);color:var(--\_color);font-family:var(--rh-font-family-heading,RedHatDisplay,"Red Hat Display",Helvetica,Arial,sans-serif);font-size:var(--rh-font-size-body-text-lg,1.125rem);font-weight:var(--rh-font-weight-heading-bold,700);line-height:var(--rh-line-height-body-text,1.5);background-color:var(--\_background-color);border-color:var(--\_border-color,#0000);border-radius:var(--rh-border-radius-default,3px);border-width:var(--rh-border-width-sm,1px);--\_icon-size:var(--rh-icon-size,var(--rh-font-size-body-text-lg,1.125rem))}#container:has(rh-icon){padding-inline-end:calc(var(--rh-icon-size) + var(--rh-space-md, 8px) + 2px)}#container{--rh-color-surface:var(--\_background-color)!important;--\_arrow-size:13px;--\_rh-icon-plus-padding:calc(5px + var(--rh-icon-size))}:dir(rtl){text-align:right}rh-icon{vertical-align:middle;margin-inline-start:var(--rh-space-md,8px);display:inline-block;fill:currentcolor;translate:0 0;transition:translate var(--\_trans);--\_trans:var(--rh-animation-speed,0.3s) var(--rh-animation-timing,cubic-bezier(0.465,0.183,0.153,0.946))}#container:dir(rtl) rh-icon{rotate:180deg}::slotted(:focus),:host(:is(:focus,:focus-within)) ::slotted(:is(a,button,input)),a:focus,a:focus-within{outline:none!important}:host(:is(:focus,:focus-within)){outline:var(--rh-border-width-md,2px) solid var(--rh-cta-focus-container-outline-color,var(--rh-cta-focus-outline-color));outline-offset:2px}:host(:is(:focus,:focus-within)) #container{--\_background-color:var(--rh-cta-focus-background-color);--\_color:var(--\_focus-color);--\_text-decoration:var(--rh-cta-focus-text-decoration,var(--\_focus-text-decoration));--\_text-underline-offset:var(--rh-cta-focus-text-underline-offset,var(--rh-cta-hover-text-underline-offset));border-color:var(--\_focus-border-color);background-color:var(--\_focus-container-background-color,var(--\_focus-background-color));color:var(--rh-cta-focus-color,var(--\_color));outline:var(--rh-border-width-sm,1px) solid var(--\_focus-inner-border-color);outline-offset:-3px}:host(:hover) #container{color:var(--\_hover-color);border-color:var(--\_hover-border-color);background-color:var(--rh-cta-hover-background-color,var(--\_hover-background-color));--\_text-decoration:var(--rh-cta-hover-text-decoration,var(--\_hover-text-decoration));--\_text-underline-offset:var(--rh-cta-hover-text-underline-offset)}:host(:hover) #container rh-icon{translate:3px 0}:host(:hover) #container:dir(rtl) rh-icon{translate:-3px 0}:host(:active) #container{background-color:var(--\_background-color);color:var(--\_active-color);--\_background-color:var(--rh-cta-background-color,var(--rh-cta-active-container-background-color,var(--rh-cta-active-background-color)));outline:var(--rh-border-width-sm,1px) solid var(--\_active-inner-border-color);outline-offset:-3px}:host([variant]) #container{font-size:var(--rh-font-size-body-text-md,1rem);border-radius:var(--rh-border-radius-default,3px);border-width:var(--rh-border-width-sm,1px);padding-inline:var(--rh-space-2xl,32px);padding-block:var(--rh-space-lg,16px)}:is(:host([variant]) #container) ::slotted(:is(a,button,input)),:is(:host([variant]) #container) a{display:inline-flex!important;text-align:center!important}.icon:is(:host([variant]) #container) ::slotted(:is(a,button,input)),.icon:is(:host([variant]) #container) a{display:inline!important}.icon:is(:host([variant]) #container) rh-icon{margin-inline-start:var(--rh-space-md,8px)}.svg:is(:host([variant]) #container) ::slotted(:is(a,button,input)),.svg:is(:host([variant]) #container) a{--\_arrow-plus-padding:calc(var(--rh-space-md, 8px) + var(--\_arrow-size));padding-inline-end:calc(var(--\_arrow-plus-padding) + var(--rh-space-xl, 24px))!important}:is(:host([variant$=ary]) #container) ::slotted(:is(a,button,input)),:is(:host([variant$=ary]) #container) a{font-size:var(--rh-cta-font-size-priority,var(--rh-font-size-body-text-md,1rem))}:host(:not([variant])) #container{--\_background-color:var(--rh-cta-background-color,#0000);--\_border-color:var(--rh-cta-border-color,#0000);--\_color:var(--rh-cta-color,var(--rh-color-interactive-primary-default));--\_hover-background-color:var(--rh-cta-hover-background-color,#0000);--\_hover-border-color:var(--rh-cta-hover-border-color,#0000);--\_hover-color:var(--rh-cta-hover-color,var(--rh-color-interactive-primary-hover));--\_hover-text-decoration:var(--rh-cta-hover-text-decoration,none);--\_focus-background-color:var(--rh-cta-focus-background-color,#0000);--\_focus-container-background-color:light-dark(var(--rh-cta-focus-container-background-color,#0066cc1a),var(--rh-cta-focus-container-background-color,#73bcf740));--\_focus-border-color:var(--rh-cta-focus-border-color,#0000);--\_focus-color:var(--rh-cta-focus-color,var(--rh-color-interactive-primary-default));--\_focus-inner-border-color:var(--rh-cta-focus-inner-border-color,#0000);--\_focus-text-decoration:var(--rh-cta-focus-text-decoration,none);--\_active-container-background-color:light-dark(var(--rh-cta-active-container-background-color,#0066cc1a),var(--rh-cta-active-container-background-color,#73bcf740));--\_active-inner-border-color:var(--rh-cta-active-inner-border-color,#0000);--\_active-text-decoration:var(--rh-cta-active-text-decoration,none)}:host([variant=primary]) #container{border-style:solid;--\_background-color:var(--rh-cta-background-color,var(--rh-color-brand-red));--\_border-color:var(--rh-cta-border-color,var(--rh-color-brand-red));--\_color:var(--rh-cta-color,var(--rh-color-text-primary-on-dark,#fff));--\_active-color:var(--rh-cta-color,var(--rh-color-text-primary-on-dark,#fff));--\_hover-background-color:var(--rh-cta-hover-background-color,var(--rh-color-brand-red-dark,#a60000));--\_hover-border-color:var(--rh-cta-hover-border-color,var(--rh-color-brand-red-dark,#a60000));--\_hover-color:var(--rh-cta-hover-color,var(--rh-color-text-primary-on-dark,#fff));--\_focus-background-color:var(--rh-cta-focus-background-color,var(--rh-color-brand-red-dark,#a60000));--\_focus-border-color:var(--rh-cta-focus-border-color,var(--rh-color-brand-red-dark,#a60000));--\_focus-color:var(--rh-cta-focus-color,var(--rh-color-text-primary-on-dark,#fff))!important;--\_focus-inner-border-color:var(--rh-cta-focus-inner-border-color,var(--rh-color-text-primary-on-dark,#fff));--\_focus-text-decoration:var(--rh-cta-focus-text-decoration,none);--\_active-background-color:var(--rh-cta-active-background-color,var(--rh-color-brand-red-dark,#a60000));--\_active-inner-border-color:var(--rh-cta-active-inner-border-color,var(--rh-color-text-primary-on-dark,#fff))}:host([variant=secondary]) #container{border-style:solid;--\_background-color:var(--rh-cta-background-color,#0000);--\_border-color:var(--rh-cta-border-color,var(--rh-color-border-strong));--\_color:light-dark(var(--rh-cta-color,var(--rh-color-text-primary-on-light,#151515)),var(--rh-cta-color,var(--rh-color-text-primary-on-dark,#fff)));--\_hover-background-color:light-dark(var(--rh-cta-hover-background-color,var(--rh-color-surface-darkest,#151515)),var(--rh-cta-hover-background-color,var(--rh-color-surface-lightest,#fff)));--\_hover-border-color:var(--rh-cta-hover-border-color,var(--rh-color-border-strong));--\_hover-color:light-dark(var(--rh-cta-hover-color,var(--rh-color-text-primary-on-dark,#fff)),var(--rh-cta-hover-color,var(--rh-color-text-primary-on-light,#151515)));--\_focus-background-color:light-dark(var(--rh-cta-focus-background-color,var(--rh-color-surface-lighter,#f2f2f2)),var(--rh-cta-focus-background-color,var(--rh-color-surface-dark,#383838)));--\_focus-border-color:var(--rh-cta-focus-border-color,var(--rh-color-border-strong));--\_focus-color:var(--rh-color-text-primary);--\_focus-inner-border-color:var(--rh-cta-focus-inner-border-color,var(--rh-color-border-strong));--\_focus-text-decoration:var(--rh-cta-focus-text-decoration,none);--\_active-color:var(--rh-cta-active-color,var(--rh-color-text-primary));--\_active-background-color:light-dark(var(--rh-cta-active-background-color,var(--rh-color-border-strong)),var(--rh-cta-active-background-color,var(--rh-color-surface-lightest,#fff)));--\_active-inner-border-color:light-dark(var(--rh-cta-active-inner-border-color,var(--rh-color-surface-light,#e0e0e0)),var(--rh-cta-active-inner-border-color,var(--rh-color-border-strong-on-light,#151515)))}:host([variant=brick]){display:inline-block!important;max-width:100%;width:100%}:host([variant=brick]) #container{border-style:solid;font-family:var(--rh-font-family-body-text,RedHatText,"Red Hat Text",Helvetica,Arial,sans-serif);font-weight:var(--rh-font-weight-body-text-regular,400);display:flex;flex-flow:row wrap;gap:var(--rh-space-md,8px);justify-content:center;align-items:center;--\_background-color:var(--rh-cta-background-color,#0000);--\_border-color:var(--rh-cta-border-color,var(--rh-color-border-subtle));--\_color:var(--rh-cta-color,var(--rh-color-interactive-primary-default));--\_hover-background-color:light-dark(var(--rh-cta-hover-background-color,var(--rh-color-surface-lighter,#f2f2f2)),var(--rh-cta-hover-background-color,var(--rh-color-surface-darker,#1f1f1f)));--\_hover-border-color:var(--rh-cta-hover-border-color,var(--rh-color-border-subtle));--\_hover-color:var(--rh-cta-hover-color,var(--rh-color-interactive-primary-hover));--\_hover-text-decoration:light-dark(var(--rh-cta-hover-text-decoration,none),var(--rh-cta-hover-text-decoration,underline));--\_focus-color:var(--rh-cta-focus-color,var(--rh-color-interactive-primary-default));--\_focus-border-color:var(--rh-cta-focus-border-color,var(--rh-color-border-subtle));--\_focus-inner-border-color:var(--rh-cta-focus-inner-border-color,var(--rh-color-border-subtle));--\_focus-text-decoration:light-dark(var(--rh-cta-focus-text-decoration,none),var(--rh-cta-focus-text-decoration,none));--\_active-background-color:light-dark(var(--rh-cta-active-background-color,var(--rh-color-surface-lighter,#f2f2f2)),var(--rh-cta-active-background-color,var(--rh-color-surface-darker,#1f1f1f)));--\_active-inner-border-color:var(--rh-cta-active-inner-border-color,var(--rh-color-border-subtle));--\_active-text-decoration:light-dark(var(--rh-cta-active-text-decoration,none),var(--rh-cta-active-text-decoration,underline))}.icon:is(:host([variant=brick]) #container) rh-icon{margin-inline:0}@supports not (translate:0 0){rh-icon{transform:translate(0);transition:transform var(--\_trans)}#container:dir(rtl) rh-icon{transform:translate(0) rotate(180deg)}:host(:hover) #container rh-icon{transform:translate(3px)}:host(:hover) #container:dir(rtl) rh-icon{transform:translate(-3px) rotate(180deg)}}:host{line-height:0;aspect-ratio:1/1;display:inline-flex;place-content:center}#container{display:contents}svg{width:var(--rh-icon-size,var(--rh-size-icon-01,16px));fill:currentcolor;aspect-ratio:1/1}.standard svg{width:var(--rh-icon-size,var(--rh-size-icon-04,40px))}.microns svg{min-width:8px;max-width:12px;width:var(--rh-icon-size,12px)}[More from this author](https://www.redhat.com/en/authors/hicham-mourad)

<!-- blog-enrichment:related -->

> [!related]
> **More from the team**
>
> - [Moving Lightwell patches into production by orchestrating the release lifecycle](/blog/moving-lightwell-patches-production-orchestrating-release-lifecycle/)
> - [Automate security risk management across enterprise IT operations](/blog/automate-security-risk-management-across-enterprise-it-operations/)
> - [Automating Microsoft Endpoint Configuration Manager with Red Hat Ansible Automation Platform](/blog/automating-microsoft-endpoint-configuration-manager-red-hat-ansible-automation-platform/)

<!-- blog-enrichment:related-end -->
