This section provides an overview of the different settings built into ITex.

# default_filename
default_filename is the base filename for all of the files in your project.

For example, to tell ITex to compile example.tex you can set default_filename to example like so:
```
itex set default_filename example
```
Or If you prefer to manually edit the itex-build.toml file:
```toml
default_filename = "example"
```

### Usage
cli:
```
itex set default_filename main
```
toml:
```toml
default_filename = "main"
```

Added in v1.3.0  
removed in v1.4.0

# tex_filename
tex_filename provides a way to set the name of you tex file independently of the default_filename.

```toml
default_filename = "example"
tex_filename = "main"
```
This will compile main.tex because tex_filename overrides default_filename.

### Usage
cli:
```
itex set tex_filename main
```
toml:
```toml
tex_filename = "main"
```
Added in v1.3.0

# compile_bib
compile_bib is a boolean that ensures the bib file will be compiled into your project.

### Usage
cli:
```
itex set compile_bib true
```
toml:
```toml
compile_bib = true
```
Added in v1.3.4

# debug 
Allows you to tell ITex to always build with debug output

### Usage
cli:
```
itex set debug true
```
toml:
```toml
debug = true
```
Added in v1.3.5

# draft_mode
```draft_mode``` allows you to specify that the default build action should build your pdf in draft mode.

### Usage
cli:
```
itex set draft_mode true
```
toml:
```toml
draft_mode = true
```
Added in v1.4.0
