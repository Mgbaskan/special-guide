<h1 align="center">Special Guide — Desktop ERP Prototype</h1>

<p align="center">A Python desktop ERP prototype for customer management, operational dashboards and local business records.</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square" />
  <img alt="Tkinter" src="https://img.shields.io/badge/Tkinter-334155?style=flat-square" />
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-003B57?style=flat-square" />
  <a href="LICENSE"><img alt="License: Apache 2.0" src="https://img.shields.io/badge/License-Apache%202.0-64748b?style=flat-square" /></a>
</p>

## Overview

Special Guide explores a desktop-based enterprise resource planning (ERP) workflow using a Tkinter interface and a local SQLite database. It combines a customer management module with a dashboard and an initial database model for broader business operations.

## Features

- Customer records, filtering, editing and CSV export
- Dashboard with operational summaries and Matplotlib charts
- Local SQLite storage with schema initialization
- First-run administrator password setup, salted PBKDF2 authentication, module permissions and audit logging
- Read-only supplier, product, sales, inventory, invoice and report views
- A shared desktop UI theme and keyboard shortcuts

## Getting started

Requires Python 3 with Tkinter available.

```bash
git clone https://github.com/Mgbaskan/special-guide.git
cd special-guide
python -m pip install tkcalendar matplotlib
python human_resources.py
```

The application initializes `erp_advanced.db` locally. On first launch, choose an administrator password of at least 12 characters and sign in as `admin`. Existing SHA-256 password records require a new password after successful authentication. Back up existing databases before upgrading.

## Project structure

| Path | Purpose |
| --- | --- |
| [human_resources.py](human_resources.py) | Desktop UI, database schema and business logic |
| [LICENSE](LICENSE) | Apache 2.0 license |

## Current scope

This is a prototype, not a production ERP. Customer management and dashboard workflows are the primary implemented scope. Supplier, product, sales, inventory, invoice and report screens expose read-only data; sales order creation, purchasing, full inventory/invoicing workflows and administrative settings are not implemented. Module and action permission checks are enforced in the UI; local SQLite access remains outside this security boundary. The full GUI and existing database upgrades still require integration testing. Do not use real business or personal data until validated.

## License

See [LICENSE](LICENSE) for the Apache 2.0 license.
