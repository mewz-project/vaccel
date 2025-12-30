wasi_nn_sources = files([
  'vaccel.c',
])

libvaccel_wasi_nn = shared_library('vaccel-wasi_nn',
  wasi_nn_sources,
  version: libvaccel_version,
  include_directories : include_directories('.'),
  c_args : plugins_c_args,
  dependencies : libvaccel_dep,
  install : true)
