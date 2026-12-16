### 0.21.2






* Update mulle-sde homepage links to https://mulle-sde.github.io/


* startup libraries no longer fail because they have no stage2 source to generate an objc-deps.inc from
* objc-deps.inc generation now also requires `MULLE_REFLECT` to be enabled

### 0.21.1





* Update mulle-sde homepage links to https://mulle-sde.github.io/


* startup libraries no longer fail because they have no stage2 source to generate an objc-deps.inc from
* objc-deps.inc generation now also requires `MULLE_REFLECT` to be enabled

## 0.21.0


feature: register mulle-stacktrace callback during Foundation startup

* Foundation startup now installs a stacktrace callback so crashes report a backtrace
* new `mulle-core/mulle-stacktrace` runtime dependency, added to `clib.json`
* ``mulle_objc_universe_set_stacktrace_callback`` is hooked into the runtime bang configuration


### 0.20.9

Various small improvements
