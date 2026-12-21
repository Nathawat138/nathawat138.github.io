# Integrity Checking in Linux

> **:** [Nathawat Thalanggan](https://github.com/Nathawat138)  
> **Student ID:** 6730200138

## ขั้นตอนการทดลอง

1. **Created ไฟล์มาก่อน**
   ```bash
   echo Kusrc >Nathawat.txt
   ```
2. **Show content ของไฟล์**
   ```bash
   cat Nathawat.txt
   # Output: Kusrc
   ```
3. **Checking Hash (ก่อนแก้ไข)**
   ```bash
   sha256sum Nathawat.txt
   # Output: 130a3574a5ca6c15fb055be0fc062b9350f0e9abb09e33b7acfd6f0f720a6592 Nathawat.txt
   ```
4. **Edited file**
   ```bash
   echo Arsenal > Nathawat.txt
   ```
5. **Show content after edited**
   ```bash
   cat Nathawat.txt
   # Output: Arsenal
   ```
6. **Show Hash after edited**
   ```bash
   sha256sum Nathawat.txt
   # Output: 313a7ab78f58e75257d1c71df5517e0f3d02c767feecfa19553c7df0d7381d88 Nathawat.txt
   ```

## ภาพหลักฐานการทดลอง (Screenshot)

![Integrity Checking in Linux](img/linuxlogin.png)
