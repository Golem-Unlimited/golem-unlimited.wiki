# Types of directories

* configuration - for user = $XDG_CONFIG_HOME, typically ~/.config/golemunlimited
* application data - for user = ~~\~/.local/share/golemunlimited/var/~~ $XDG_DATA_HOME/var, typically ~/.local/share/golemunlimited/var
* cache data - for user = $XDG_CACHE_HOME, typically ~/.cache/golemunlimited
* process status (pid, .. sockets, etc) = ~/.local/share/golemunlimited/run $XDG_RUNTIME_DIR

# System Defaults

* configuration = /var/lib/golemu/conf
* application data = /var/lib/golemu/data
* cache data = /var/cache/golemu/
* process status (pid, .. sockets, etc) = /var/run/golemu

# Path overrides

| **Env. variable name** | **Description** |
| --- | --- |
|GU_PROV_CONF_DIR | Configuration directory for provider app|
|GU_HUB_CONF_DIR  |Configuration directory for hub app|

# Resolving paths from configuration

```rust
struct ProviderConfig {
    ....
    work_dir : Option<PathBuf>, // application data
    cache_dir : Option<PathBuf>, // application cache

}
```




