# FILE-RECOVERY-USING-AUTOPSY-SOFTWARE

## AIM
To use **Autopsy Digital Forensics Tool** to retrieve deleted files from a disk image.

---

## REQUIREMENTS
- **Operating System**: Windows 10/11, macOS, or Linux
- **Tool**: [Autopsy Digital Forensics](https://www.autopsy.com/)  
- **Test Data**: Disk image file (`disk.dd`, `disk.img`, `.E01`)

---

## ARCHITECTURE DIAGRAM
```mermaid
flowchart TD
    A[Disk Image / Physical Drive] --> B[Install Autopsy]
    B --> C[Create New Case in Autopsy]
    C --> D[Add Data Source: Disk Image]
    D --> E["Run File System & Data Recovery Modules"]
    E --> F[Locate Deleted Files in Results]
    F --> G[Recover and Export Deleted Files]
```
## DESIGN STEPS:
### Step 1:
Open Autopsy and create a new case with appropriate case details.

### Step 2:
Add a disk image as a data source and let Autopsy analyze the content.

### Step 3:
Navigate to the "Deleted Files" section in Autopsy and examine or recover the deleted files.

## PROGRAM:
### Install Autopsy
```bash
# Download Autopsy from:
# https://www.autopsy.com/
# Install following the setup wizard.
```
### Create a New Case
```
# File → New Case
# Enter Case Name: Deleted_File_Recovery
# Choose Base Directory: C:\Cases\Deleted_File_Recovery
# Click Finish
```
### Add Disk Image
```
# Add Data Source → Disk Image or VM File
# Browse to: C:\forensics\disk.dd
# Click Next
```
### Run Ingest Modules
```# Select:
# - File System Analysis
# - Keyword Search (optional)
# - Data Recovery / Carving
# Click Finish
```
### Locate Deleted Files
```
# Navigate to 'Deleted Files' section in the tree view
# Review metadata (size, hash, timestamps)
```
### Export Deleted Files
```
# Right-click → Extract File(s)
# Save to: C:\forensics\Recovered_Files\
```

## OUTPUT:
<img width="1920" height="1080" alt="Screenshot 2026-11-03 090556" src="https://github.com/user-attachments/assets/e2d80ae1-c113-45ec-bba6-681fcbf74563" />
<img width="1920" height="1080" alt="Screenshot 2026-11-03 090609" src="https://github.com/user-attachments/assets/3be7e4ea-b400-48c3-a153-13ebfa7a62bd" />
<img width="1920" height="1080" alt="Screenshot 2026-11-03 090751" src="https://github.com/user-attachments/assets/61549561-3811-46b2-a8bb-044a972f4f11" />
<img width="1920" height="1080" alt="Screenshot 2026-11-03 090801" src="https://github.com/user-attachments/assets/be332c19-ec7a-4f7a-a80e-a6b70e5e0af9" />
<img width="1920" height="1080" alt="Screenshot 2026-11-03 090840" src="https://github.com/user-attachments/assets/548f553c-712c-4742-a8de-358022469b27" />
<img width="1920" height="1080" alt="Screenshot 2026-11-03 090853" src="https://github.com/user-attachments/assets/2f96b9e6-50fd-41fc-b447-8a5a442574f9" />
<img width="1920" height="1080" alt="Screenshot 2026-11-03 091013" src="https://github.com/user-attachments/assets/72da13af-071c-4624-a10a-ef214165b0b6" />
<img width="1920" height="1080" alt="Screenshot 2026-11-03 091319" src="https://github.com/user-attachments/assets/9c3d5120-1298-4f0d-81f6-d81db0d34679" />
<img width="1920" height="1080" alt="Screenshot 2026-11-03 093220" src="https://github.com/user-attachments/assets/86feb730-40d7-41bb-b0e4-ef80a9ad5791" />
<img width="1920" height="1080" alt="Screenshot 2026-11-03 093230" src="https://github.com/user-attachments/assets/27ee7ad7-5406-45e2-984d-6cd08eb6237a" />
<img width="1920" height="1080" alt="Screenshot 2026-11-03 093434" src="https://github.com/user-attachments/assets/cdf724fd-65dc-41b9-972b-eea7477d73fa" />
<img width="1920" height="1080" alt="Screenshot 2026-11-03 093450" src="https://github.com/user-attachments/assets/79c8684d-d2ef-4860-9240-421846890024" />

## RESULT:
Deleted files were successfully retrieved and analyzed using Autopsy.
