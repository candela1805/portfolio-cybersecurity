# Analisis de servicios expuestos con Shodan

## Objetivo del laboratorio

Analizar resultados indexados por Shodan para comprender exposición pública de servicios sin interactuar activamente con los sistemas detectados.

## Herramientas utilizadas

- Shodan
- Filtros de busqueda
- OSINT
- MongoDB
- SSH

## Qué se hizo

- Consulta de servicios MongoDB expuestos mediante `port:27017`.
- Revisión de volumen de resultados, países, organizaciones y banners visibles.
- Consulta de servicios SSH expuestos mediante `port:22`.
- Análisis defensivo de riesgos y controles recomendados.

## Qué se aprendió

- Comprender el valor defensivo de motores de búsqueda de servicios expuestos.
- Identificar riesgos asociados a bases de datos y administración remota públicas.
- Separar observación pasiva de cualquier acción ofensiva o acceso no autorizado.

## Skills técnicas demostradas

- Shodan
- Fingerprinting pasivo
- OSINT
- MongoDB
- SSH
- Hardening
- Analisis defensivo

## Informe

- [Ver PDF sanitizado](./informe-shodan.pdf)

## Disclaimer ético

Este material fue desarrollado con fines educativos y defensivos. Las pruebas se realizaron sobre información pública, entornos de práctica o recursos autorizados. No se realizaron accesos no autorizados, explotación de sistemas ni acciones ofensivas contra terceros.
