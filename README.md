# Ubuntu ARM64 en USB - Lenovo Yoga C630 (Snapdragon 850)

Guía para instalar Ubuntu ARM64 en una memoria USB y arrancar desde ella en el Lenovo Yoga C630, conservando Windows intacto.

> 📝 Esta guía fue desarrollada en una sesión de trabajo real en el propio Lenovo Yoga C630, con el soporte de **[Claude](https://claude.ai)** (Anthropic). Todo el proceso de investigación, resolución de errores y documentación se llevó a cabo de forma colaborativa entre el usuario y Claude. Si encuentras errores o mejoras, los pull requests son bienvenidos.

---

## Requisitos

- Lenovo Yoga C630 (Snapdragon 850)
- Memoria USB grande (128GB recomendado) — será tu Ubuntu permanente
- Memoria USB de instalación (8GB mínimo) con Ubuntu 25.04 ARM64
- ISO: `ubuntu-25.04-desktop-arm64.iso` desde cdimage.ubuntu.com

> ⚠️ La ISO debe ser **ARM64**, no la versión x86 normal de Ubuntu.

> ⚠️ **IMPORTANTE — BitLocker:** Si tu Windows tiene BitLocker activo, este proceso modificará el bootloader y la primera vez que arranques Windows pedirá la **clave de recuperación de BitLocker**. Antes de empezar, anota o guarda tu clave. Puedes encontrarla en **account.microsoft.com/devices/recoverykey** desde cualquier dispositivo con tu cuenta Microsoft.

---

## Parte 1 — Crear el USB instalador

Desde Windows usando **Rufus**:

1. Descarga Rufus desde rufus.ie
2. Selecciona la ISO `ubuntu-25.04-desktop-arm64.iso`
3. Esquema de partición: **GPT**
4. Sistema de destino: **UEFI (no CSM)**
5. Sistema de archivos: **FAT32**
6. Clic en **EMPEZAR**
7. Cuando pregunte el modo de escritura, elige **"Escribir en modo imagen DD"**

---

## Parte 2 — Instalar Ubuntu en la USB grande

1. Conecta ambas memorias USB al C630
2. Enciende y presiona **F12** para el menú de arranque
3. Selecciona el USB instalador
4. Sigue el proceso de instalación normal
5. Cuando pregunte dónde instalar, elige la **USB grande** (Kingston o similar)
6. Al finalizar aparecerá un error:
   ```
   EFI variables are not supported on this system
   ```
   Esto es normal en el C630. La instalación sí se completó.

---

## Parte 3 — Identificar los dispositivos correctos

⚠️ Este paso es crítico. Los nombres de los dispositivos (`sda`, `sdb`, `sdi`, etc.) cambian dependiendo del orden en que se conectan las memorias y los puertos USB usados. **Nunca asumas que son los mismos de una sesión a otra.**

Abre una terminal y ejecuta:

```bash
lsblk -o NAME,SIZE,FSTYPE,LABEL,MODEL
```

Busca tus dispositivos por estas características:

| Dispositivo | Cómo identificarlo |
|-------------|-------------------|
| Disco interno de Windows | `sda`, ~121GB, con partición `SYSTEM_DRV` (vfat) y una partición BitLocker grande |
| USB instalador de Ubuntu | ISO9660, label `Ubuntu 25.04 arm64`, ~7-8GB |
| USB grande con Ubuntu | ext4, ~114GB, sin label o con el nombre que pusiste al instalar |

Ejemplo de salida:
```
sda    121.9G              SAMSUNG        ← disco interno Windows
├─sda1  260M  vfat  SYSTEM_DRV
├─sda4  107G  BitLocker
sdg      7.5G  iso9660  Ubuntu 25.04 arm64  ← USB instalador
├─sdg1   4.6G  iso9660
sdi    115.5G                               ← USB grande con Ubuntu
├─sdi1    1G  vfat                          ← partición EFI
└─sdi2 114.4G  ext4                         ← sistema Ubuntu
```

Una vez identificados, anota los nombres exactos de:
- La partición EFI de tu USB grande: `sdi1` (o la que corresponda)
- La partición del sistema de tu USB grande: `sdi2` (o la que corresponda)
- La partición EFI de Windows: `sda1` (o la que corresponda)

Usa esos nombres en los comandos de las siguientes partes.

---

## Parte 4 — Instalar GRUB manualmente (chroot)

El instalador falla al configurar el bootloader. Hay que hacerlo manualmente.

Abre una terminal en el entorno live:

```bash
# La USB grande con Ubuntu tendrá dos particiones:
# sdXX1 → partición EFI (1GB)
# sdXX2 → sistema Ubuntu (el resto)

# Formatea la partición EFI (estará vacía o con error)
sudo fuser -km /dev/sdi1
sudo mkfs.vfat -F 32 /dev/sdi1

# Monta el sistema
sudo mkdir -p /target
sudo mount /dev/sdi2 /target
sudo mkdir -p /target/boot/efi
sudo mount /dev/sdi1 /target/boot/efi

# Prepara el entorno chroot
sudo mount --bind /dev /target/dev
sudo mount --bind /proc /target/proc
sudo mount --bind /sys /target/sys

# Entra al chroot
sudo chroot /target
```

Dentro del chroot:

```bash
# Instala GRUB con los módulos necesarios
grub-install --target=arm64-efi --efi-directory=/boot/efi \
  --bootloader-id=ubuntu --no-nvram \
  --modules="part_gpt ext2 search search_fs_uuid"

# Copia el bootloader al path de fallback
mkdir -p /boot/efi/EFI/BOOT
cp /boot/efi/EFI/ubuntu/grubaa64.efi /boot/efi/EFI/BOOT/BOOTAA64.EFI

# Genera la configuración de GRUB
update-grub

# Obtén el UUID de tu partición de Ubuntu — anótalo, lo necesitarás ahora
# Reemplaza sdi2 con tu partición del sistema Ubuntu
blkid /dev/sdi2
```

La salida se verá así:
```
/dev/sdi2: UUID="fa9ecd5b-6a74-4f13-adfd-79d99d73a623" TYPE="ext4" ...
```

Copia ese UUID (el valor entre comillas después de `UUID=`). También puedes verificarlo así:

```bash
cat /boot/efi/EFI/ubuntu/grub.cfg
# Busca la línea: search.fs_uuid XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX
# Ese es tu UUID — debe coincidir con el de blkid
```

Corrige el grub.cfg del EFI (reemplaza TU-UUID-AQUI con el UUID que anotaste):

```bash
cat > /boot/efi/EFI/ubuntu/grub.cfg << 'EOF'
insmod part_gpt
insmod ext2
insmod search_fs_uuid
search --no-floppy --fs-uuid --set=root TU-UUID-AQUI
set prefix=($root)/boot/grub
configfile ($root)/boot/grub/grub.cfg
EOF

# Copia el mismo grub.cfg al path de fallback
cp /boot/efi/EFI/ubuntu/grub.cfg /boot/efi/EFI/BOOT/grub.cfg

# Sal del chroot
exit
```

---

## Parte 5 — Modificar la EFI de Windows para arrancar Ubuntu

El firmware del C630 no arranca USBs externos directamente. La solución es reemplazar el bootloader en la partición EFI de Windows con el GRUB de Ubuntu.

```bash
# Haz backup del bootloader actual de Windows (MUY IMPORTANTE)
sudo mkdir -p /mnt/winefi
sudo mount /dev/sda1 /mnt/winefi
sudo cp /mnt/winefi/EFI/Boot/bootaa64.efi /mnt/winefi/EFI/Boot/bootaa64.efi.bak

# Copia el GRUB de Ubuntu a la EFI de Windows
sudo cp /target/boot/efi/EFI/ubuntu/grubaa64.efi /mnt/winefi/EFI/Boot/bootaa64.efi

# Copia el grub.cfg para que encuentre Ubuntu en la USB
sudo cp /target/boot/efi/EFI/ubuntu/grub.cfg /mnt/winefi/EFI/Boot/grub.cfg

# Desmonta
sudo umount /mnt/winefi
```

---

## Parte 6 — Verificar el arranque

1. Retira el USB instalador
2. Deja conectada solo la USB grande con Ubuntu
3. Reinicia

El comportamiento final es el siguiente:

| Situación | Resultado |
|-----------|-----------|
| Kingston conectada, arranque normal | Aparece el menú de GRUB con Ubuntu automáticamente |
| Kingston conectada, F12 al encender | Puedes elegir Ubuntu manualmente en la lista de arranque |
| Kingston desconectada | Arranca Windows directamente |

Ambas formas de arrancar Ubuntu funcionan — con o sin F12.

> ⚠️ **BitLocker:** La primera vez que arranques Windows después de este proceso, es muy probable que pida la **clave de recuperación de BitLocker**. Esto es normal — el firmware detecta que el bootloader cambió y activa la protección. Asegúrate de tener la clave disponible antes de empezar todo el proceso. Puedes encontrarla en **account.microsoft.com/devices/recoverykey** desde otro dispositivo.

---

## Restaurar Windows si algo sale mal

Si Windows deja de arrancar, arranca desde el USB instalador de Ubuntu y ejecuta:

```bash
sudo mkdir -p /mnt/winefi
sudo mount /dev/sda1 /mnt/winefi
sudo cp -f /mnt/winefi/EFI/Boot/bootaa64.efi.bak /mnt/winefi/EFI/Boot/bootaa64.efi
sudo umount /mnt/winefi
```

---

## Estado del hardware

| Componente | Estado | Notas |
|------------|--------|-------|
| Pantalla | ✅ Funciona | |
| Teclado y trackpad | ✅ Funciona | |
| USB-C | ✅ Funciona | |
| Audio | ⚠️ Parcial | Errores de buffer en ADSP |
| Bluetooth | ❌ No funciona | Requiere servicios qrtr/rmtfs |
| WiFi interno (WCN3990) | ❌ No funciona | Requiere servicios qrtr/rmtfs |
| WiFi USB externo | ✅ Funciona | Recomendado: cualquier adaptador con chip Realtek (RTL8188, RTL8821) |

---

## WiFi y Bluetooth

El chip WiFi/Bluetooth interno **Qualcomm WCN3990** requiere servicios de espacio de usuario (`qrtr`, `rmtfs`, `pd-mapper`, `tqftpserv`) que no están disponibles como paquetes en Ubuntu 25.04. Estos servicios deben compilarse desde el código fuente.

**Solución recomendada:** Usar un adaptador WiFi USB externo con chip Realtek. Funciona de forma inmediata sin ninguna configuración adicional. Modelos recomendados:
- TP-Link TL-WN725N
- Cualquier adaptador con chip RTL8188 o RTL8821

---

## Notas importantes

- No uses `efibootmgr` — el C630 no soporta variables EFI estándar.
- El kernel 6.11+ incluye el driver `lenovo-yoga-c630` para el controlador embebido (batería, USB-C).
- Cada vez que ejecutes `update-grub` en Ubuntu, copia manualmente el `grub.cfg` actualizado a la EFI de Windows:
  ```bash
  sudo mkdir -p /mnt/winefi
  sudo mount /dev/sda1 /mnt/winefi
  sudo cp /boot/grub/grub.cfg /mnt/winefi/boot/grub/grub.cfg
  sudo umount /mnt/winefi
  ```
- Si Windows está hibernado no se puede montar desde Linux. Antes de arrancar Ubuntu, apaga Windows completamente con **Shift + Apagar** para evitar la hibernación rápida.
- Si el sistema arranca en modo de emergencia, probablemente el UUID de la partición EFI cambió. Corrígelo en `/etc/fstab` con el UUID correcto obtenido con `blkid /dev/sdiX`.
