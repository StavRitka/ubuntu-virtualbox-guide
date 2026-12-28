# Step-by-Step Guide to Creating an Oracle VirtualBox Virtual Machine with Ubuntu Guest OS

*Last updated: August 2026*

> **Note:** this guide is currently illustrated with screenshots from the Russian version of the software. The layout of UI elements, button names, and workflow sequence are completely identical.

## 1. Abbreviations

| Abbreviation | Definition |
| :--- | :--- |
| **VM** | Virtual Machine |
| **OS** | Operating System |
| **PC** | Personal Computer |

## 2. Downloading the Ubuntu ISO Image

1. Go to the **Download** section on the [official Ubuntu website](https://ubuntu.com).
2. Select the latest version matching your processor architecture — **Intel or AMD 64-bit architecture** or **ARM 64-bit architecture** — and click **Download** (Figure 1).

![Figure 1. Ubuntu ISO download page](images/Pic_1.jpeg)

*Figure 1. Ubuntu ISO download page*

The ISO image download will start automatically. No further action is required on the newly opened page.

> **Note:** do not extract or unpack the downloaded ISO file.

## 3. Downloading Oracle VirtualBox

1. Go to the [official Oracle VirtualBox website](https://virtualbox.org) and click **Download** (Figure 2).

![Figure 2. Oracle VirtualBox home page](images/Pic_2.jpg)

*Figure 2. Oracle VirtualBox home page*

2. On the downloads page, under **VirtualBox Platform Packages**, select the installation package for your host OS (Figure 3).

![Figure 3. Oracle VirtualBox downloads page](images/Pic_3.jpg)

*Figure 3. Oracle VirtualBox downloads page*

The installation file download will start automatically.

## 4. Installing Oracle VirtualBox

### 4.1. Prerequisites and System Requirements

Before installing Oracle VirtualBox and deploying the guest OS, ensure your PC meets the following hardware and system requirements:

* **Hardware Virtualization:** Hardware virtualization support (**Intel VT-x** or **AMD-V / SVM Mode**) must be enabled in your host PC's BIOS/UEFI settings. Without these processor-level features enabled, running modern 64-bit guest operating systems (including Ubuntu) and using Symmetric Multiprocessing (SMP) is technically impossible.
* **RAM (Memory):**
  * **Host PC:** **8 GB** or more recommended (4 GB minimum, though this will severely limit the resources available to allocate to the VM).
  * **Guest VM (allocated memory):** **4 GB** for stable operation of Ubuntu 24.04 LTS, or **6 GB** (recommended for Ubuntu 26.04 LTS and newer).
* **Free Disk Space:**
  * Recommended free space on the host drive (SSD preferred): **40 GB** or more.
  * *Disk space calculation:* ~300 MB (VirtualBox components) + ~6 GB (Ubuntu Desktop installation ISO image) + 25 GB (minimum virtual hard disk required by the OS) + reserve space for system snapshots, temporary files, and future guest OS package updates.
* **CPU (Processor):** Dual-core Intel or AMD processor clocked at **2 GHz** or higher with 64-bit architecture (x86-64) support.

### 4.2. Oracle VirtualBox Installation

1. Double-click the downloaded Oracle VirtualBox installation file. On the welcome screen, click **Next** (Figure 4).

![Figure 4. Oracle VirtualBox welcome screen](images/Pic_4.jpg)

*Figure 4. Oracle VirtualBox welcome screen*

2. Review the License Agreement (Figure 5). Select **I accept the terms in the License Agreement** and click **Next**.

![Figure 5. License Agreement screen](images/Pic_5.jpg)

*Figure 5. License Agreement screen*

3. On the **Custom Setup** screen (Figure 6), customize the components to install and the installation path if needed, then click **Next**.

![Figure 6. Oracle VirtualBox Custom Setup screen](images/Pic_6.jpg)

*Figure 6. Oracle VirtualBox Custom Setup screen*

4. In the **Warning: Network Interfaces** dialog (Figure 7) and the **Missing Dependencies** dialog (Figure 8), click **Yes** to proceed.

![Figure 7. Network Interfaces warning dialog](images/Pic_7.jpg)

*Figure 7. Network Interfaces warning dialog*

![Figure 8. Missing Dependencies information dialog](images/Pic_8.jpg)

*Figure 8. Missing Dependencies information dialog*

5. On the **Custom Setup** options screen (Figure 9), clear the checkboxes for any launch options you do not need (all options are selected by default), then click **Next**.

![Figure 9. Installation options screen](images/Pic_9.jpg)

*Figure 9. Installation options screen*

6. Start the installation process by clicking **Install** (Figure 10).

![Figure 10. Ready to Install screen](images/Pic_10.jpg)

*Figure 10. Ready to Install screen*

7. Once the installation is complete, click **Finish** (Figure 11). If you do not want to launch the application immediately, clear the **Start Oracle VirtualBox 7.x.xx after installation** checkbox.

![Figure 11. Oracle VirtualBox installation completion screen](images/Pic_11.jpg)

*Figure 11. Oracle VirtualBox installation completion screen*

## 5. Creating a Virtual Machine with Ubuntu Guest OS

1. Verify that the downloaded Ubuntu ISO image is available in your local folder (see [Section 2](#2-downloading-the-ubuntu-iso-image)).
2. Launch Oracle VirtualBox. In the main window, click **New** (Figure 12).

![Figure 12. Oracle VirtualBox Manager main window](images/Pic_12.jpg)

*Figure 12. Oracle VirtualBox Manager main window*

3. Enter a name for the VM. Optionally, change the destination folder, and in the **ISO Image** field, select the downloaded Ubuntu ISO file (Figure 13). Click **Next**.

![Figure 13. Create Virtual Machine window](images/Pic_13.jpg)

*Figure 13. Create Virtual Machine window*

4. Set a password for the user account. You can also customize the username and guest OS installation options (Figure 14), then click **Next**.

![Figure 14. Unattended Guest OS Install Setup window](images/Pic_14.jpg)

*Figure 14. Unattended Guest OS Install Setup window*

5. Configure the hardware resources allocated to the VM: base memory (RAM), number of processors (CPUs), and virtual hard disk size (Figure 15). Click **Next**.

![Figure 15. Virtual Hardware configuration window](images/Pic_15.jpg)

*Figure 15. Virtual Hardware configuration window*

6. Review the summary of your VM configuration (Figure 16) and click **Finish**.

![Figure 16. VM configuration summary](images/Pic_16.jpg)

*Figure 16. VM configuration summary*

> **Note:** if you need to change any parameter, return to the previous steps by clicking **Back**.

VirtualBox will create and automatically start the Ubuntu VM (Figure 17). If it does not start automatically, click ![Start](images/Pic_play.jpg) **Start**.

![Figure 17. Oracle VirtualBox Manager. Ubuntu guest OS VM details page](images/Pic_17.jpg)

*Figure 17. Oracle VirtualBox Manager. Ubuntu guest OS VM details page*
