# Frappe Framework – Beginner Learning Notes

> Written to build strong fundamentals, understand architecture, crack interviews, and contribute to open-source projects.

---

## Table of Contents (Quick Navigation)

### Foundation

- [What is Frappe?](#-what-is-frappe)
- [Why Frappe?](#-why-companies-like-rtcamp-use-frappe)
- [Tech Stack](#-tech-stack)

### Architecture & Core Concepts

- [High-Level Architecture](#-high-level-architecture)
- [The Master Concept: DocTypes](#-the-master-concept-doctypes)

### Project Structure

- [Folder Structure](#-folder-structure-explained)
- [DocType Files Explained](#-doctype-files-detailed-breakdown)

### Building Blocks

- [Database & ORM](#-database--orm-basics)
- [APIs in Frappe](#-apis-in-frappe)
- [Hooks System](#-hookspy-framework-control-center)

### Practical Knowledge

- [Bench Commands](#-bench-commands-must-know)
- [Common Events](#-common-events-lifecycle)

### Interview Prep

- [Interview Q&A](#-interview-qampampampampampa)
- [Mental Models](#-mental-models-gold-for-interviews)

---

## What is Frappe?

**Simple Definition:**
Frappe is a full-stack, Python-based web framework that lets you build database-driven web applications (like ERPNext) without writing everything from scratch.

**In Technical Terms:**
Frappe = ORM + REST APIs + UI Framework + Authentication + Permissions

### Frappe Does This For You:

- 1. Creates database tables automatically
- 2. Generates REST APIs without writing code
- 3.  Builds web forms automatically
- 4.  Handles authentication & permissions
- 5.  Provides built-in security

### You Provide:

- Define data structure (DocTypes)
- Write business logic (Python)
- Add client-side behavior (JavaScript)

---

## Why Companies Use Frappe

| Feature               | Why It Matters                                        |
| --------------------- | ----------------------------------------------------- |
| **Rapid Development** | Build features 10x faster than traditional frameworks |
| **Built-in Security** | Permissions, validation, sanitization included        |
| **Metadata-Driven**   | UI generated from schema (less code)                  |
| **ORM**               | No raw SQL → less bugs                                |
| **Auto REST APIs**    | Every DocType becomes an API                          |
| **Open Source**       | Can contribute, modify, understand deeply             |
| **Enterprise Ready**  | Powers 10,000+ businesses                             |

---

## Tech Stack

```
Layer          Technology
─────────────────────────────
Frontend       HTML, CSS, JavaScript
Backend        Python (Frappe Framework)
Database       MariaDB / MySQL
API            REST (JSON)
CLI Tool       bench
ORM            Built-in (Frappe ORM)
```

---

## High-Level Architecture

### Visual Flow (MOST IMPORTANT)

```
┌─────────────────────────┐
│   Browser (UI)          │
│   ↓                     │
│   User clicks button    │
└────────────┬────────────┘
             │
             ↓ (JavaScript event)
┌─────────────────────────┐
│   Client-side Logic     │
│   (.js file)            │
│   ↓                     │
│   Validate, format      │
└────────────┬────────────┘
             │
             ↓ (HTTP Request)
┌─────────────────────────┐
│   REST API              │
│   /api/resource/...     │
└────────────┬────────────┘
             │
             ↓ (Python)
┌─────────────────────────┐
│   Frappe Controller     │
│   (.py file)            │
│   ↓                     │
│   validate()            │
│   before_save()         │
│   custom logic          │
└────────────┬────────────┘
             │
             ↓ (ORM)
┌─────────────────────────┐
│   Database Layer        │
│   frappe.get_all()      │
│   frappe.get_doc()      │
└────────────┬────────────┘
             │
             ↓ (SQL)
┌─────────────────────────┐
│   MariaDB / MySQL       │
│   tabStudent            │
│   tabOrder              │
└─────────────────────────┘
```

### What Happens When You Save a Form?

```
1. Form Fill ────→ 2. Client Validation (JS)
                     ↓
                  3. API Call
                     ↓
                  4. Server Validation (Python)
                     ↓
                  5. Business Logic
                     ↓
                  6. ORM (Database Layer)
                     ↓
                  7. Database Insert/Update
                     ↓
                  8. Response to Browser
```

---

## The Master Concept: DocTypes

###  What is a DocType?

**One concept, four purposes:**

```
DocType
  ├── Database Table (creates tabStudent)
  ├── Web Form (renders UI)
  ├── Python Class (business logic)
  └── REST API (auto-endpoints)
```

### Example: Student DocType

**Creates these automatically:**

- 1. Table: `tabStudent` (in database)
- 2.  Form: Web form at `/app/student`
- 3. APIs: `/api/resource/Student`
- 4. Permissions: Role-based access

### Types of DocTypes

| Type            | Purpose                  | Example                       |
| --------------- | ------------------------ | ----------------------------- |
| **Master**      | Permanent reference data | Student, Item, Employee       |
| **Transaction** | Daily operations         | Order, Invoice, Leave Request |
| **Child Table** | Nested data              | Order Items, Invoice Items    |
| **Single**      | Only one record          | Settings, Configuration       |

---

