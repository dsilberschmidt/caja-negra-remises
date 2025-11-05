# SPEC: Caja Negra Distribuida — Requisitos mínimos

- Módulos por vehículo: 3–6 (redundancia). Hardbox principal resistente a fuego.
- Funcionalidad: foto inicio (thumbnail), GPS 30–60s, timestamp, evento pánico, firma digital, cifrado AES-256.
- Almacenamiento local por módulo, batería 4–8 h.
- Conectividad: LTE + Wi‑Fi; subida automática en primer punto con señal.
- Tamper-evidence y logs de integridad (hash encadenado). Claves en escrow multisig.
- Retención por defecto: 30 días. En incidente: conservación ampliada según protocolo judicial.
- APIs de ingest/consulta para gateways regionales (metadatos solamente): REST + autenticación mTLS.
