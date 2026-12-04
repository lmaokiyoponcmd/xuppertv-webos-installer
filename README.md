<div align="center">

# XuperTV para LG webOS

**Instalador para Windows y guía de instalación para televisores LG webOS.**

[Instalación rápida](#instalación-rápida) · [Solución de problemas](#solución-de-problemas) · [Archivos](#archivos-del-repositorio)

Versión del paquete: **2.2.45** · Plataforma de instalación: **Windows**

</div>

> **Proyecto no oficial.** No está afiliado a LG ni a XuperTV. El paquete no incluye contenido audiovisual.

## Descripción

Este repositorio reúne un instalador de Windows, una guía y un paquete `.ipk` para instalar XuperTV en un televisor LG mediante el modo de desarrollador de webOS. La aplicación y los servicios externos pueden tener sus propias condiciones de uso y disponibilidad.

## Requisitos

- Un televisor LG con webOS y la aplicación **Developer Mode** instalada.
- Una cuenta y una sesión de Developer Mode activas en el televisor.
- Un ordenador con Windows conectado a la misma red local que el televisor.
- La dirección IP y la clave que muestra Developer Mode en el televisor.

## Instalación rápida

1. Descarga el repositorio desde **Code → Download ZIP** y extrae el archivo completo en una carpeta.
2. En el televisor, abre **Developer Mode**, actívalo y anota la IP y la clave que aparecen en pantalla.
3. En Windows, abre `INSTALAR-XUPERTV.bat` desde la carpeta extraída.
4. Introduce la IP y, cuando se solicite, la clave del televisor. Sigue las indicaciones hasta que aparezca **LISTO**.

Mantén el archivo `.ipk`, el instalador `.bat` y el script `.ps1` juntos en la misma carpeta. No ejecutes el instalador desde dentro del ZIP.

Para más detalles, consulta [LEEME.txt](LEEME.txt) y [guia-instalacion.html](guia-instalacion.html). La guía HTML se puede abrir localmente en un navegador; su captura ilustrativa todavía no está incluida en el repositorio.

## Solución de problemas

| Problema | Qué revisar |
| --- | --- |
| El instalador no encuentra el televisor | Comprueba que ambos dispositivos estén en la misma red y que la IP sea correcta. |
| La autenticación falla | Revisa la clave y que la sesión de Developer Mode siga activa. |
| El servicio no arranca tras instalar el `.ipk` desde otro dispositivo | Según la guía incluida, desenchufa el televisor durante 30 segundos, vuelve a conectarlo y abre la aplicación. |
| La imagen se sale de la pantalla | Revisa **Ajustes → Imagen → Relación de aspecto → Solo escaneo (Just Scan)**. |

Para consultar o comunicar un problema, utiliza la sección [Issues](../../issues). Evita publicar claves, direcciones privadas o datos de tu cuenta.

## Archivos del repositorio

| Archivo | Función |
| --- | --- |
| `INSTALAR-XUPERTV.bat` | Inicia el instalador en Windows. |
| `instalar-tv.ps1` | Script de instalación y conexión con el televisor. |
| `com.webosflux.xuptertv.fidelity_2.2.45_all.ipk` | Paquete de la aplicación para webOS. |
| `guia-instalacion.html` | Guía de instalación para abrir en el navegador. |
| `LEEME.txt` | Instrucciones y solución de problemas originales. |

## Licencia y atribución

Este repositorio no especifica actualmente una licencia de código abierto. Consulta los derechos y permisos correspondientes antes de redistribuir o reutilizar sus componentes. LG, webOS y XuperTV pertenecen a sus respectivos titulares.
