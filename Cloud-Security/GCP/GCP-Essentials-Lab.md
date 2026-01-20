# Lab Walkthrough: Google Cloud Fundamentals

##  Overview
This lab covers the foundational pillars of the Google Cloud Platform (GCP). It focuses on project management, identity access and service provisioning—key skills for any Cloud Security professional.

##  Objectives
* Navigate the Google Cloud Console and understand Project IDs.
* Manage Identity and Access Management (IAM) roles.
* Explore and enable Google Cloud APIs (Dialogflow).

---

##  Key Concept: The Google Cloud Project
A **Google Cloud Project** is the organizing entity for all resources. 
* **Project ID:** A globally unique identifier used to link resources and APIs.
* **Temporary Environments:** In a lab setting, these projects are ephemeral and deleted once the timer reaches `00:00:00`.

---

##  Task 1: Managing IAM Roles
Identity and Access Management (IAM) is the backbone of cloud security. I practiced the **Principle of Least Privilege** by managing basic roles.

### Basic Roles Overview
| Role | Permissions |
| :--- | :--- |
| **Viewer** | Read-only access; cannot modify state. |
| **Editor** | All viewer permissions + modify/delete resources. |
| **Owner** | All editor permissions + managing roles/billing. |

### How to Grant an IAM Role
1. Navigate to **IAM & Admin > IAM**.
2. Click **Grant Access**.
3. Add the Principal (user email) and select the desired role (e.g., `Project > Viewer`).
4. Click **Save** to apply permissions.

---

##  Task 2: Enabling APIs & Services
Google Cloud provides over 200+ APIs. To use a service like **Dialogflow** (for building conversational AI), the API must be explicitly enabled.

### Steps to Enable Dialogflow API
1. Go to **APIs & Services > Library**.
2. Search for `Dialogflow API`.
3. Click **Enable**.
4. **Verification:** Verified enablement via the Cloud Shell using:
   `gcloud services list --enabled | grep dialogflow`

---

##  Key Takeaways for Security & Forensics
* **Audit Trails:** Every action in IAM is logged, which is crucial for forensic investigations.
* **Credential Hygiene:** Always use Incognito mode or dedicated lab profiles to avoid credential "bleeding" between personal and professional accounts.
* **Least Privilege:** Always assign the most restrictive role necessary for a task (e.g., give a researcher `Viewer` rather than `Editor`).
