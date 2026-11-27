# Immofacile simulator

Page: https://victoralbrieux.github.io/Immofacile/

The button posts the Immofacile webhook body (origine, client_id, site_ids, data.products_id). An error is shown on the page. A dossier opens the Dash URL.

The property fields stay on the page. n8n reloads the product from Immofacile using products_id.

On the n8n Webhook node, set Options, Allowed Origins (CORS) to * so the browser can read the response.

fiche-bien.html is the previous prototype. It is not the page GitHub Pages serves.
