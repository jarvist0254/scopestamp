# Technical Specifications & Data Privacy — ScopeStamp by JE Horizon

## Architectural Principles

1. **Local-First Execution:** All business logic, calculation engines, and file operations execute directly on the local machine.
2. **Zero Telemetry:** The application does not include third-party tracking pixels, behavioural analytics, or background telemetry beacons.
3. **Storage Isolation:** Application data is stored in the user's isolated local app directory using secure local storage (SQLite with atomic write transactions, Windows DPAPI encryption).
4. **Resilient Offline Operation:** Full functionality remains accessible without an active internet connection.

## Key Feature Matrix

### Itemized extra-work documentation covering labor, materials, and equipment.

Operates entirely within local process memory and writes directly to local storage.
### Direct attachment of evidentiary photos, PDF receipts, and customer messages.

Operates entirely within local process memory and writes directly to local storage.
### Cryptographic timestamping of all recorded modifications.

Operates entirely within local process memory and writes directly to local storage.
### Numbered change-order PDF generation ready for sign-off.

Operates entirely within local process memory and writes directly to local storage.
### Completely local database storage with zero external data sharing.

Operates entirely within local process memory and writes directly to local storage.


## Security & Integrity

- **Database Engine:** Embedded SQLite with Write-Ahead Logging (WAL) and foreign-key constraints.
- **Data Boundaries:** Zero customer data is uploaded to remote servers during regular usage.
