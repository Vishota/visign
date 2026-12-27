# visign

A thin wrapper over [`jose`](https://github.com/panva/jose) for signing and checking JWTs with HS256.

```sh
npm install visign
```

```ts
import Visign from 'visign/Visign'

const visign = new Visign()               // random secret
const jwt = await visign.sign({ sub: '123' })
const result = await visign.verify(jwt)   // the verified claims, or false
```

`new Visign(seed)` derives the secret from a number or a string, so anyone who guesses the seed can forge tokens: keep that for development. Published as 1.1.1 on npm; written in 2023 for my own projects.

README written with AI assistance.
