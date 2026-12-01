# Analysis-of-the-Disk-Structure-using-Sleuth-Kit

## AIM:
To analyze the disk structure of a given disk image using Sleuth Kit tools in Kali Linux.

## REQUIREMENTS
- **Operating System**: Windows 10/11 or Kali Linux
- **Tools**:  
  - [The Sleuth Kit for Windows](https://sleuthkit.org/)  
  - Optional GUI: [Autopsy Forensic Browser](https://www.autopsy.com/)
- **Test Data**: Disk image file (`disk.dd`, `disk.img`, `.E01`)

## ARCHITECTURE DIAGRAM
```mermaid
flowchart TD
    A[Disk Image / Physical Disk] --> B[mmls - Partition Analysis]
    B --> C[fsstat - File System Metadata]
    C --> D[fls - File Listing]
    D --> E[icat - File Recovery]
    E --> F[Recovered Data / Metadata Report]
```
## DESIGN STEPS:
### Step 1:
- Obtain or create a disk image file (e.g., disk.dd) to analyze.
- Open the terminal in Kali Linux.

### Step 2:
Use Sleuth Kit tools like:
 - mmls → Examine the partition layout.
 - fsstat → View file system details.
 - fls → Get file listing.
 - icat → Recover files using inode numbers.
### Step 3:
Interpret the output to understand:
 - Partition table layout
 - File system metadata (block size, creation time, etc.)
 - Deleted and allocated files
 - Inode-based file recovery

## PROGRAM:
Sleuth Kit Disk Analysis Commands
### Partition Analysis
```bash
mmls disk.dd
```
### File System Metadata
```bash
fsstat -o 2048 disk.dd
```
### File Listing
```bash
fls -o 2048 disk.dd
```
### File Recovery
```bash
icat -o 2048 disk.dd 4 > recovered_file.txt
```
- Recovers the file associated with inode 4.
## SAMPLE WORKFLOW (Windows)
```bash
# Step 1: View partitions
mmls.exe C:\forensics\disk.dd

# Step 2: View file system details
fsstat.exe -o 2048 C:\forensics\disk.dd

# Step 3: List files
fls.exe -r -o 2048 C:\forensics\disk.dd

# Step 4: Recover a file
icat.exe -o 2048 C:\forensics\disk.dd 6 > C:\forensics\image.jpg
```
## OUTPUT:


<img width="228" height="64" alt="image" src="https://github.com/user-attachments/assets/2cb70a4e-588c-4cb6-928d-7c3b605c953b" />

.


<img width="508" height="96" alt="image" src="https://github.com/user-attachments/assets/23f5053f-ed52-42ce-a242-b4f3f5e647c7" />

.


<img width="550" height="240" alt="image" src="https://github.com/user-attachments/assets/a9089fad-0963-40f0-a4cb-0abc88acee8d" />

.

<img width="673" height="940" alt="image" src="https://github.com/user-attachments/assets/a8aa8647-3911-40eb-97c5-c55e6d55f60c" />

.


<img width="1061" height="121" alt="image" src="https://github.com/user-attachments/assets/01a8f95d-ce2b-4afe-b2cd-9cd7ae832169" />


.

<img width="962" height="849" alt="image" src="https://github.com/user-attachments/assets/4784dd14-8841-4d84-bd69-02421e6473c6" />

.

<img width="585" height="633" alt="image" src="https://github.com/user-attachments/assets/908ab99f-f18c-40dc-a20d-b2204613b1c2" />




## RESULT:
The analysis was performed successfully using Sleuth Kit, and the disk structure was understood in detail.
