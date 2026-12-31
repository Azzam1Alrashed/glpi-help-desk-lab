# Help Desk Ticketing System (GLPI) on Docker

A small help desk lab built with GLPI, an open-source IT service management and asset management tool. It runs in a VirtualBox virtual machine with Ubuntu Server and Docker, next to my [Windows Server Active Directory lab](https://github.com/Azzam1Alrashed/windows-server-active-directory-lab).

## What this lab covers

- Deploying GLPI with Docker Compose (GLPI and MySQL containers) on Ubuntu Server
- Ticket categories: Password Reset, Printer, Network, Software
- Service levels (SLA): Standard Support (8 hours) and Urgent (2 hours), both "Time to resolve"
- Business rules that assign an SLA to a ticket by priority
- IT asset inventory with the lab machines DC01 and CLIENT01
- Users with different profiles: a Self-Service employee and a Technician
- Test tickets opened by an employee and resolved by a technician
- Knowledge base articles for common issues (password reset, printer not printing)

## Environment

| Item | Value |
|---|---|
| Host | Windows with VirtualBox |
| VM | Ubuntu Server (2 CPU, 4 GB RAM, 25 GB disk) |
| Container runtime | Docker and Docker Compose |
| Application | GLPI (official image from the GLPI project) with a MySQL container |
| Access | Port forwarding from the host (8080) to the VM (80) |

## Setup

GLPI is deployed from the official GLPI Docker images project: https://github.com/glpi-project/docker-images

```bash
sudo apt update && sudo apt install -y docker.io docker-compose-v2 curl
mkdir glpi && cd glpi
curl --fail -o docker-compose.yml https://raw.githubusercontent.com/glpi-project/docker-images/main/docker-compose.example.yml
curl --fail -o .env https://raw.githubusercontent.com/glpi-project/docker-images/main/.env.example
docker compose up -d
```

GLPI installs its own database on first start. After that I opened `http://localhost:8080` from the host, changed the default password of the administrator account, and removed the other default accounts.

![Containers running](01-docker-compose-ps.png)

## Configuration

### Ticket categories

Four ITIL categories for the most common support requests.

![Ticket categories](02-ticket-categories.png)

### Service levels (SLA)

One service level group with two SLAs of type "Time to resolve": Standard Support (8 hours) and Urgent (2 hours).

![SLA list](03-sla-list.png)

### Business rules

Two ticket rules assign the SLA when a ticket is created: priority Major gets the 2 hour SLA and priority Medium gets the 8 hour SLA.

![SLA rules](04-sla-rules.png)

### Asset inventory

The two machines from my Active Directory lab were added as assets: DC01 (server) and CLIENT01 (desktop).

![Assets](05-assets.png)

### Users and profiles

Users `layla.tariq` (Self-Service profile, opens tickets) and `faisal.ali` (Technician profile, resolves tickets). The names match the users in my Active Directory lab, but the accounts are separate and are not synchronized.

![Users](06-users.png)

## Tickets

Test tickets were opened by the employee account and handled by the technician account: category, urgency and impact set, assigned to a technician, and closed with a solution.

![Ticket with SLA](07-ticket-sla.png)

![Solved ticket](08-ticket-solved.png)

## Knowledge base

Two articles with step-by-step fixes for common problems.

![Knowledge base](09-knowledge-base.png)

## What I learned

- A ticket priority in GLPI is calculated from urgency and impact, and the SLA rules depend on it.
- Business rules run when a ticket is created, so older tickets do not receive an SLA afterwards.
- Docker makes it quick to rebuild the same help desk environment from two files.
- A help desk is more useful when requests, assets and known solutions are kept in one place.

## Notes

This is a lab environment. All names, tickets and data are test data, and no real user information is used.
