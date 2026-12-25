project('singularity-printers', 'c',
  version: '0.1.0',
  meson_version: '>= 0.59.0'
)

i18n = import('i18n')
add_project_arguments('-DGETTEXT_PACKAGE="singularity-printers"', language: 'c')
subdir('po')

foundation_binary = get_option('foundation_binary')

if get_option('legacy_vala')
  add_languages('vala', native: false)

  gtk_dep = dependency('sit-1')
  gee_dep = dependency('gee-0.8')
  gio_dep = dependency('gio-2.0')

  libsingularity_dep = dependency('singularity-1.0',
    fallback: ['libsingularity', 'libsingularity_dep']
  )

  if not meson.is_subproject() and libsingularity_dep.type_name() == 'internal'
    libsingularity_vapi_dir = join_paths(meson.project_build_root(), 'subprojects', 'libsingularity')
    add_project_arguments(['--vapidir=' + libsingularity_vapi_dir], language: 'vala')
  endif

  executable('singularity-printers',
    files('legacy/src/agent_intents.vala', 'legacy/src/app.vala', 'legacy/src/queue_window.vala'),
    dependencies: [gtk_dep, gee_dep, gio_dep, libsingularity_dep],
    install: true
  )
elif foundation_binary == ''
  foundationc = find_program('foundationc')
  headers = run_command('pkg-config', '--cflags-only-I', 'gobject-2.0',
    check: true).stdout().strip()
  build_env = environment()
  build_env.prepend('CPATH', headers.replace('-I', '').replace(' ', ':'))
  run_command('foundation', 'package', 'prepare', meson.current_source_dir() / 'singularity-printers', check: true)
  custom_target('singularity-printers',
    output: 'singularity-printers',
    command: [foundationc, 'build', meson.current_source_dir() / 'singularity-printers',
              '--backend', 'llvm', '--native-link', 'sinty-system-core', '-o', '@OUTPUT@'],
    env: build_env,
    build_always_stale: true,
    build_by_default: true,
    install: true,
    install_dir: get_option('bindir')
  )
else
  install_data(foundation_binary,
    rename: 'singularity-printers',
    install_mode: 'rwxr-xr-x',
    install_dir: get_option('bindir')
  )
endif

data_conf = configuration_data()
data_conf.set('bindir', get_option('prefix') / get_option('bindir'))

configure_file(
  input: 'data/dev.sinty.Printers.service.in',
  output: 'dev.sinty.Printers.service',
  configuration: data_conf,
  install_dir: get_option('datadir') / 'dbus-1' / 'services'
)

install_data('data/dev.sinty.Printers.desktop',
  install_dir: get_option('datadir') / 'applications'
)

configure_file(
  input: 'data/dev.sinty.Printers.Monitor.desktop.in',
  output: 'dev.sinty.Printers.Monitor.desktop',
  configuration: data_conf,
  install_dir: get_option('sysconfdir') / 'xdg' / 'autostart'
)

install_subdir('guide/C',
  install_dir: get_option('datadir') / 'singularity' / 'help'
)
