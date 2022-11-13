`data` module reference for Melon.

## 📦 PgDocumentClient(options)

### Parameters

- options `Object`: database connection options
  - host `string`
  - port `number`
  - database `string`
  - user: `string`
  - password: `string`

**Usage**

```ts
const { PgDocumentClient } = Melon.data;
const { env } = Melon.std.process;

const options = {
  host: env.PostgresHost,
  port: Number(env.PostgresPort),
  database: "default",
  user: env.PostgresUser,
  password: env.PostgresPassword
}

const client = new PgDocumentClient(options);
```

**Class**

- createDictionaryAsync `Function[string, Promise<void>]`: Creates a new data dictionary
- addDocumentAsync `Function[string, string, Promise<void>]<TDocument>` Creates a new document in the target dictionary
- updateDocumentAsync `Function[string, string, Promise<void>]<TDocument>`: Updates an existing document in the target dictionary
- getDocumentAsync `Function[string, string, Promise<TDocument>]<TDocument>`: Gets an existing document in the target dictionary
- getAllDocuments `Function[string, Function?, Promise<TDocument[]>]<TDocument>`: Gets all the dictionary documents with an optional filter
- deleteDocumentAsync `Function[string, string, Promise<void>]`: Deletes an existing document in the target dictionary