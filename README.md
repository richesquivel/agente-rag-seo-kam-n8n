# Agente RAG — SEO / KAM (n8n)

Flujo automatizado en **n8n** que implementa un agente con arquitectura **RAG (Retrieval-Augmented Generation)** para consultas comerciales y operativas de una agencia SEO, aplicando reglas estrictas de precios por tier, alcance de servicios y políticas de escalamiento.

## Estructura del repositorio

* `Proyecto Final - Agente RAG SEO.json` — Workflow de n8n exportado y saneado (sin API keys, tokens, webhooks ni correos expuestos).
* `tabulador_precios_agencia_seo-v2.xlsx` — Archivo de respaldo con el tabulador de precios de referencia.
* `README.md` — Documentación técnica y operativa del agente.

## Arquitectura y lógica del agente

1. **Inyección de catálogo (`Edit Fields`):** carga el texto base del catálogo interno (`CATALOGO_KAM_SEO`) para su indexación.
2. **Almacenamiento vectorial (`Simple Vector Store`):** indexa la información en memoria mediante embeddings de Google Gemini (`embeddingsGoogleGemini`).
3. **Reglas de negocio:**
   * Apego estricto a los tiers de precios: **Básico**, **Crecimiento** y **Enterprise**.
   * Exclusión explícita de **Link Building** como add-on incluido en los paquetes base.
   * Manejo de servicios fuera de alcance (por ejemplo: **Meta Ads**, **desarrollo de apps**).
   * Política de escalamiento multinivel para excepciones y descuentos: **Dirección Comercial** vs. **Dirección General**.

> **Nota operativa importante:** El nodo `Simple Vector Store` utiliza un índice en memoria volátil. Si el contenedor o la instancia de n8n se reinicia, será necesario volver a ejecutar la ingesta del catálogo.

## Validación y pruebas realizadas

El workflow superó tres pruebas de estrés:

1. **Verificación de alcance de Link Building:** confirma que no se ofrece como incluido fuera de lo estipulado en el catálogo.
2. **Servicios fuera de alcance:** rechaza o redirige correctamente solicitudes de servicios no cubiertos (Meta Ads, App Dev).
3. **Lógica de descuentos condicionales:** aplica las reglas de aprobación y escalamiento según corresponda.

## Cómo importarlo y ejecutarlo en n8n

1. En tu instancia de n8n, crea un nuevo workflow y selecciona **Import from File**.
2. Carga el archivo `Proyecto Final - Agente RAG SEO.json`.
3. Configura tus propias credenciales en el nodo de embeddings / modelo de lenguaje (el JSON no incluye llaves).
4. Ejecuta el flujo de carga (`Edit Fields` → `Simple Vector Store`) para poblar la memoria antes de realizar consultas.
5. Consulta `tabulador_precios_agencia_seo-v2.xlsx` como referencia documental de los tiers.

## Auditoría de seguridad

Antes de subir el repositorio, el archivo JSON fue revisado para confirmar la ausencia de:
* API keys, tokens o secretos (`AIza`, `sk-`, `Bearer`, `apiKey`, `secret`, `password`, `token`).
* URLs internas, webhooks privados o rutas `localhost`.
* Correos electrónicos o identificadores personales (las únicas coincidencias de `@` corresponden a nombres internos de paquetes `@n8n/...`).
