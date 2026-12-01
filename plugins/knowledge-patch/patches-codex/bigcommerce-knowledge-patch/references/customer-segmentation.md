# Customer Segmentation REST responses

## Customer groups and customer administration

### Bulk customer group assignment

*Source batch: `2026-11-bigcommerce-release-notes`.*

On the new **View Customers** page, **Add to group** applies to the full selection in one action, including a full page of up to 100 customers. [Modern Customer Management](https://support.bigcommerce.com/s/article/Modern-Customer-Management)

### Customer password validation in the control panel

*Source batch: `2026-11-bigcommerce-release-notes`.*

As the change rolls out, **Add Customer** and **Edit Customer** block saves when the password fails the store’s shopper complexity rules under **Settings → Security & Privacy**.

## Geography REST pagination

### Geography API pagination

*Source batch: `2026-11-bigcommerce-release-notes`.*

List States, List Countries, and List Country’s States default to 50 results and return HTTP 413 when `limit` exceeds 250. List States covers all countries in ID order, so its first default page contains only US states. Use `page` and `limit` to retrieve subsequent pages. [List States](https://docs.bigcommerce.com/developer/api-reference/rest/admin/management/geography/states/get-states)
