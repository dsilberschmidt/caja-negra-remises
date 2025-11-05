# ARCHITECTURE: red federada (resumen)

- Nodos: módulos en coches, gateways regionales, puntos IoT (cámaras), backend federado.
- Flujos: módulos → subida metadatos firmados → gateways → motor de coincidencias (edge) → alertas probab.
- Seguridad: firma ECDSA, cifrado AES, escrow claves, logs Merkle.
