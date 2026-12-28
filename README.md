# blood-mimetype

Tells which type a file is from its content, for Blood. It is a port of `github.com/gabriel-vasile/mimetype` 1.4.16 (MIT): the same types, checked in the same order. It needs no capabilities and has no dependencies.

```blood
let kind = mimetype.detect(bytes)
kind.name       // "image/png", or "text/plain; charset=utf-8"
kind.ending     // ".png"
kind.is("application/xml") // other names of the type count too
```

It reads the first 4,096 bytes. `cases_tests.blood` has the 278 cases of the original's tests.

It comes from BloodBase.
