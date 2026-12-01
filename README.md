# Immofacile simulator

Page: https://victoralbrieux.github.io/Immofacile/

The button posts the Immofacile webhook body (origine, client_id, site_ids, data.products_id). An error is shown on the page. A dossier opens the Dash URL.

The property fields stay on the page. n8n reloads the product from Immofacile using products_id. PriceHubble stores the dossier under `site_ids[0]_products_id`, because the same product id can exist on two sites.

A success is `{ "status": "ok", "response_url": "https://dash.pricehubble.com/dossier/<id>/overview?access_token=<token>" }`. An error is `{ "status": "error", "code": "...", "message": "..." }`. index.html opens `response_url`.

On the n8n Webhook node, set Options, Allowed Origins (CORS) to * so the browser can read the response.

fiche-bien.html is the previous prototype. It is not the page GitHub Pages serves. It now reads `response_url` and shows `status: error`, and it still posts a fictional property body, not the Immofacile webhook.
