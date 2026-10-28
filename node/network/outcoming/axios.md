# Axios

## Make request

Make a call and parse the JSON response.
```js
import axios from "axios";

const response = await axios.get(
  "https://jsonplaceholder.typicode.com/posts/1"
);
```

### Verbs and payload

Axios has a method for each verb, on which you can pass your payload.
Eg `.post($URL, $PAYLOAD)`.

You don't have to stringify any JSON.

```js
    const response = await axios.post(
      "https://jsonplaceholder.typicode.com/posts",
      {
        title: "foo",
        body: "bar",
        userId: 1,
      }
    );
```


### Handling errors

```js
try {
    const response = await axios.post(
      "https://jsonplaceholder.typicode.com/posts",
      {
        title: "foo",
        body: "bar",
        userId: 1,
      }
    );

  } catch (error) {
    console.error(error);
  } finally {
    console.log("Request completed");
  }
```

### Configure

Pass a second parameter.
```js
const response = await axios.get("https://example.com/data", {
  timeout: 5000, // 5 seconds
});
```

[All parameters here](https://axios.rest/pages/advanced/request-config.html).