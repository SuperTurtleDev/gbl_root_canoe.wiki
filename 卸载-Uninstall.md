# 卸载操作指南

---

## 1. 备份数据

在进行任何卸载操作之前，务必**先完整备份重要数据**，避免数据丢失。

---

## 2. 真回锁要求

真回锁模式下必须**先解锁 BL**，再进行后续操作：

| 设备 | 解锁方式 |
|------|----------|
| **Twoplus** | 深度测试解锁 |
| **Dami** | Super Fastboot 解锁 |

---

## 3. 卸载步骤

1. 进入**官方 fastboot** 模式

2. 擦除补丁分区：

   ```bash
   fastboot erase efisp
   ```
   也可以在adb shell su -c下执行

   ```bash
   adb shell su -c dd if=/dev/zero of=/dev/block/by-name/efisp
   ```

3. 格式化并清除用户数据：

   ```bash
   fastboot -w
   ```

---

## ⚠️ 注意事项

- 📌 操作前请确认已按对应机型要求**完成 BL 解锁**
- 📌 `fastboot -w` 将**清除数据分区**，请务必提前备份重要文件
- 📌 卸载完成后，设备将恢复至**解锁root状态**

---
---

# Uninstall Guide

---

## 1. Backup Your Data

Before performing any uninstall operation, make sure to **fully back up all important data** to prevent data loss.

---

## 2. True Re-lock Requirement

If the device is in **true re-lock mode**, the bootloader **must be unlocked first** before proceeding:

| Device | Unlock Method |
|--------|---------------|
| **Twoplus** | Deep Test Unlock |
| **Dami** | Super Fastboot Unlock |

---

## 3. Uninstall Steps

1. Boot into **official fastboot** mode

2. Erase the patch partition:

   ```bash
   fastboot erase efisp
   ```

3. Format and wipe user data:

   ```bash
   fastboot -w
   ```

---

## ⚠️ Important Notes

- 📌 Ensure the **bootloader is unlocked** according to your device's requirements before proceeding
- 📌 `fastboot -w` will **wipe the data partition** — confirm all important files are backed up beforehand
- 📌 After uninstallation, the device will be restored to its **unlocked, root state**
