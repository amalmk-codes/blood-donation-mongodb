# 🩸 Blood Donation Management System (MongoDB Export)

This repository contains the **MongoDB export** of the Blood Donation Management System project.  
It is a **NoSQL version** of the relational database and includes all the necessary JSON files to import into MongoDB.

---

## 📂 MongoDB Exports Included

| File Name             | Description |
|-----------------------|-------------|
| `auditLogs.json`      | System audit logs |
| `bloodGroups.json`    | Blood group master data |
| `bloodInventory.json` | Hospital blood stock |
| `bloodRequests.json`  | Blood request records |
| `districts.json`      | District information |
| `donations.json`      | Donation records |
| `donors.json`         | Donor information |
| `hospitals.json`      | Hospital data |
| `recipients.json`     | Recipient information |
| `roles.json`          | User roles |
| `users.json`          | User authentication & details |

---

## ⚡ Usage

1. Install MongoDB locally or use [MongoDB Atlas](https://www.mongodb.com/cloud/atlas).  
2. Create a new database, e.g., `blood_donation`.  
3. Import each JSON file into the corresponding collection:

```bash
# Example for one collection
mongoimport --db blood_donation --collection donors --file donors.json --jsonArray
