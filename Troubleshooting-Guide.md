# Troubleshooting Guide – Exchange Server Recovery

This troubleshooting guide addresses common issues users may encounter while using Stellar Repair for Exchange, along with suggested solutions.

---

## ⚠️ Issue: Software Crashes While Saving PST

**Possible Causes:**
- Corrupt folder or item in the mailbox (e.g., Inbox)
- Antivirus or system process interfering with file write

**Solution:**
- Deselect the problematic folder (start with Inbox)
- Enable debug mode logs to identify the issue
- Run the software as Administrator

---

## ⚠️ Issue: Recovered PST Fails to Open in Outlook

**Possible Causes:**
- PST file was partially written due to I/O issue
- Outlook profile corruption

**Solution:**
- Use Microsoft ScanPST.exe to repair the PST
- Try importing the PST in a clean Outlook profile

---

## ⚠️ Issue: EDB File Does Not Load in Software

**Possible Causes:**
- File locked by another program (backup/antivirus)
- Insufficient permissions on file

**Solution:**
- Close all Exchange or backup services
- Move the EDB to a local drive with full permissions
- Check NTFS security settings

---

## ⚠️ Issue: Export is Extremely Slow

**Possible Causes:**
- Large mailbox size
- Exporting to a network drive

**Solution:**
- Export in batches of 5–10 mailboxes
- Use local disk for saving PSTs
- Apply filters (date range, subject, etc.) to reduce size

---

## ✅ Tips for Smooth Operation

- Always use the latest version of the software
- Keep Exchange services stopped during recovery
- Allocate sufficient RAM and CPU if dealing with large EDBs
- Ensure no disk space issues on export path

---

## 🔗 Related Pages

- [PST Export Workflows](./PST-Export-Workflows)
- [FAQ – Exchange Recovery](./FAQ---Exchange-Recovery)
- [Best Practices for Exchange Admins](./Best-Practices-for-Exchange-Admins)
