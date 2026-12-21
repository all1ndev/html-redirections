# html-redirections

Generate [HTML redirections](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Redirections#html_redirections) files from a JSON with redirects. See [blog post](https://all1n.dev/posts/2021-10-04-next-js-universal-and-nuxt-js-static-redirects)

```shell
npx @all1ndev/html-redirections example-array.json dist
```

A single redirect in JSON file has this type:

```ts
type Redirect = {
    from: string
    to: string
    delay?: number
    meta?: [
        {
            name: string
            content: string
        }
    ]
}
```