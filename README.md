# Autograpp para Gemini CLI

Extensión de [Gemini CLI](https://geminicli.com/) que conecta el servidor MCP remoto de [Autograpp](https://autogr.app) (`https://autogr.app/api/mcp`).

## Instalación

```bash
gemini extensions install https://github.com/lucastomasi/autograpp-gemini-extension
```

Reiniciá Gemini CLI. La primera vez que uses una herramienta de Autograpp, se abre el navegador para autorizar el acceso con tu cuenta de Autograpp (OAuth 2.1 + PKCE).

## Qué hace Autograpp

Autograpp certifica obras con huella digital y sello de tiempo RFC 3161, y gestiona trámites de propiedad intelectual e industrial en Argentina (DNDA e INPI).

Desde Gemini CLI podés:

- `autografiar_archivo`: preparar la autografía de un archivo.
- `autografiar_hash`: preparar la autografía de una huella SHA-256.
- `autografiar_texto`: preparar la autografía de un texto.
- `consultar_autografia`: consultar una autografía.
- `listar_autografias`: listar tus autografías.
- `obtener_constancia`: obtener la constancia de una autografía.

El asistente solo prepara la huella SHA-256 y te da un enlace de un solo uso en autogr.app. La IA nunca emite el sello de tiempo: vos abrís ese enlace, revisás la huella y firmás.

- Autografiar es gratis. El sello de tiempo no cobra arancel.
- El trámite ante la DNDA es opcional y pago.
- Los archivos originales nunca se guardan en los servidores de Autograpp.

## Requisitos

- Gemini CLI instalado, con `git`.
- Una cuenta en [autogr.app](https://autogr.app).
- Un navegador local para autorizar el acceso (OAuth).

## Guía

[Guía de conectores de IA de Autograpp](https://autogr.app/conectores/guia)

## Licencia

MIT. Ver [LICENSE](LICENSE).

---

# Autograpp for Gemini CLI

[Gemini CLI](https://geminicli.com/) extension that connects the remote MCP server of [Autograpp](https://autogr.app) (`https://autogr.app/api/mcp`), which certifies works with digital fingerprints and RFC 3161 timestamps.

```bash
gemini extensions install https://github.com/lucastomasi/autograpp-gemini-extension
```

Timestamp sealing is free. DNDA registration is optional and paid. Original files are never stored on Autograpp servers. Guide: https://autogr.app/conectores/guia
