# DeepBloxLink

**DBL · Leurinx** convierte enlaces de juegos y servidores privados de Roblox en accesos directos. También puedes buscar a un jugador por su @usuario o ID.

| Descarga | Requisitos |
| --- | --- |
| [Windows 1.11 · EXE](https://github.com/Leurin/DeepBloxLink/raw/refs/heads/main/downloads/DeepBloxLink-1.11.exe) | Windows 10 u 11 x64 y Microsoft Edge WebView2 |
| [Android 1.11 · APK](https://github.com/Leurin/DeepBloxLink/raw/refs/heads/main/downloads/DeepBloxLink-1.11.apk) | Android 8 o posterior con WebView actualizado |
| [Web 1.11 · ZIP](https://github.com/Leurin/DeepBloxLink/raw/refs/heads/main/downloads/DeepBloxLink-1.11-web.zip) | Proyecto con API para Netlify, Vercel o Node.js |

## Novedades de la versión 1.11

En «Unirse a jugador» aparece un círculo de carga hasta que esté listo el avatar. En «Servers», junto a «Historial», puedes buscar entre 30 juegos. Elige uno y pulsa «Unirse a un servidor privado aleatorio». Se abre una ficha pública de [RBXServers](https://rbxservers.xyz/es/discover) en el navegador. Pulsa «Lanzar» para continuar.

La selección se realiza entre servidores compartidos públicamente. El catálogo carga imágenes desde la red de Roblox y consulta los listados de RBXServers al seleccionar un juego. Si no puede actualizar el listado, utiliza las fichas incluidas en la versión. Un servidor puede estar lleno, caducado o restringido. Prueba de nuevo o usa «Ver todos».

## Crear un acceso

1. Pega un enlace de Roblox o escribe el usuario en «Unirse a jugador».
2. Activa «Vista previa en línea» para incluir la imagen del juego o el avatar.
3. Selecciona «Directo» y pulsa «Enviar al escritorio» en Windows o «Añadir al inicio» en Android si el lanzador lo permite.

Para abrir el acceso necesitas tener Roblox instalado y permiso para unirte. Las invitaciones privadas pueden dar acceso al servidor. Comparte los archivos solo con tus invitados.

## Verificar la descarga

El EXE se distribuye sin firma Authenticode y Windows puede mostrar un aviso de editor desconocido. La APK está firmada para Android. Puedes comparar el hash del archivo con [SHA256SUMS.txt](downloads/SHA256SUMS.txt). En PowerShell, desde la carpeta de descargas, ejecuta el comando correspondiente.

```powershell
Get-FileHash .\DeepBloxLink-1.11.exe -Algorithm SHA256
Get-FileHash .\DeepBloxLink-1.11.apk -Algorithm SHA256
```

La coincidencia confirma que el archivo es idéntico al publicado. Por sí sola no certifica que esté libre de malware.

DeepBloxLink es un proyecto independiente de Roblox.
