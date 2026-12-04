# Protección de datos y control empresarial

> Plugin `formularios-datos-y-control-del-trabajador` · **11 formularios** · normativa revisada el 25-11-2026 · requiere Jurisprudenciator

## Para qué sirve

Para el control de la actividad y los datos de la plantilla: información sobre protección de datos a los empleados, videovigilancia y geolocalización, uso de medios informáticos y teléfono de empresa, desconexión digital, códigos de conducta y de vestimenta, y cláusulas de confidencialidad.

Cada formulario es una skill: Claude lo rellena contigo paso a paso y te entrega el documento en Word, con las normas comprobadas en el BOE a través de Jurisprudenciator.

## Jurisprudenciator es imprescindible

El plugin trae el conector Jurisprudenciator y cada skill trabaja siempre con él. Antes de redactar, Claude comprueba que responde; si no está conectado, se para y no redacta nada. Todos los datos jurídicos del documento (artículos vigentes, sentencias con su ECLI, datos registrales) salen de Jurisprudenciator, nunca de memoria. Para conectarlo: https://jurisprudenciator.lexiaipro.org/instalacion (en Claude Code, con `/mcp`).

## Cómo se usa

1. Pide el documento con tus palabras; Claude elige el formulario.
2. Si no lo encuentra, usa el índice: `/formularios-datos-y-control-del-trabajador:indice`.
3. Dale los datos del caso y resuelve las opciones que te plantee. Recibirás el borrador en Word y, en el chat, lo pendiente, las normas comprobadas y el plazo.

El resultado es un borrador para que lo revise un profesional antes de usarlo.

## Instalación

En Claude Code:

```
/plugin marketplace add DerechoVirtual/formularios-datos-y-control-del-trabajador
/plugin install formularios-datos-y-control-del-trabajador@formularios-datos-y-control-del-trabajador
```

En Claude (web, escritorio o Cowork): **Personalizar → Plugins → Añadir marketplace** con `https://github.com/DerechoVirtual/formularios-datos-y-control-del-trabajador`.

## Formularios

Este plugin trae 11 formularios. La lista completa, con el código y el nombre de cada skill, está en el índice (`skills/indice/SKILL.md`), que también puedes invocar con `/formularios-datos-y-control-del-trabajador:indice`.

## Privacidad y licencia

Ver `PRIVACY.md` y `LICENSE`.
