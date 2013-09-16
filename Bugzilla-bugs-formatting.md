libreport creates a bug description from a template files.

- lines starting with `#` are ignored
- lines can be continued on the next line using trailing backslash (\\)

## Bug format template file structure:

    # Bug summary
    %summary:: summary format
    
    # Bug description
    section1:: element1[,element2]...
    section1:: element1[,element2]...

The literal text line to be added to Bugzilla comment. Can be empty. (IOW: empty lines are NOT ignored!)

### Summary format:

    %summary:: summary format

Summary format is a line of text, where ```%element%``` is replaced by text element's content, and \[\[...```%element%```...]] block is used only if ```%element%``` exists. \[\[...]] blocks can nest.

**Default summary format**:

    %summary:: [abrt] %package%\[\[: %crash_function%]]\[\[: %reason%]]\[\[: TAINTED %tainted_short%]]

### Bug body format:

```section:: element1[,element2]...```

The literal text line to be added to Bugzilla comment. Can be empty. (IOW: empty lines are NOT ignored!)

**Sections can be**:

- `%attach:` a list of elements to attach.
- `text, double colon (::)` and the list of comma-separated elements.

**Elements can be**:

- problem directory element names, which get formatted as

`<element_name>: <contents>`

  or

`<element_name>:`

`:<contents>`

`:<contents>`

`:<contents>`

- problem directory element names prefixed by `%bare_`, which is formatted as-is, without `<element_name>:` and colons
- `%oneline`, `%multiline`, `%text` wildcards, which select all corresponding elements for output or attachment
- `%binary` wildcard, valid only for `%attach` section, instructs to attach binary elements
- problem directory element names prefixed by `-`, which excludes given element from all wildcards
- Nonexistent elements are silently ignored. If none of elements exists, the section will not be created

**Default bug body format**:

    Description of problem:: %bare_comment
    
    Version-Release number of selected component:: %bare_package
    
    Additional info:: \
        pkg_arch,-pkg_epoch,-pkg_name,-pkg_release,-pkg_version,\
        component,-architecture,\
        analyzer,-count,-duphash,-uuid,-abrt_version,\
        username,-hostname,-os_release,-os_info,\
        time,-pid,-pwd,-last_occurrence,-ureports_counter,\
        %reporter,\
        %oneline

    Truncated backtrace:: %bare_%short_backtrace

    %attach:: -comment,-reason,-reported_to,-event_log,%multiline,\
        coredump,%binary

### Default configuration files
- initial bug formatting: https://github.com/abrt/libreport/blob/master/src/plugins/bugzilla_format.conf
- additional bug comments formatting: https://github.com/abrt/libreport/blob/master/src/plugins/bugzilla_formatdup.conf 
