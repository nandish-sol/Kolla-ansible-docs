# Kolla-Ansible Jinja2 Architecture Documentation

## Overview

This repository contains **comprehensive, deep-dive documentation** for the Kolla-Ansible architecture, with a specific focus on **Jinja2 template rendering**, variable resolution, and service interconnection.

The main document (`kolla_ansible_architecture.html`) is a complete reference guide covering every major component of Kolla-Ansible's templating system, from variable precedence to per-service configuration.

## What is Kolla-Ansible?

Kolla-Ansible is an OpenStack deployment tool that:
- Deploys OpenStack services as Docker containers
- Uses **Ansible playbooks** for orchestration
- Uses **Jinja2 templates** to generate service configuration files
- Supports both single-node and multi-node deployments
- Provides HA through Keepalived + HAProxy + Galera clustering

## Document Structure

The documentation is organized into the following sections:

### Foundation
- **What is Kolla-Ansible** - Core concepts and three-layer architecture
- **Repository Structure** - Directory layout and file organization
- **Template Engine Pipeline** - Complete flow from variables to rendered configs

### Core Systems
- **Variable Resolution** - Ansible precedence layers and variable sources
- **Config Generation Mechanism** - How `merge_configs` and templates work
- **HAProxy + Keepalived** - Load balancing and VIP management
- **TLS Termination** - External, internal, and backend TLS configuration
- **Error Handling** - Resilience patterns and fail-safes

### Infrastructure Services
- **MariaDB + Galera** - Database clustering and bootstrap
- **RabbitMQ** - Message queue configuration and HA
- **Memcached** - Token caching for Keystone
- **Ceph Integration** - Storage backend for Glance, Cinder, Nova

### OpenStack Services
Each service includes template files, configuration sections, and integration points:

- **Keystone** (Identity) - Authentication and service catalog
- **Glance** (Image Service) - Image storage with pluggable backends
- **Nova** (Compute) - Instance scheduling and hypervisor management
- **Neutron** (Network) - Network virtualization and plugin architecture
- **Cinder** (Block Storage) - Volume management with multiple backends
- **Heat** (Orchestration) - Infrastructure as code
- **Horizon** (Dashboard) - Web UI
- **Swift** (Object Storage) - Distributed object storage
- **Octavia** (LBaaS) - Load balancing as a service
- **Barbican** (Secrets) - Secret management
- **Designate** (DNS) - DNS as a service
- **Ironic** (Bare Metal) - Bare metal provisioning
- **Magnum** (Containers) - Container orchestration

### Deep Dives
Advanced topics including:
- Service interconnections and API routing
- Container config flow and health checks
- Networking model (provider/tunnel networks)
- Custom config merging and precedence
- Wireframes and flow diagrams
- Endpoint and port mapping
- Jinja2 custom filters
- Reconfigure and upgrade patterns
- Error flow matrices
- Complete service and API catalogues
- Per-service error handling
- Template reading maps
- Coverage boundaries

## Key Features of This Documentation

✅ **Complete Variable Mapping** - Shows exactly where every variable comes from and how it's used

✅ **Template Patterns** - Common Jinja2 patterns used throughout Kolla-Ansible with real examples

✅ **Service Decomposition** - Explains how multi-container services are configured from a single template

✅ **Integration Points** - Details how services authenticate, discover, and communicate with each other

✅ **Backend Selection** - Shows how Jinja2 conditionals choose between multiple storage/driver options

✅ **HA Patterns** - Covers clustering, VIP management, and health checks

✅ **Error Handling** - Multiple layers of error detection and recovery strategies

## How to Use This Documentation

### For Operators
- Reference the service-specific sections when configuring OpenStack
- Check "Variable Resolution" to understand config precedence
- Review "Custom Config Merging" for advanced customization

### For Developers
- Study the "Template Engine Pipeline" to understand the render flow
- Review service templates to learn Kolla's architectural patterns
- Check "Jinja2 Filters" for available template functions

### For Troubleshooting
- Use "Error Handling" section for common failure modes
- Check per-service configuration sections for valid options
- Review "Error Flow Matrix" for systematic debugging

## Key Concepts

### Variable Precedence (Lowest to Highest)
1. Role defaults (`roles/<svc>/defaults/main.yml`)
2. Group vars (`ansible/group_vars/all.yml`)
3. Host vars (`host_vars/<hostname>.yml`)
4. `globals.yml` (your primary config)
5. `passwords.yml` (auto-generated secrets)
6. CLI extra-vars (`-e key=val`)

### The Config Generation Flow
```
globals.yml + passwords.yml
        ↓
    Ansible merge
        ↓
    Jinja2 render (on control node)
        ↓
    /etc/kolla/<service>/
        ↓
    Bind mount into containers
        ↓
    Container reads config at startup
```

### Three Key Layers
- **Ansible Layer** - When/where/how (inventory, playbooks, roles)
- **Jinja2 Layer** - Variables → config files (templating engine)
- **Docker Layer** - Runtime isolation and deployment (containers)

## File Contents

### `kolla_ansible_architecture.html`
A single, comprehensive HTML document with:
- Embedded responsive styling
- Sidebar navigation
- Code examples with syntax highlighting
- Service chips and status badges
- Flow diagrams and wireframes
- Complete inline documentation

**Size**: ~300KB, fully self-contained
**Browser Support**: Modern browsers (Chrome, Firefox, Safari, Edge)

## Topics Covered in Detail

### Networking
- API interface, tunnel interface, storage interface
- Provider networks vs. overlay (VXLAN/GRE)
- Metadata service routing
- External network connectivity

### Authentication
- Keystone token providers (Fernet)
- Service-to-service authentication (keystone_authtoken)
- Token caching in Memcached
- Federation and Keystone plugins

### Storage
- Ceph RBD for Glance, Cinder, Nova, Gnocchi
- LVM backend for Cinder
- Swift object storage
- Ephemeral disk management

### Messaging
- RabbitMQ clustering and HA
- oslo.messaging transport URLs
- Durable queues and reconnect behavior

### Load Balancing
- HAProxy configuration generation
- Keepalived VRRP for VIP failover
- Frontend/backend routing
- Health check configuration

## Notes for Users

- This documentation assumes familiarity with **OpenStack**, **Ansible**, and **Jinja2**
- All examples are based on **Kolla-Ansible** master branch patterns
- Configuration options shown reflect current best practices
- Service versions and compatibility may vary by Kolla release

## Common Files Modified During Deployment

```
/etc/kolla/
├── globals.yml                          # Your primary config file
├── passwords.yml                        # Auto-generated secrets
└── <service>/                           # Per-service configs
    ├── config.json                      # Container entry config
    ├── <service>.conf                   # Service config (INI/YAML)
    └── ...other configs...
```

## Contributing

To update or extend this documentation:
1. Keep the HTML structure intact
2. Add sections to the sidebar nav
3. Use the defined CSS classes for consistency
4. Add new sections with proper heading hierarchy
5. Include real template examples from Kolla-Ansible source

## License

This documentation describes Kolla-Ansible, which is part of the **OpenStack Project** and is distributed under the **Apache License 2.0**.

## Additional Resources

- [Kolla-Ansible Official Docs](https://docs.openstack.org/kolla-ansible/)
- [Kolla-Ansible GitHub](https://github.com/openstack/kolla-ansible)
- [OpenStack Documentation](https://docs.openstack.org/)
- [Jinja2 Template Documentation](https://jinja.palletsprojects.com/)
- [Ansible Documentation](https://docs.ansible.com/)

---

**Last Updated**: 2026-05-07  
**Document Version**: 1.0  
**Status**: Complete Reference
