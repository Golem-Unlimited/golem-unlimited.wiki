# Types of directories

* configuration - for user ~/.config/golemunlimited/
* application data - for user ~/.local/var/golemunlimited/
* cache data - for user ~/.cache/golemunlimied/
* process status (pid, .. sockets, etc) - ~/.local/run/golemunlimited/

# System Defaults

* configuration = /var/lib/golemu/conf
* application data = /var/lib/golemu/data
* cache data = /var/cache/golemu/
* process status (pid, .. sockets, etc) - /var/run/golemu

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




