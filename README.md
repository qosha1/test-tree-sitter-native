# test-tree-sitter-native

Minimal repo that reproduces the `gyp ERR! not ok` failure mode from prod
build 18627 (Portfoliopro / dependabot/hono-4.12.18). The `tree-sitter@0.25.0`
package has a native binding that node-gyp must rebuild from source if no
prebuilt binary exists for the project's Node version. Used to validate the
classifier pattern added for `r"(?:npm error\s+)?gyp ERR!\s+not ok"`.

Bead: full-platform-km8vv
