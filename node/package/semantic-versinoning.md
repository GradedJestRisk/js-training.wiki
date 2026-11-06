# Semantic versioning (semver)


## Basics

MAJOR.MINOR.PATCH:
- MAJOR, a breaking change that is incompatible with the previous public API
- MINOR, new functionality added in a backward-compatible way
- PATCH, a backward-compatible bug fix

From 2.6.9 :
- to 2.6.10 fixes a bug;
- to 2.7.0 adds features without breaking anything;
- to 3.0.0, something broke backward compatibility.

[Source](https://blog.openreplay.com/semantic-versioning-explained/)

## Dependency ranges

[Reference](https://github.com/npm/node-semver#tilde-ranges-123-12-1)

What it allows :
- nothing `` as in `18.2.0`: nothing, but this version
- caret `^` as in `^4.17.21` : MINOR and PATCH, but not MAJOR. 
- tilde `~` as in `~1.6.0`: allows PATCH (when a minor version is specified). 

The default is caret `^` when using `npm install`.

If latest version is `1.0.1`.
```shell
npm install $DEPENDENCY
npm install $DEPENDENCY@1
```
Will give you.
```json
{
  "dependencies": {
      "$DEPENDENCY": "^1.0.1"
    }
}
```

You can pass a specific version, even if a patch is available (here `11.7.4`).
```shell
npm install --save-dev mocha@11.7.0
```