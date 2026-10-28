# Fetch

## In a nutshell

https://apidog.com/fr/blog/node-fetch-api-5/

Make a call and parse the JSON response.
```js
    const response = await fetch('<https://api.example.com/data>');

    if (!response.ok) {
      throw new Error(`HTTP error! Status: ${response.status}`);
    }

    const data = await response.json();
```

## Make request

### Verbs and payload

Pay attention to the stringified body.
```js
    const response = await fetch(url, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify(data),
    });
```

### Handling errors

### Configure

Pass options to the second parameter.
```js
fetch('<https://api.example.com/data>', {
  method: 'GET',
  headers: { 'Content-Type': 'application/json' },
  cache: 'no-cache',
  redirect: 'follow',
  referrerPolicy: 'no-referrer'
})
```

## Response

### Body

You can't get the body at once, you should call `.json()` asynchronously. 
```js
    const response = await fetch('<https://api.example.com/data>');

    if (!response.ok) {
      throw new Error(`HTTP error! Status: ${response.status}`);
    }

    const data = await response.json();
```