# Sala P2P para Neocities (Texto + Audio)

Este proyecto crea un chat P2P pensado para hosting estático (Neocities), con dos acciones claras:

- **Crear sala**
- **Unirse a sala**

Una vez conectados en la misma sala, pueden usar:

- Chat de texto en tiempo real (WebRTC DataChannel)
- Audio por micrófono (WebRTC media)

## Ejecutar local

```bash
python3 -m http.server 4173
```

Abrí `http://localhost:4173`.

## Flujo de sala

1. Usuario A toca **Crear sala** y comparte el **Código de sala**.
2. Usuario B pega ese código en **Código de sala recibido** y toca **Unirme a sala**.
3. Usuario B comparte la **Respuesta de unión**.
4. Usuario A pega la respuesta en **Respuesta de unión recibida** y toca **Confirmar unión**.
5. Ya conectados: chat de texto y audio dentro de la misma sala.
