# Laboratorio de Fingerprinting con Nmap y NSE

## Objetivo del laboratorio

Usar Nmap y NSE para identificar servicios, versiones, configuraciones visibles y restricciones de acceso en objetivos de práctica autorizados.

## Herramientas utilizadas

- Kali Linux
- Nmap
- NSE Scripts
- scanme.nmap.org
- analizame2.nmap.org

## Qué se hizo

- Verificación de instalación de Nmap en Kali Linux.
- Banner grabbing con `-sV` y script `banner` sobre scanme.nmap.org.
- Análisis SSL/TLS con `sslv2` y `ssl-enum-ciphers`.
- Revisión de SMB sobre puertos 139 y 445 con scripts NSE específicos.

## Qué se aprendió

- Interpretar estados de puertos abiertos, filtrados y cerrados.
- Relacionar versiones de servicios con necesidades de hardening y revisión.
- Entender que fingerprinting no implica explotación y requiere autorización.

## Skills técnicas demostradas

- Fingerprinting
- Nmap
- NSE Scripts
- Banner grabbing
- SSL/TLS
- SMB
- Seguridad en redes

## Informe

- [Ver PDF sanitizado](./informe-nmap-nse.pdf)

## Disclaimer ético

Este material fue desarrollado con fines educativos y defensivos. Las pruebas se realizaron sobre información pública, entornos de práctica o recursos autorizados. No se realizaron accesos no autorizados, explotación de sistemas ni acciones ofensivas contra terceros.
