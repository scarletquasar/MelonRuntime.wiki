`http` module reference for Melon.

## 🔩 app(options?): HttpApplication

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