# Autograpp

Autograpp (https://autogr.app) certifica obras con huella digital y sello de tiempo RFC 3161, y gestiona trámites de propiedad intelectual e industrial en Argentina (DNDA e INPI).

Esta extensión conecta Gemini CLI al servidor MCP remoto de Autograpp: `https://autogr.app/api/mcp` (Streamable HTTP, OAuth 2.1 + PKCE con registro dinámico de clientes). La primera vez, Gemini CLI abre el navegador para que el usuario autorice el acceso.

## Herramientas

- `autografiar_archivo`: prepara la autografía de un archivo a partir de su huella SHA-256.
- `autografiar_hash`: prepara la autografía de una huella SHA-256 ya calculada.
- `autografiar_texto`: prepara la autografía de un texto.
- `consultar_autografia`: consulta una autografía existente.
- `listar_autografias`: lista las autografías del usuario.
- `obtener_constancia`: obtiene la constancia de una autografía.

## Reglas

- El asistente solo prepara la huella SHA-256 y entrega un enlace de un solo uso en autogr.app. Gemini nunca emite el sello de tiempo: el usuario abre el enlace, revisa la huella y firma. Solo esa firma en Autograpp emite el sello.
- Autografiar (sellado de tiempo) es gratuito. El sello de tiempo no cobra arancel.
- El trámite ante la DNDA es opcional y pago (con créditos). El conector puede dar el enlace para iniciarlo; no lo reemplaza. El chat no cobra ni presenta por el usuario.
- Cero custodia de originales: los archivos originales nunca se guardan en los servidores de Autograpp. El servicio conserva la huella y el certificado, no el archivo autografiado.
- Guía pública: https://autogr.app/conectores/guia
