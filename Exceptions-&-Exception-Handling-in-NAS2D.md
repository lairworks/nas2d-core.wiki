NAS2D defines a number of objects that are thrown when exceptions occur. These are derived from `std::runtime_error()` and are used to allow the end user to catch certain types of recoverable errors.

## Filesystem

`filesystem_backend_init_failure` Thrown when the [Filesystem](filesystem) is unable to initialize itself.

`filesystem_not_initialized` Thrown when any Filesystem function is called before the `Filesystem::init()` is called.

`filesystem_already_initialized`

`filesystem_file_handle_still_open`

`image_bad_data`

`image_null_data`

`image_unsupported_bit_depth`

`mixer_backend_init_failure`

`renderer_no_glsl`

`renderer_backend_init_failure`

`renderer_window_creation_failure`

`renderer_opengl_context_failure`
