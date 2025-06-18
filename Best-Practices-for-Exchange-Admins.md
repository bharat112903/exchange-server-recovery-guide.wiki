# Best Practices for Exchange Admins – Recovery & Prevention

This page outlines recommended practices for Exchange administrators to ensure reliable recovery, minimize downtime, and reduce the risk of data loss during Exchange Server incidents.

---

## 🛡️ Before a Failure Happens

### 🔹 Maintain Regular Backups
- Take full and incremental backups of EDB files regularly.
- Test backups monthly to ensure restore integrity.

### 🔹 Monitor Server Health
- Use built-in Exchange tools to monitor disk I/O, memory usage, and event logs.
- Set alerts for Exchange-related errors or warnings.

### 🔹 Allocate Recovery Tools
- Keep a licensed copy of Stellar Repair for Exchange available for emergencies.
- Store product keys and installation files securely.

---

## 🛠️ During Recovery Operations

### 🔹 Work on a Copy of the EDB File
- Never run repair tools directly on the original file.
- Always work on a duplicate to prevent further damage.

### 🔹 Use Proper Export Locations
- Export PSTs to local drives, not over the network.
- Ensure at least 50 GB free space on the recovery disk.

### 🔹 Apply Filters for Large Mailboxes
- Use “Date”, “To”, “From” filters to reduce PST size and speed up export.

---

## ✅ After Recovery

### 🔹 Reimport PSTs Strategically
- Use Outlook import or PowerShell commands (`New-MailboxImportRequest`).
- Stagger imports for larger mailboxes to avoid performance dips.

### 🔹 Archive Historical Mailboxes
- Move older data to archive mailboxes or separate PSTs to maintain performance.

### 🔹 Document Recovery Actions
- Keep a record of:
  - Issue details
  - Tool used
  - Recovery duration
  - Any manual interventions

---

## 💡 Additional Tips

- Update Exchange Server regularly with patches and security updates.
- Train junior admins with simulated recovery scenarios.
- Subscribe to Exchange community forums and blogs for alerts.

---

## 🔗 Related Wiki Pages

- [Troubleshooting Guide](./Troubleshooting-Guide)
- [PST Export Workflows](./PST-Export-Workflows)
- [Exchange Server Recovery Overview](./Exchange-Server-Recovery-Overview)
