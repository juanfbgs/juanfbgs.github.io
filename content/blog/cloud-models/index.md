---
title: "On-premise vs IaaS vs PaaS vs SaaS"
date: 2026-12-07
description: "Four ways to run software, and who is responsible for what in each."
---

![Cloud Models](./cloud-models.png)

## On-premise

You own and run everything, from the hardware up to the application. You have full control over your infrastructure and how everything is configured.

## IaaS (Infrastructure as a Service)

The provider gives you virtual machines, networks and storage. You manage the operating system and everything above it.

Examples: AWS EC2, Azure Virtual Machines, Google Compute Engine.

You patch the OS, install the runtime and deploy the app.

## PaaS (Platform as a Service)

The provider also manages the operating system and the runtime. You bring your code and your data, and the platform runs it.

Examples: AWS Elastic Beanstalk, Google App Engine, Azure App Service.

You push the application and the platform handles servers, patching and scaling. The cost is less control: you can only use what the platform supports.

## SaaS (Software as a Service)

You use a finished application through a browser or an API. The provider runs everything.

Examples: Gmail, Slack, GitHub, Microsoft 365.

You manage your account, your settings and who has access to your data. You can't change how the software itself works.

## How to choose

- **On-premise:** strict legal or compliance rules.
- **IaaS:** you need control over the operating system and the setup, but not the hardware.
- **PaaS:** you want to focus on code and don't want to maintain servers.
- **SaaS:** the problem is already solved by a product, so don't build it yourself.
