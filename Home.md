# TODO
1. ---scala keyword escaping (and method renaming), do we need `@JSName` on escaping/renaming method?
    * `match` (method name)
    * finalize (method name)
    * clone (method name)
4. ---`AbstractRequest._createTransport` returns package name `request` by Qooxdoo API
5. ---`List.getSelection()` has return type different from `qx.data.Array`
6. generate `var`/`val` for Qooxdoo properies
7. change qx.IMap to special trait
8. break single generated file to one file for class
9. fix errors and warnings (see console out/err after tool run)
10. ---don't generate methods which are implemented by mixin
11. ---don't generate ` = js.native` for interface methods
12. are there static methods in mixins? current code process its, need move statics to object or delete code.
13. generate comments
14. need rename some methods in `qx.html.Element` (because it's different from base class one)
    * addListener
    * hasListener
    * removeListener
15. BaseArray methods: remove or ...?
16. NativeScrollBar var type for `knobFactor` property
17. `IForm.setEnabled` should return `Boolean`