`http` module reference for Melon.

## 🔩 app(options?): [HttpApplication](#-httpapplication)

Factory to create a new [HttpApplication](#-httpapplication) instance, allowing to make a Http server. 

**Parameters**

- options? `Object?`: Options object to the http application setup
    - name: string
    - port: number
    - host: string
    - enableHttps: boolean

**Usage**

```ts
const { http } = Melon;
const app = http.app();

app.get("/", () => "Hello world!");
app.run();
```

## 🔩 request(target, method?, body?, headers?): HttpResponse

Requests a resource from an external target.

**Parameters**

- target `string`: The external target
- method? `string?`: The desired http method
- body? `Record<string, any>?`: The body payload to be sent in the request 
- headers? `Record<string, any>?`: The headers payload to be sent in the request 

**Usage**

```ts
const { request } = Melon.http;
const result = request("https://my-target.com/users");
```

## 🧰 HttpApplication

Internal class to make a Http server.

**Class**

- name `string`: The application name. Is used internally for reference.
- host `string`: The application hostname.
- port `number`: The application port number.
- enableHttps `boolean`: Is the https protocol enabled in the server?
- getEndpoints: `Function[HttpEndpoint[]]`: Returns all the server registered endpoints.
- get: `Function[string, Function/Promise, void]`: Register a get route to the application.
- post: `Function[string, Function/Promise, void]`: Register a post route to the application.
- delete: `Function[string, Function/Promise, void]`: Register a delete route to the application.
- put: `Function[string, Function/Promise, void]`: Register a put route to the application.
- patch: `Function[string, Function/Promise, void]`: Register a patch route to the application.
- head: `Function[string, Function/Promise, void]`: Register a head route to the application.
- options `Function[string, Function/Promise, void]`: Register a options route to the application.
- listen `Function[number, string?, void]`: Listens to a new port and optional custom hostname.
- run `Function[void]`: Executes the mounted application.