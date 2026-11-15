SISTEMA DGT / INTERIOR - ACTUALIZACIÓN DE MATRÍCULAS Y ATESTADOS

- Proyecto educativo con datos ficticios. No es un sistema oficial de DGT ni sus registros tienen validez legal.
- Matrícula nacional española: 4 cifras + 3 consonantes (sin vocales, Ñ ni Q).
- Última serie oficial localizada al preparar esta actualización: NVC, datos DGT de 13/11/2026. La DGT publica la serie, no el número exacto.
- El generador de nuevas matrículas continúa secuencialmente después de la serie NVC (tras 9999 NVC, empieza 0000 NVD), como secuencia de prueba.
- Las búsquedas de matrículas desconocidas ahora crean una ficha persistente con un titular ficticio, por lo que futuras consultas devuelven el mismo ciudadano.
- Las multas siguen asociadas a matrícula y DNI y actualizan contadores/puntos.
- Los atestados se guardan en la tabla atestados y disponen de API de alta, listado y detalle.
- La base de datos original se conserva como dgt_backup_original.db.

Ejecución: pip install -r requirements.txt && python app.py
