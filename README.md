<!--
SPDX-FileCopyrightText: 2026 Univention GmbH
SPDX-License-Identifier: AGPL-3.0-only
-->

<img src="logos/LOGO_NUBUS_OHNE_RAND_RGB_GRAU.png" width="475" alt="Univention Nubus logo" />

# Univention Nubus IAM and Portal

## Introduction

**Modular identity and access management**

Nubus is a modular open source solution
for centralized identity and access management (IAM) in organizations.
It enables the management of user identities, access rights, and applications
through a central web portal.
Users benefit from integrated single sign-on (SSO),
allowing seamless access to connected systems without repeated logins.

Nubus supports operation in cloud environments, on-premises,
and within hybrid IT infrastructures.
Built on open standards,
the solution is designed for use in privacy-sensitive environments.
Univention provides maintenance, support, and project-based services for Nubus.

<img src="images/nubus-portal-en.png" alt="A laptop shows the Nubus Portal with application tiles, and a tablet shows the user list of the UMC user management." />

### Key features

Nubus provides the following features:

* Central web portal for user management and access control
* SSO for integrated application access
* Self-service functions for users, for example, password changes and profile updates
* Management of user accounts, groups, roles, and permissions
* Interfaces for integration with external applications and directories
* Prebuilt integrations for common systems and services
* Scalable architecture for diverse deployment scenarios
* Open source technology with openly documented APIs
* Suitable for cloud, on-premises, and hybrid environments

### More about Nubus

Nubus is designed for organizations
with growing needs for centralized IAM.
It extends existing IT infrastructures
with standardized access control and user management.

For more information about Nubus,
see the [Nubus product page](https://www.univention.com/products/nubus/)
on the Univention website.

## About this repository

The source code of Univention Nubus is distributed across several repositories
following the modular architecture of Nubus.
This repository collects metadata
to give an overview of the sources of Nubus and Nubus itself.
You won't find any source code here.

## Install Univention Nubus

Univention Nubus supports two deployment methods:

* On *physical hardware or as a virtual machine*,
  you can install Univention Corporate Server (UCS),
  which includes all modules of Univention Nubus.
  * For the installation process,
    see the [UCS Manual](https://docs.software-univention.de/n/en/docs/manual.html).
  * For the release notes,
    see the [UCS Release Notes](https://docs.software-univention.de/n/en/docs/release-notes.html).
* On *Kubernetes*,
  you can install Univention Nubus using the provided Helm charts.
  * For the installation process,
    see the [Nubus for Kubernetes - Operation Manual](https://docs.software-univention.de/nubus-kubernetes-operation/latest/en/index.html).
  * For the release notes,
    see the [Nubus for Kubernetes - Release Notes](https://docs.software-univention.de/n/en/docs/nubus-kubernetes-release-notes.html).

## Univention Nubus core components and their repositories

This section only briefly describes the modules of Univention Nubus
to link to the main source repositories.
For more information about the software architecture of Univention Nubus,
see the [Nubus for Kubernetes - Architecture Manual](https://docs.software-univention.de/nubus-kubernetes-architecture/latest/en/index.html).

| Nubus component                          | Description                                                  | Source code |
| ---------------------------------------- | ------------------------------------------------------------ | ----------- |
| **Identity Store and Directory Service** | Stores RFC-compliant information about identities (users) and groups, as well as other information about the IT environment. Is a preconfigured deployment of OpenLDAP, including management of LDAP replication and schemas. | [Sources](https://github.com/univention/univention-corporate-server/tree/5.2-3/management/univention-ldap), [Docker and Helm](https://github.com/univention/container-ldap) |
| **Identity Provider**                    | Provides authentication, federation, and partial authorization services based on open standards, with a focus on SAML and OpenID Connect. Supports federation with other identity providers. Is a preconfigured deployment of Keycloak. | [Sources and Docker](https://github.com/univention/univention-keycloak-app), [Helm](https://github.com/univention/univention-keycloak-helm) |
| **Directory Manager**                    | Manages the content of the Identity Store, the OpenLDAP-based Directory Service. Provides APIs to manage the objects in the Directory Service ("CRUD" operations) and APIs to extend the capabilities (add more attributes to existing objects or add new objects to be managed). Is Python-based software implemented by Univention as Univention Directory Manager (UDM). | [Source](https://github.com/univention/univention-corporate-server/tree/5.2-3/management/univention-directory-manager-rest), [Docker and Helm](https://github.com/univention/container-udm-rest) |
| **Authorization Service**                | API helper to allow fine-grained authorization on APIs. Focused on internal use cases (APIs of Directory Manager, Portal, Self Service, and other components using the Univention Management Stack), but also available to other applications. Uses a preconfigured "Open Policy Agent" as backend. | [Sources](https://github.com/univention/guardian), [Helm](https://github.com/univention/guardian-helm) |
| **Provisioning Service**                 | Post-processing of events in Univention Nubus, focused on post-processing operations initiated in the Directory Manager. The service is extensible with plugins and allows implementing individual, asynchronous back-end tasks after events or changes have happened, for example, informing an application's API about CRUD operations on users and groups. Uses a preconfigured "NATS" as backend. | [Sources](https://github.com/univention/provisioning-api), [NATS Helm chart](https://github.com/univention/nats-helm) |
| **Intercom Service**                     | Connects back-end APIs and their consumers with transparent authentication for different authentication standards and methods. | [Sources](https://github.com/univention/intercom-service) |
| **Management UI**                        | User-friendly UI to access the functionality of the Directory Manager component and other modules. Focus is on administrative and user helpdesk tasks. Can be extended with additional modules. Implemented as UMC with a Python backend and Dojo and Vue.js frontends. | [Sources](https://github.com/univention/univention-corporate-server/tree/5.2-3/management/univention-management-console), [Docker and Helm](https://github.com/univention/container-umc) |
| **End User Self Service**                | User-friendly end-user UI to access personal information and settings stored in the Directory Manager component. Allows end users to change settings like contact information or avatar pictures. Is a frontend to UMC. | [Sources](https://github.com/univention/univention-corporate-server/tree/5.2-3/management/univention-self-service) |
| **Portal**                               | User-friendly web portal for end users to get an overview of the applications and services available to them. Eases the access using web-based SSO, integrates the Self Service, the Management UI, and optionally other web UIs. Has APIs to interact with applications to present additional information to the end user, like action items waiting for the current user in an application. Is mainly a frontend implemented using Vue.js. | [Sources](https://github.com/univention/univention-portal) |

## Univention Nubus extensions and packaged integrations

Univention Nubus provides various APIs
for extension and preconfiguration during deployments.
These are often used to add functionality to connect applications to the IAM.
For better maintainability,
you can bundle such extensions as *packaged integrations*,
which combine code like plugins or connectors
with preconfiguration of Nubus and deployment automation.
This repository doesn't list the packaged integrations.
You can find them at the following locations:

* [Packaged integrations](https://docs.software-univention.de/n/en/docs/packaged-integrations.html) for Kubernetes
* [Univention Integration Catalog](https://www.univention.com/products/app-catalog/) for UCS

## Contributing

To contribute to Univention Nubus,
follow the [contributing guide](https://github.com/univention/univention-corporate-server/blob/5.2-3/CONTRIBUTING.md)
on GitHub.
The [Code of Conduct](https://github.com/univention/univention-corporate-server/blob/5.2-3/CONTRIBUTING.md#code-of-conduct)
contains the guidelines that Univention expects project participants to follow.

For information about the software used and the various APIs provided,
see the [documentation for software developers](https://docs.software-univention.de/n/en/developers.html#page-developers).

## License

Univention Nubus is built on top of many existing open source projects
that use their own licenses.
The source code of all parts written by Univention is licensed under the AGPLv3
unless stated otherwise directly in the source code.
For more information, see the individual repositories.
