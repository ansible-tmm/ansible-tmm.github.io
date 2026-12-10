---
title: 'Event-Driven Ansible: Simplified event routing with Event Streams'
slug: event-driven-ansible-simplified-event-routing-event-streams
authors:
- slug: nuno-martins
  name: Nuno Martins
published: '2026-01-13'
updated: '2026-12-09'
source: redhat
source_url: https://www.redhat.com/en/blog/event-driven-ansible-simplified-event-routing-event-streams
description: Implement enterprise-wide automation with Event-Driven Ansible (EDA)
  for faster response to infrastructure events.
topics:
- Automation
read_time_minutes: 7
synced_at: '2026-12-10T12:47:04Z'
---

<!-- blog-enrichment:start -->

> [!callout type=summary]
> **Summary:** Implement enterprise-wide automation with Event-Driven Ansible (EDA) for faster response to infrastructure events.

> [!toc]
> **On this page**
>
> - [Webhooks, Kafka, and event bus connection methods](#webhooks-kafka-and-event-bus-connection-methods)
> - [Simplified event routing with Event Streams](#simplified-event-routing-with-event-streams)
> - [Enhancements to Kafka for event source connections](#enhancements-to-kafka-for-event-source-connections)
> - [Ease of use enhancements](#ease-of-use-enhancements)
> - [New Ansible Content Collections and Plugins](#new-ansible-content-collections-and-plugins)
> - [Take it to the next level with AIOps](#take-it-to-the-next-level-with-aiops)
> - [Learn more](#learn-more)

<!-- blog-enrichment:end -->

---

The systems running an organization's infrastructure and applications are interconnected, creating an environment of controlled chaos where events in one area can ripple unpredictably through others. Red Hat Ansible Automation Platform features Event-Driven Ansible as an automation mechanism for reacting to these ripples. Event-Driven Ansible listens to external event or alert sources so you can design automated responses for these events, enabling faster response to problems with consistency and accuracy.

A foundational use case that can be used almost anywhere to provide a great deal of value to the technical team is ticket enrichment. With Event-Driven Ansible, an alert from an observability or monitoring tool can drive a workflow of automated troubleshooting, fact gathering and reporting with ticket creation in an IT service management (ITSM) solution. This places valuable data in the hands of the support teams, saving them time and reducing mean time to resolution (MTTR).  Event-Driven Ansible automates remediation for known low severity issues, such as restarting a container or rotating expired certificates from a pending expiration alert. This not only lets you sleep more, but can help enable resilient systems through automated response and remediation.

Event-Driven Ansible enables integration into your technology ecosystem as well, transforming Ansible Automation Platform into an active participant in your infrastructure. Responses can be much more than issue remediation and can include proactive scenarios. For example, as you make changes to systems, you can trigger Event-Driven Ansible to run compliance checks and update a configuration management database (CMDB) and ITSM records for you. If systems are found to be out of compliance, Event-Driven Ansible could create an ITSM ticket and restore configurations from the source of truth.

> [!callout type=tmm label="TMM resource" title="Getting started with Event-Driven Ansible" url="/blog/getting-started-with-event-driven-ansible/" cta="Read the guide"]
> Step-by-step guide from the Ansible TMM team.

## Webhooks, Kafka, and event bus connection methods

Before I get into our new Event Streams feature, I want to emphasize that when looking at event-driven automation as a mechanism to improve your environment, you need to ensure that you're using the correct integration methods and plug-ins.

Webhooks are recommended for simple and direct integrations with low-to-moderate event volumes. Apache Kafka is best for high-volume, mission-critical event streams that require durability.

- Event volume
  - **Webhooks**: Low to moderate (hundreds to thousands a day).
  - **Kafka**: High volume (thousands to millions a day).
- Reliability
  - **Webhooks**: If the receiver is down, events may be lost.
  - **Kafka**: Persistent storage, so events are retained and can be replayed.
- Complexity
  - **Webhooks**: Minimal setup (just expose an endpoint).
  - **Kafka**: Requires Kafka infrastructure, topics, and consumer management.
- Ordering guarantees
  - **Webhooks**: No guaranteed ordering.
  - **Kafka**: Strong ordering guarantees within partitions.
- Backpressure handling
  - **Webhooks**: Limited. Sender may fail or timeout.
  - **Kafka**: Built-in buffering and consumer group management.
- Event replay
  - **Webhooks**: Not possible. Events are ephemeral.
  - **Kafka**: Full replay capability from any point in time.
- Latency
  - **Webhooks**: Near real-time (milliseconds).
  - **Kafka**: Near real-time, but may have slight delay due to batching.
- Security
  - **Webhooks**: HTTPS, API keys, token authentication (Event-Streams).
  - **Kafka**: SASL, SSL/TLS, ACLs, encryption at rest.
- Operational overhead
  - **Webhooks**: Very low. No infrastructure to manage.
  - **Kafka**: Requires Kafka cluster maintenance.
- Use cases
  - **Webhooks**: CI/CD triggers, ticketing systems, monitoring alerts, simple integrations.
  - **Kafka**: High transaction loads, IoT streams, audit logs, multi-consumer scenarios.

My recommended path for adoption is the following:

- Start with webhooks if you're integrating with SaaS tools, have moderate volumes, and need quick time-to-value in development or testing environments. Later, move to Event Streams for production and to integrate security into your events coming from webhooks.
- Migrate to event buses such as Apache Kafka, AWS SQS, Azure Service Bus, when you need guaranteed delivery, event persistence and replay capabilities, multiple consumers, or handle critical high-volume streams.

> [!callout type=tmm label="TMM resource" title="Solution Guides" url="https://ansible-tmm.github.io/solution-guides/" cta="Browse guides"]
> Outcome-focused guides for infrastructure and IT automation challenges.

## Simplified event routing with Event Streams

Now let's talk about what's new. We initially released event-driven automation with webhooks and Kafka for connecting external sources of alerts to the decision engine in Event-Driven Ansible. Event Streams is an Event-Driven Ansible enhancement to webhook events that makes it a good choice for production environments. As an alert-pushing solution, it has the ability to:

- Automatically route an event source to one or many configured rulebook activations, so this enables a single event stream endpoint to more flexibly serve multiple event-driven activations.
- Deliver events to horizontally-scaled rulebook activations, such as certificate rotation across geographically organized operations or high-volume alerts that require multiple activations to execute at scale.
- Require credentials, making the automated action a more secure option for connecting your alerts to Ansible Automation Platform’s Event-Driven Ansible, for example through integration with secrets management solutions like Hashicorp Vault or CyberArk.

Figure 1 provides a summary:

[![Figure 1: Event-Driven Ansible’s simplified event routing with Event Streams improves flexibility in setting up event-driven automation scenarios.  ](https://www.redhat.com/rhdc/managed-files/image1_261.png)](https://www.redhat.com/rhdc/managed-files/image1_261.png)

I have created a [video demo](https://www.youtube.com/watch?v=n_fJ_G0_3JI) on Event Streams, and we also covered it on this recent webinar. These resources can help you take your learning to the next level.

## Enhancements to Kafka for event source connections

Recommendations for the design and architecture of your Kafka infrastructure are beyond the scope of this blog, but Kafka is the recommended enterprise-class method of getting events to Event-Driven Ansible to take action. Kafka brings added reliability, scale, performance as well as other enterprise class features.

Enhancements to the Event-Driven Ansible Kafka solution include support for Generic Security Services Application Program Interface (GSSAPI). There are also design and control enhancements, such as support for multiple topics, extended regular expressions, and wildcard support. These better support you as you expand event-driven automation across your operations and intro production.

## Ease of use enhancements

Over the past several months, there have been a series of enhancements to support automation in your production environments or otherwise at scale. Here are a few of the noteworthy enhancements:

- Integration of Event-Driven Ansible  into the Ansible Automation Platform unified UI.
- Copy and edit capabilities have been added for rulebooks, making it easier to maintain existing and create new activations.
- [Enhanced logging](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.5/html/using_automation_decisions/eda-rulebook-troubleshooting) is now also available to help you troubleshoot problems with your activations.
- There is now a local timezone feature for logs which can help apply event-driven automation across the globe for different users.
- Labels have been added to event-driven automation jobs for better tracking and smoother operations at scale.
- Secrets management is now enhanced across the entire platform. Particularly in Event-Driven Ansible, there is support for Hashicorp Vault, CyberArk, AWS, Azure, [and more](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.6/html/using_automation_decisions/eda-credential-types).
- Rulebook concurrency is now available to allow you to run multiple rulebook actions (or rules) at the same time, boosting rulebook control and performance in processing alerts.
- Mutual Transport Layer Security (mTLS) for Event Streams is now supported in Event-Driven Ansible to improve the security of communication across automated response scenarios.
- Pull policy parity for decision environments (DE) so you can customize the behavior to pull your DEs from your defined registries.

## New Ansible Content Collections and Plugins

Across the entire platform, automation is always being added or enhanced to help you jumpstart event-driven automation for use with multivendor technologies. For Event-Driven Ansible, these are some new and exciting ones:

- **Splunk**: A new add-on available on [Splunkbase](https://splunkbase.splunk.com/app/7868). It  integrates alerts from Splunk ITSI and Splunk ES with the Event-Driven Ansible decisioning capability.  It allows you to automate responses to Splunk alerts. Learn more in this [blog](https://www.redhat.com/en/blog/splunk-redhat-collaborate-automate-response-observability-alerts-for-improved-aiops) or watch this [webinar](https://www.brighttalk.com/webcast/18106/652718?utm_source=brighttalk-portal&utm_medium=web&utm_content=recorded&utm_campaign=all-series&channel_id=18106).  While not focused on event-driven automation, an additional new Ansible Content Collection is a [Splunk Enterprise Security collection](https://catalog.redhat.com/en/software/collection/splunk/es) for closed-loop automation with even more collections on the way.
- **Nautobot**: A network source of truth solution that now also integrates with Event-Driven Ansible through a new Red Hat Ansible Certified Content Collection. As you move toward greater automation maturity, this can be a key technology that enables your environment to automatically adjust.  Learn more in this [blog](https://networktocode.com/blog/event-driven-ansible/) and access the content collection [here](https://catalog.redhat.com/en/software/collection/networktocode/nautobot#documentation).
- **Hashicorp Vault**: A robust secrets management solution that can help you protect sensitive data and more securely operate mission-critical automation. Read more in this [blog](https://www.redhat.com/en/blog/new-ansible-certified-content-hashicorp-terraformvault) and also access it in the Ansible Content Collection [here](https://catalog.redhat.com/en/software/containers/hashicorp/vault/5fda55bd2937386820429e0c).
- **Microsoft SCOM**: Can be used with  Event-Driven Ansible through a new Red Hat Ansible Certified Content Collection. This collection allows you to automate response to Windows Server alerts that come from Microsoft Systems Center Operations Manager (SCOM), and you can find details and assets on this [microsoft.scom](https://console.redhat.com/ansible/automation-hub/repo/published/microsoft/scom/) certified collection.
- **Microsoft Azure**: The Azure servicebus Event-Driven Ansible plug-in is now in the [azure.azcollection](https://catalog.redhat.com/en/software/collection/azure/azcollection#documentation), enabling alerts to be sent from Azure servicebus to Event-Driven Ansible for automated response.
- **Juniper**: Two new Red Hat Ansible Certified Content Collections. The [juniper.eda](https://catalog.redhat.com/en/software/collection/juniper/eda#documentation) collection is a new plug-in for Kubernetes and Red Hat OpenShift that automates response to kubernetes events for provisioning. There is also a new [juniper.apstra](https://catalog.redhat.com/en/software/collection/juniper/apstra#documentation)collection to provision network resources in coordination with OpenShift network changes.

Additional content updates include: Dynatrace has created [updates](https://docs.dynatrace.com/docs/analyze-explore-automate/workflows/actions/red-hat/redhat-even-driven-ansible) to integrate to Red Hat Ansible Automation Platform using Event Streams, and the [ServiceNow integration](https://www.redhat.com/en/blog/evolving-our-servicenow-integration-sunsetting-notification-service-more-capable-alternatives) adds polling support as a pull method for AIOps scenarios.

## Take it to the next level with AIOps

Ansible Automation Platform's Event-Driven Ansible can connect the changing conditions that are occurring in your environment and the way you would like to automatically respond. By forwarding unknown events and conditions generated from third party tools to AI for analysis, Event-Driven Ansible can close the loop, for example by logging the insights.

## Learn more

In case you are new to event-driven automation using Red Hat Ansible Automation Platform, this is a brief summary of how it works. The three main components you should be aware of are:

1. **Event sources**: Third-party data about changing conditions across your environment.  These can be observability tools, monitoring tools, or perhaps even log data aggregated through a solution like Kafka or Grafana.
2. **Rulebooks with rules**: While Ansible Automation Platform can use playbooks to specify sequential actions, you should use rulebooks to integrate with events.  Rulebooks are conditions that are evaluated for the alert to determine if the alert should receive the specified action.
3. **Event-Driven Ansible controller**: Part of Ansible Automation Platform subscription, this component is a decisioning engine that receives alerts, matches to the right rulebook and executes decisioning (through the rules in the rulebook) to determine whether an action is warranted.
4. **Automation controller**: Finally, when the decision process is complete an action is required, the rulebook action request is sent to automation controller for action. The action can be a playbook that is called, or a workflow to orchestrate a sequence of jobs.

Figure 2 provides an overview of how the process works.  It shows a Splunk alert, but can be from any event source you choose.

[![Figure 2: How Event-Driven Ansible works as an additional automation mode in Ansible Automation Platform. ](https://www.redhat.com/rhdc/managed-files/image2_164.png)](https://www.redhat.com/rhdc/managed-files/image2_164.png)

Enhanced event-driven automation capabilities have been added to Ansible Automation Platform. It's something to consider, whether you're looking for enhanced operational control for production operations, expanding event-driven automation at scale, or making your move to AIOps.

I have provided additional learning and how-to information throughout this blog, but there is an additional on demand webinar that I strongly recommend you watch. This webinar covers these features and includes a demo by yours truly.  We also had a customer guest on this webinar. He is an early adopter of Event-Driven automation with Ansible Automation Platform and talked about his very advanced fact gathering and smoke-test response for issues. You can also further your learning journey on the [Event-Driven Ansible web page](http://redhat.com/event-driven-ansible) that contains a series of resources.

 [Watch the webinar](https://www.redhat.com/en/events/webinar/whats-new-ansible-automation-platforms-event-driven-ansible)

---

[![Nuno Martins](https://www.redhat.com/rhdc/managed-files/styles/media_thumbnail/private/Nuno%20Martins.webp?itok=PiVBGqLN)](https://www.redhat.com/en/authors/nuno-martins)

[### Nuno Martins

Technical Marketing Manager, Red Hat Ansible Automation Platform](https://www.redhat.com/en/authors/nuno-martins)

Nuno is a Technical Marketing Manager for the Ansible Automation Platform. He is a Red Hat Certified Architect and a Certified Instructor with over 15 years of experience in multiple technologies. Currently based in South Africa, he has international experience with having worked all over Europe and Africa.

:host{display:inline-flex;position:relative;z-index:0;align-items:center;max-width:max-content;border-radius:var(--rh-border-radius-default,3px)}::slotted(:is(a,button,input)),a{vertical-align:middle!important;word-break:break-word!important;white-space:normal!important;display:inline!important;color:inherit!important;font-family:inherit!important;font-size:inherit!important;font-weight:inherit!important;line-height:inherit!important;text-decoration:var(--\_text-decoration)!important;text-underline-offset:var(--\_text-underline-offset)!important;z-index:2!important}::slotted(a):after,a:after{display:block;content:"";position:absolute;inset:0;z-index:3}::slotted(button),::slotted(input){background-color:initial;border:none;margin:0;padding:0;text-align:left}#container{position:relative;white-space:var(--\_rh-cta-white-space,nowrap);color:var(--\_color);font-family:var(--rh-font-family-heading,RedHatDisplay,"Red Hat Display",Helvetica,Arial,sans-serif);font-size:var(--rh-font-size-body-text-lg,1.125rem);font-weight:var(--rh-font-weight-heading-bold,700);line-height:var(--rh-line-height-body-text,1.5);background-color:var(--\_background-color);border-color:var(--\_border-color,#0000);border-radius:var(--rh-border-radius-default,3px);border-width:var(--rh-border-width-sm,1px);--\_icon-size:var(--rh-icon-size,var(--rh-font-size-body-text-lg,1.125rem))}#container:has(rh-icon){padding-inline-end:calc(var(--rh-icon-size) + var(--rh-space-md, 8px) + 2px)}#container{--rh-color-surface:var(--\_background-color)!important;--\_arrow-size:13px;--\_rh-icon-plus-padding:calc(5px + var(--rh-icon-size))}:dir(rtl){text-align:right}rh-icon{vertical-align:middle;margin-inline-start:var(--rh-space-md,8px);display:inline-block;fill:currentcolor;translate:0 0;transition:translate var(--\_trans);--\_trans:var(--rh-animation-speed,0.3s) var(--rh-animation-timing,cubic-bezier(0.465,0.183,0.153,0.946))}#container:dir(rtl) rh-icon{rotate:180deg}::slotted(:focus),:host(:is(:focus,:focus-within)) ::slotted(:is(a,button,input)),a:focus,a:focus-within{outline:none!important}:host(:is(:focus,:focus-within)){outline:var(--rh-border-width-md,2px) solid var(--rh-cta-focus-container-outline-color,var(--rh-cta-focus-outline-color));outline-offset:2px}:host(:is(:focus,:focus-within)) #container{--\_background-color:var(--rh-cta-focus-background-color);--\_color:var(--\_focus-color);--\_text-decoration:var(--rh-cta-focus-text-decoration,var(--\_focus-text-decoration));--\_text-underline-offset:var(--rh-cta-focus-text-underline-offset,var(--rh-cta-hover-text-underline-offset));border-color:var(--\_focus-border-color);background-color:var(--\_focus-container-background-color,var(--\_focus-background-color));color:var(--rh-cta-focus-color,var(--\_color));outline:var(--rh-border-width-sm,1px) solid var(--\_focus-inner-border-color);outline-offset:-3px}:host(:hover) #container{color:var(--\_hover-color);border-color:var(--\_hover-border-color);background-color:var(--rh-cta-hover-background-color,var(--\_hover-background-color));--\_text-decoration:var(--rh-cta-hover-text-decoration,var(--\_hover-text-decoration));--\_text-underline-offset:var(--rh-cta-hover-text-underline-offset)}:host(:hover) #container rh-icon{translate:3px 0}:host(:hover) #container:dir(rtl) rh-icon{translate:-3px 0}:host(:active) #container{background-color:var(--\_background-color);color:var(--\_active-color);--\_background-color:var(--rh-cta-background-color,var(--rh-cta-active-container-background-color,var(--rh-cta-active-background-color)));outline:var(--rh-border-width-sm,1px) solid var(--\_active-inner-border-color);outline-offset:-3px}:host([variant]) #container{font-size:var(--rh-font-size-body-text-md,1rem);border-radius:var(--rh-border-radius-default,3px);border-width:var(--rh-border-width-sm,1px);padding-inline:var(--rh-space-2xl,32px);padding-block:var(--rh-space-lg,16px)}:is(:host([variant]) #container) ::slotted(:is(a,button,input)),:is(:host([variant]) #container) a{display:inline-flex!important;text-align:center!important}.icon:is(:host([variant]) #container) ::slotted(:is(a,button,input)),.icon:is(:host([variant]) #container) a{display:inline!important}.icon:is(:host([variant]) #container) rh-icon{margin-inline-start:var(--rh-space-md,8px)}.svg:is(:host([variant]) #container) ::slotted(:is(a,button,input)),.svg:is(:host([variant]) #container) a{--\_arrow-plus-padding:calc(var(--rh-space-md, 8px) + var(--\_arrow-size));padding-inline-end:calc(var(--\_arrow-plus-padding) + var(--rh-space-xl, 24px))!important}:is(:host([variant$=ary]) #container) ::slotted(:is(a,button,input)),:is(:host([variant$=ary]) #container) a{font-size:var(--rh-cta-font-size-priority,var(--rh-font-size-body-text-md,1rem))}:host(:not([variant])) #container{--\_background-color:var(--rh-cta-background-color,#0000);--\_border-color:var(--rh-cta-border-color,#0000);--\_color:var(--rh-cta-color,var(--rh-color-interactive-primary-default));--\_hover-background-color:var(--rh-cta-hover-background-color,#0000);--\_hover-border-color:var(--rh-cta-hover-border-color,#0000);--\_hover-color:var(--rh-cta-hover-color,var(--rh-color-interactive-primary-hover));--\_hover-text-decoration:var(--rh-cta-hover-text-decoration,none);--\_focus-background-color:var(--rh-cta-focus-background-color,#0000);--\_focus-container-background-color:light-dark(var(--rh-cta-focus-container-background-color,#0066cc1a),var(--rh-cta-focus-container-background-color,#73bcf740));--\_focus-border-color:var(--rh-cta-focus-border-color,#0000);--\_focus-color:var(--rh-cta-focus-color,var(--rh-color-interactive-primary-default));--\_focus-inner-border-color:var(--rh-cta-focus-inner-border-color,#0000);--\_focus-text-decoration:var(--rh-cta-focus-text-decoration,none);--\_active-container-background-color:light-dark(var(--rh-cta-active-container-background-color,#0066cc1a),var(--rh-cta-active-container-background-color,#73bcf740));--\_active-inner-border-color:var(--rh-cta-active-inner-border-color,#0000);--\_active-text-decoration:var(--rh-cta-active-text-decoration,none)}:host([variant=primary]) #container{border-style:solid;--\_background-color:var(--rh-cta-background-color,var(--rh-color-brand-red));--\_border-color:var(--rh-cta-border-color,var(--rh-color-brand-red));--\_color:var(--rh-cta-color,var(--rh-color-text-primary-on-dark,#fff));--\_active-color:var(--rh-cta-color,var(--rh-color-text-primary-on-dark,#fff));--\_hover-background-color:var(--rh-cta-hover-background-color,var(--rh-color-brand-red-dark,#a60000));--\_hover-border-color:var(--rh-cta-hover-border-color,var(--rh-color-brand-red-dark,#a60000));--\_hover-color:var(--rh-cta-hover-color,var(--rh-color-text-primary-on-dark,#fff));--\_focus-background-color:var(--rh-cta-focus-background-color,var(--rh-color-brand-red-dark,#a60000));--\_focus-border-color:var(--rh-cta-focus-border-color,var(--rh-color-brand-red-dark,#a60000));--\_focus-color:var(--rh-cta-focus-color,var(--rh-color-text-primary-on-dark,#fff))!important;--\_focus-inner-border-color:var(--rh-cta-focus-inner-border-color,var(--rh-color-text-primary-on-dark,#fff));--\_focus-text-decoration:var(--rh-cta-focus-text-decoration,none);--\_active-background-color:var(--rh-cta-active-background-color,var(--rh-color-brand-red-dark,#a60000));--\_active-inner-border-color:var(--rh-cta-active-inner-border-color,var(--rh-color-text-primary-on-dark,#fff))}:host([variant=secondary]) #container{border-style:solid;--\_background-color:var(--rh-cta-background-color,#0000);--\_border-color:var(--rh-cta-border-color,var(--rh-color-border-strong));--\_color:light-dark(var(--rh-cta-color,var(--rh-color-text-primary-on-light,#151515)),var(--rh-cta-color,var(--rh-color-text-primary-on-dark,#fff)));--\_hover-background-color:light-dark(var(--rh-cta-hover-background-color,var(--rh-color-surface-darkest,#151515)),var(--rh-cta-hover-background-color,var(--rh-color-surface-lightest,#fff)));--\_hover-border-color:var(--rh-cta-hover-border-color,var(--rh-color-border-strong));--\_hover-color:light-dark(var(--rh-cta-hover-color,var(--rh-color-text-primary-on-dark,#fff)),var(--rh-cta-hover-color,var(--rh-color-text-primary-on-light,#151515)));--\_focus-background-color:light-dark(var(--rh-cta-focus-background-color,var(--rh-color-surface-lighter,#f2f2f2)),var(--rh-cta-focus-background-color,var(--rh-color-surface-dark,#383838)));--\_focus-border-color:var(--rh-cta-focus-border-color,var(--rh-color-border-strong));--\_focus-color:var(--rh-color-text-primary);--\_focus-inner-border-color:var(--rh-cta-focus-inner-border-color,var(--rh-color-border-strong));--\_focus-text-decoration:var(--rh-cta-focus-text-decoration,none);--\_active-color:var(--rh-cta-active-color,var(--rh-color-text-primary));--\_active-background-color:light-dark(var(--rh-cta-active-background-color,var(--rh-color-border-strong)),var(--rh-cta-active-background-color,var(--rh-color-surface-lightest,#fff)));--\_active-inner-border-color:light-dark(var(--rh-cta-active-inner-border-color,var(--rh-color-surface-light,#e0e0e0)),var(--rh-cta-active-inner-border-color,var(--rh-color-border-strong-on-light,#151515)))}:host([variant=brick]){display:inline-block!important;max-width:100%;width:100%}:host([variant=brick]) #container{border-style:solid;font-family:var(--rh-font-family-body-text,RedHatText,"Red Hat Text",Helvetica,Arial,sans-serif);font-weight:var(--rh-font-weight-body-text-regular,400);display:flex;flex-flow:row wrap;gap:var(--rh-space-md,8px);justify-content:center;align-items:center;--\_background-color:var(--rh-cta-background-color,#0000);--\_border-color:var(--rh-cta-border-color,var(--rh-color-border-subtle));--\_color:var(--rh-cta-color,var(--rh-color-interactive-primary-default));--\_hover-background-color:light-dark(var(--rh-cta-hover-background-color,var(--rh-color-surface-lighter,#f2f2f2)),var(--rh-cta-hover-background-color,var(--rh-color-surface-darker,#1f1f1f)));--\_hover-border-color:var(--rh-cta-hover-border-color,var(--rh-color-border-subtle));--\_hover-color:var(--rh-cta-hover-color,var(--rh-color-interactive-primary-hover));--\_hover-text-decoration:light-dark(var(--rh-cta-hover-text-decoration,none),var(--rh-cta-hover-text-decoration,underline));--\_focus-color:var(--rh-cta-focus-color,var(--rh-color-interactive-primary-default));--\_focus-border-color:var(--rh-cta-focus-border-color,var(--rh-color-border-subtle));--\_focus-inner-border-color:var(--rh-cta-focus-inner-border-color,var(--rh-color-border-subtle));--\_focus-text-decoration:light-dark(var(--rh-cta-focus-text-decoration,none),var(--rh-cta-focus-text-decoration,none));--\_active-background-color:light-dark(var(--rh-cta-active-background-color,var(--rh-color-surface-lighter,#f2f2f2)),var(--rh-cta-active-background-color,var(--rh-color-surface-darker,#1f1f1f)));--\_active-inner-border-color:var(--rh-cta-active-inner-border-color,var(--rh-color-border-subtle));--\_active-text-decoration:light-dark(var(--rh-cta-active-text-decoration,none),var(--rh-cta-active-text-decoration,underline))}.icon:is(:host([variant=brick]) #container) rh-icon{margin-inline:0}@supports not (translate:0 0){rh-icon{transform:translate(0);transition:transform var(--\_trans)}#container:dir(rtl) rh-icon{transform:translate(0) rotate(180deg)}:host(:hover) #container rh-icon{transform:translate(3px)}:host(:hover) #container:dir(rtl) rh-icon{transform:translate(-3px) rotate(180deg)}}:host{line-height:0;aspect-ratio:1/1;display:inline-flex;place-content:center}#container{display:contents}svg{width:var(--rh-icon-size,var(--rh-size-icon-01,16px));fill:currentcolor;aspect-ratio:1/1}.standard svg{width:var(--rh-icon-size,var(--rh-size-icon-04,40px))}.microns svg{min-width:8px;max-width:12px;width:var(--rh-icon-size,12px)}[More from this author](https://www.redhat.com/en/authors/nuno-martins)

:host { color-scheme: inherit; }
:host([color-palette^="dark"]) { color-scheme: only dark; }
:host([color-palette^="light"]) { color-scheme: only light; }
:host([color-palette="lightest"]) { --rh-color-surface: var(--rh-color-surface-lightest, #ffffff); }
:host([color-palette="lighter"]) { --rh-color-surface: var(--rh-color-surface-lighter, #f2f2f2); }
:host([color-palette="light"]) { --rh-color-surface: var(--rh-color-surface-light, #e0e0e0); }
:host([color-palette="dark"]) { --rh-color-surface: var(--rh-color-surface-dark, #383838); }
:host([color-palette="darker"]) { --rh-color-surface: var(--rh-color-surface-darker, #1f1f1f); }
:host([color-palette="darkest"]) { --rh-color-surface: var(--rh-color-surface-darkest, #151515); }:host{display:block;container-name:card;container-type:inline-size;width:100%;height:max-content}#body.empty,#footer.empty,#header.empty,#image.empty{display:none!important}::slotted(\*){line-height:inherit}::slotted(a){color:var(--rh-color-interactive-primary-default)}::slotted(a:hover){color:var(--rh-color-interactive-primary-hover)}::slotted(a:focus-within){color:var(--rh-color-interactive-primary-focus)}::slotted(a:active){color:var(--rh-color-interactive-primary-active)}::slotted(a:visited){color:var(--rh-color-interactive-primary-visited-default)}::slotted(a:visited:hover){color:var(--rh-color-interactive-primary-visited-hover)}::slotted(a:visited:focus-within){color:var(--rh-color-interactive-primary-visited-focus)}::slotted(a:visited:active){color:var(--rh-color-interactive-primary-visited-active)}#container{--\_header-bg:light-dark(var(--rh-card-header-background-on-light,#0000),var(--rh-card-header-background-on-dark,#0000));align-self:stretch;display:flex;flex-direction:column;justify-items:flex-start;overflow:hidden;border-radius:var(

--\_border-radius,var(--rh-border-radius-default,3px)
);font-family:var(--rh-font-family-body-text,RedHatText,"Red Hat Text",Helvetica,Arial,sans-serif)!important;line-height:var(--rh-line-height-body-text,1.5);border-style:solid;border-width:var(--rh-border-width-sm,1px);border-color:var(--rh-color-border-subtle);width:100%;height:100%;background-color:light-dark(var(--\_card-background,var(--rh-color-surface-lightest,#fff)),var(--\_card-background,var(--rh-color-surface-darkest,#151515)));color:var(--rh-color-text-primary)}#container.dark,#container.darker,#container.darkest,#container.light,#container.lighter,#container.lightest{--\_card-background:var(--rh-color-surface)}#body,#footer,#header{margin-inline:var(--rh-space-xl,24px)}#body ::slotted(:is(h1,h2,h3,h4,h5,h6)),#header ::slotted(:is(h1,h2,h3,h4,h5,h6)){font-family:var(--rh-font-family-heading,RedHatDisplay,"Red Hat Display",Helvetica,Arial,sans-serif)}#image ::slotted(\*){display:block;max-width:100%}#header{display:flex;flex-direction:column;gap:var(--rh-space-lg,16px);box-sizing:border-box;font-family:var(--rh-card-heading-font-family,var(--rh-font-family-heading,RedHatDisplay,"Red Hat Display",Helvetica,Arial,sans-serif))!important;font-size:var(--rh-card-heading-font-size,var(--rh-font-size-heading-sm,1.5rem));font-weight:var(--rh-card-heading-font-weight,var(--rh-font-weight-body-text-medium,500))!important;margin-block-start:var(--rh-space-xl,24px);background-color:var(--\_header-bg,#0000)}#body{margin-block:var(--rh-space-2xl,32px) var(--rh-space-xl,24px)}#body:has(+.empty){margin-block-end:var(--rh-space-2xl,32px)}#footer{display:flex;gap:.5em;margin-block:auto var(--rh-space-xl,24px)}#container #body ::slotted(:is(h1,h2,h3,h4,h5,h6)),#container #header ::slotted(:is(h1,h2,h3,h4,h5,h6)){font-family:inherit!important;font-weight:inherit!important;line-height:var(--rh-line-height-heading,1.3)!important}#header ::slotted(:is(h1,h2,h3,h4,h5,h6)){font-size:inherit!important;margin:unset!important}#body ::slotted(:is(h1,h2,h3,h4,h5,h6)){font-size:var(--rh-card-heading-font-size,var(--rh-font-size-heading-sm,1.5rem))!important}#body ::slotted(:not([slot]):first-child){margin-block-start:0}#body ::slotted(:not([slot]):last-child){margin-block-end:0}@container card (max-width: 767px){#body{margin-block:var(--rh-space-xl,24px)}}@container card (min-width: 768px){#body,#footer,#header{margin-inline:var(--rh-space-2xl,32px)}#body,#header{margin-block-start:var(--rh-space-2xl,32px)}#footer{margin-block-end:var(--rh-space-2xl,32px)}}:host([variant=promo]){display:block;container-name:card promo}#container.promo{--\_promo-heading-font-weight:var(--rh-card-heading-font-weight,var(--rh-font-weight-body-text-medium,500));--\_promo-heading-size:var(--rh-card-heading-font-size,var(--rh-font-size-heading-xs,1.25rem));--\_promo-paragraph-font-size:var(--rh-font-size-body-text-lg,1.125rem);--\_promo-paragraph-margin-block-end:var(--rh-space-lg,16px);--\_promo-standard-inline-padding:var(--rh-space-2xl,32px);background-color:light-dark(var(--rh-color-surface-lightest,#fff),var(--rh-color-surface-darkest,#151515));height:auto}#container.promo:not(.standard,.image){grid-template-columns:auto}.promo #body{margin:var(--rh-space-2xl,32px)}.promo.image #body{order:-5}.promo.header #header{margin:0;margin-block-end:var(--rh-space-lg,16px)}.promo.footer #footer{margin-block:var(--rh-space-xl,24px) 0;margin-inline:0}.promo #header ::slotted(\*){font-family:var(--rh-card-heading-font-family,var(--rh-font-family-heading,RedHatDisplay,"Red Hat Display",Helvetica,Arial,sans-serif))!important;font-size:var(--\_promo-heading-size)!important;font-weight:var(--\_promo-heading-font-weight)!important;margin-block:0 var(--\_promo-heading-margin-block-end)!important}.promo:is(.image,.header) #body ::slotted(p){font-size:var(--\_promo-paragraph-font-size)!important;margin-block-end:var(--\_promo-paragraph-margin-block-end)!important}#container.promo.standard{background-color:light-dark(var(--rh-color-surface-lighter,#f2f2f2),var(--rh-color-surface-darker,#1f1f1f));display:flex;padding:var(--\_promo-standard-inline-padding);width:auto}.promo.standard #body{display:contents}.promo.standard #body ::slotted(:not([slot])){font-family:var(--rh-card-heading-font-family,var(--rh-font-family-heading,RedHatDisplay,"Red Hat Display",Helvetica,Arial,sans-serif))!important;font-size:var(--rh-font-size-body-text-xl,1.25rem)!important;font-weight:var(--rh-font-weight-body-text-medium,500);line-height:var(--rh-line-height-heading,1.3)!important}:host([variant=promo][full-width]) #container{border-color:#0000;padding-block:var(--rh-space-4xl,64px);padding-inline:var(--rh-space-lg,16px);width:auto}:host([variant=promo][full-width]) #body{margin:0}:host([variant=promo][full-width]) #body ::slotted(p){--\_promo-paragraph-font-size:var(--rh-font-size-body-text-md,1rem)}:host([variant=promo][full-width]) #header ::slotted(\*){--\_promo-heading-size:var(--rh-card-heading-font-size,var(--rh-font-size-body-text-2xl,1.5rem))}:host([variant=promo][full-width]) .image #footer{margin-block-end:var(--rh-space-2xl,32px)}@container promo (min-width: 768px){#container.promo{align-items:center;display:grid;grid-template-columns:2fr 1fr;min-height:250px}.promo #image{justify-self:end}.promo #body{margin:var(--rh-space-3xl,48px);max-width:70ch}.promo #header ::slotted(\*){--\_promo-heading-size:var(--rh-card-heading-font-size,var(--rh-font-size-heading-sm,1.5rem))}#container.promo.standard{--\_promo-standard-inline-padding:var(--rh-space-3xl,48px);column-gap:var(--rh-space-xl,24px);flex-direction:row;justify-content:space-between;min-height:auto}.promo.standard #footer{flex:0 0 auto;margin-block:0}:host([variant=promo][full-width]) #container{column-gap:var(--rh-space-2xl,32px);min-height:auto;padding-inline:var(--rh-space-4xl,64px)}:host([variant=promo][full-width]) #body ::slotted(p){--\_promo-paragraph-font-size:var(--rh-font-size-body-text-lg,1.125rem)}:host([variant=promo][full-width]) #header ::slotted(\*){--\_promo-heading-size:var(--rh-card-heading-font-size,var(--rh-font-size-heading-md,1.75rem))}:host([variant=promo][full-width]) .image #footer{margin-block-end:0}}@container promo (min-width: 1200px){:host([variant=promo][full-width]) #container{padding-inline:var(--rh-space-7xl,128px)}}

<!-- blog-enrichment:related -->

> [!related]
> **More from the team**
>
> - [Automating post-quantum cryptography discovery with scoped remediation](/blog/automate-pqc-discovery-remediation-ansible/)
> - [Automate security risk management across enterprise IT operations](/blog/automate-security-risk-management-across-enterprise-it-operations/)
> - [Moving Lightwell patches into production by orchestrating the release lifecycle](/blog/moving-lightwell-patches-production-orchestrating-release-lifecycle/)

<!-- blog-enrichment:related-end -->
