# Architecture Diagrams

Visual documentation of the AMS Data Portal system architecture using Mermaid diagrams.

## Available Diagrams

### 📐 [Component Architecture](Diagrams-Component-Architecture)
System structure and component relationships:
- System overview
- Backend core components
- Storage agent architecture
- Policy management
- Data flow

### ✅ [Data Standards](Diagrams-Data-Standards)
How uploaded datasets are checked against the standard they declare:
- Declaring a standard
- Checking on upload, and quarantine

### 🔐 [Authentication Sequences](Diagrams-Sequence-Authentication)
Authentication and authorization flows:
- User login flow (OAuth2/OIDC)
- Token validation
- Admin operations
- Token refresh
- Service account flow
- User management
- Logout flow

### 🔔 [Notifications](Diagrams-Notifications)
How researchers are told their upload is stored:
- In the portal (navbar bell)
- By email, through a mail relay

### 💾 [Storage Access Sequences](Diagrams-Sequence-Storage-Access)
Storage operations and access control:
- File download (S3)
- File upload (S3)
- File tree loading
- Folder download (ZIP)
- Instance creation/deletion
- Access control patterns

---

## Viewing the Diagrams

These diagrams are written in **Mermaid** syntax and render automatically in:

- ✅ **GitHub/GitLab** - View directly in the repository
- ✅ **VS Code** - Install [Markdown Preview Mermaid Support](https://marketplace.visualstudio.com/items?itemName=bierner.markdown-mermaid)
- ✅ **Mermaid Live Editor** - [https://mermaid.live/](https://mermaid.live/) for editing

## Color Legend

- 🔵 **Blue (#4A90E2)** - Backend / Application Services
- 🔴 **Red (#E94B3C)** - Authentication / Keycloak
- 🟦 **Light Blue (#61DAFB)** - Frontend / React
- 🟡 **Yellow (#FFD700)** - Policy / Authorization
- 🟠 **Orange (#FF9900)** - External Storage (S3)
- 🟢 **Green (#90EE90)** - Success / Healthy States

---

**Last Updated:** 2025-10-23
**Branch:** backend-containerization
