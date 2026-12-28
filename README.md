# Música al mic

App para pasar música y sonidos por tu micrófono mientras jugás. Para Mac con chip M1 o más nuevo y Windows de 64 bits.

**Descarga e instrucciones:** https://musica-al-mic.vercel.app

Los instaladores están en [Releases](https://github.com/pepepintos123/musica-al-mic/releases). Es una versión de prueba.

## Avisos de la app

La app y la página leen `site/app.json`.

- `version`: si es más nueva que la instalada, la app avisa que hay una actualización. Cambiala después de subir los instaladores nuevos.
- `novedades`: una frase sobre qué cambió.
- `mensaje`: un aviso dentro de la app. Con `null` no se muestra nada. Para mostrar uno nuevo, usá un `id` distinto cada vez:

```json
"mensaje": { "id": "promo-enero", "texto": "Texto del aviso", "boton": "Ver más", "link": "https://ejemplo.com" }
```

## Créditos

Usa [VB-CABLE](https://vb-audio.com/Cable/), de VB-Audio, que se sostiene con donaciones, y [BlackHole](https://existential.audio/blackhole/), de Existential Audio. Proyecto independiente, sin relación con Epic Games ni con Fortnite.
