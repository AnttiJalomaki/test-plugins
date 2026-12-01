# Requests and Validation

## DELETE request parameters (2.0.0)

htmx sends `DELETE` parameters in the query string by default. To keep form-encoded bodies for existing DELETE endpoints, limit URL parameters to GET.

```js
htmx.config.methodsThatUseUrlParams = ["get"];
```

## Asynchronous request confirmation

`htmx:confirm` fires for every request trigger, including elements without `hx-confirm`. Cancel the event with `preventDefault()` and call `event.detail.issueRequest()` after the user approves. [Confirming requests using events](https://htmx.org/docs/#confirming-requests-using-events)

```html
<button hx-post="/publish" data-confirm>Publish</button>
<dialog id="approval">
  <form method="dialog">
    <button value="yes">Confirm</button>
    <button value="no">Cancel</button>
  </form>
</dialog>
<script>
  const approval = document.getElementById("approval");
  document.body.addEventListener("htmx:confirm", (event) => {
    if (!event.target.matches("[data-confirm]")) return;
    event.preventDefault();
    approval.returnValue = "";
    approval.addEventListener("close", () => {
      if (approval.returnValue === "yes") event.detail.issueRequest();
    }, { once: true });
    approval.showModal();
  });
</script>
```

## Native validation feedback

htmx blocks invalid form submissions by default. Set `htmx.config.reportValidityOfForms = true` to also show the browser's validation message and focus the first invalid input. [Validation](https://htmx.org/docs/#validation)

## Path parameters

The `path-params` extension fills URL path variables from request parameters and omits the consumed parameters from the query string or request body. [path-params](https://github.com/bigskysoftware/htmx-extensions/blob/main/src/path-params/README.md)

## Selective parameter replacement

The `replace-params` extension updates supplied parameters while retaining the other existing parameters. Supply an empty string to delete a parameter. [replace-params](https://github.com/fanelfaa/htmx-ext-replace-params/blob/main/README.md)

## Dynamic URL placeholders

The `dynamic-url` extension resolves placeholders such as `{accountId}` through a configurable function or falls back to `window.accountId`. With the fallback, a path of `/accounts/{accountId}` and a value of `42` produce `/accounts/42`. [dynamic-url](https://github.com/FumingPower3925/htmx-dynamic-url/blob/main/README.md)

## Typed JSON forms

The `form-json` extension preserves numbers and booleans in JSON submissions and encodes files as Base64. Use dot or bracket notation in field names for nested structures, such as `name="profile.age"` on a numeric input to send `{"profile":{"age":42}}` when its value is 42. [form-json](https://github.com/xehrad/form-json/blob/main/README.md)

## Complex JSON field names

Use the `json-enc-custom` extension to represent JSON objects, lists, and explicit indexes through input `name` attributes. [json-enc-custom](https://github.com/Emtyloc/json-enc-custom/blob/main/README.md)
