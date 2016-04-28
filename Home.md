# TODO
1. scala keyword escaping
    * `type` (in package name)
    * `type` (param name)
    * `object` (param name)
    * `override` (param name)
    * `lazy` (param name)
    * `match` (method name)
3. generate mixins as traits. fro example, `qx.locale.MTranslation` was generated as class!!!
4. `AbstractRequest._createTransport` returns package name `request` by Qooxdoo API
5. `List.getSelection()` has return type different from `qx.data.Array`
6. generate `var`/`val` for Qooxdoo properies
7. change qx.IMap to special trait
8. break single generated file to one file for class
9. fix errors and warnings (see console out/err after tool run)
10. don't generate methods which are implemented by mixin
11. don't generate ` = js.native` for interface methods