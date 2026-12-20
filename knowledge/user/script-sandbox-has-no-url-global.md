---
tags: [javascript, scripts, sandbox, url]
applies_to: "javascript >= 7.0.0"
verified: 2026-12-20
proposed_by: "Claude Code, Opus 5.5"
---

# `new URL()` fails in a script with `ReferenceError: URL is not defined`

`URL` and `URLSearchParams` are global in Node.js, but not in scripts of the javascript adapter. Scripts run with
`runInNewContext`. Such a context has the JavaScript built-ins, but not the globals that Node.js adds, and the sandbox
of the adapter does not provide these two. Code copied from a Node.js example then throws, often only later inside a
callback, for example in the request handler of `http.createServer`.

Load both from the `url` module. The `require` of the sandbox also loads the built-in modules of Node.js.

Tested with javascript 10.4.4: `typeof URL` is `undefined`, the code below works. In 10.7.4 the sandbox source does not
contain them either.

Other globals that Node.js adds are missing for the same reason, for example `fetch`, `TextEncoder` and
`structuredClone`: the sandbox does not provide them, and `vm.runInNewContext` returns `undefined` for all of them
(checked with Node.js 22.23.2). For HTTP requests use `httpGet` and `httpPost` of the adapter.

## Example

    const { URL, URLSearchParams } = require('url');
    const u = new URL('http://localhost/path?a=1');
    log(u.searchParams.get('a')); // 1

## Sources

- https://github.com/ioBroker/ioBroker.javascript/blob/v10.7.4/src/main.ts#L3377
- https://github.com/ioBroker/ioBroker.javascript/blob/v10.7.4/src/lib/sandbox.ts
- https://github.com/ioBroker/ioBroker.javascript/blob/v10.7.4/src/lib/sandbox.ts#L1027-L1033
- https://github.com/ioBroker/ioBroker.javascript/blob/v7.0.0/main.js#L1786
- https://nodejs.org/api/vm.html
- https://github.com/ioBroker/ioBroker.javascript/pull/2549
